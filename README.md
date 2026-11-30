# GeoPulse

**Real-time driver location and nearby-driver matching with Java 21, Spring WebFlux, Apache Kafka, Apache Flink and Redis GEO.**

GeoPulse ingests driver location updates, processes them as a stream with Apache Flink, and keeps a live geospatial index in Redis, so a rider can find the closest available drivers within a radius. It is a personal project for practising event-driven architecture and stateful stream processing.

## Architecture

```
                 ┌────────────────────┐
  Driver app ──► │ Spring WebFlux API │  POST /api/drivers/location
                 └─────────┬──────────┘
                           │ DriverLocationEvent (key = driverId)
                           ▼
                 ┌────────────────────┐
                 │ Kafka              │  topic: driver-locations (3 partitions)
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐   keyBy(driverId)
                 │ Apache Flink job   │   • drop out-of-order / duplicate updates (ValueState)
                 │ (geopulse-flink)   │   • stale-driver detection (event-time timers)
                 └─────────┬──────────┘   • drivers per zone (1-minute tumbling windows)
                           ▼
                 ┌────────────────────┐
                 │ Kafka              │  topics: driver-updates, zone-stats
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
                 │ Spring consumer    │  GEOADD live drivers, ZREM stale drivers
                 └─────────┬──────────┘
                           ▼
                 ┌────────────────────┐
  Rider app  ──► │ Redis GEO          │  GET /api/drivers/nearby?lat=&lon=&radiusKm=&limit=
                 └────────────────────┘
```

### Why Kafka and Flink together

- **Kafka** is the durable, partitioned event log. Keying by `driverId` keeps each driver's updates in order on one partition.
- **Flink** does the stateful processing that a plain consumer can't do reliably: per-driver state, event-time ordering with watermarks, timers for stale drivers, and windowed aggregations, with checkpointing for fault tolerance.
- **Redis GEO** serves fast radius queries (`GEOSEARCH`) for nearby-driver matching.

## Flink job

| Step | Flink feature | Purpose |
| --- | --- | --- |
| Read `driver-locations` | `KafkaSource`, `WatermarkStrategy.forBoundedOutOfOrderness(5s)` | Event-time processing using the event `timestamp` |
| Per-driver processing | `keyBy(driverId)` + `KeyedProcessFunction` | Keeps the last timestamp in `ValueState` and drops older or duplicate updates |
| Stale detection | Event-time timers | Emits a `DRIVER_STALE` event when a driver sends nothing for `app.driver.stale-after-ms` (default 5 min) |
| Zone supply | `TumblingEventTimeWindows.of(1 min)` | Counts active drivers per grid cell (rounded lat/long) |
| Write results | `KafkaSink` | Publishes to `driver-updates` and `zone-stats` |
| Reliability | Checkpointing | Restores state and Kafka offsets after a failure |

## API

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/drivers/location` | Publish a driver location update |
| `GET` | `/api/drivers/nearby?lat={lat}&lon={lon}&radiusKm={km}&limit={n}` | Nearby drivers, sorted by distance |

Swagger UI: `http://localhost:8080/swagger-ui.html`

### Location event

| Field | Type | Description |
| --- | --- | --- |
| `driverId` | `String` | Driver identifier; also the Kafka message key |
| `latitude` | `Double` | −90 to 90 |
| `longitude` | `Double` | −180 to 180 |
| `timestamp` | `long` | Event time in epoch milliseconds |

Example:

```json
{
  "driverId": "driver-42",
  "latitude": 25.2048,
  "longitude": 55.2708,
  "timestamp": 1764489600000
}
```

## Technology

| Technology | Use |
| --- | --- |
| Java 21 | Runtime |
| Spring Boot 4, Spring WebFlux | Reactive REST API |
| Apache Kafka, Spring Kafka | Event transport (`driver-locations`, `driver-updates`, `zone-stats`) |
| Apache Flink | Stateful stream processing (keyed state, timers, windows, checkpointing) |
| Redis (reactive), Redis GEO | Live driver index and radius search |
| Springdoc OpenAPI | API documentation |
| Docker Compose | Local Kafka, Flink and Redis |
| JUnit, Mockito | Tests |

## Run locally

Prerequisites: Java 21, Maven, Docker.

```bash
# 1. Start Kafka, Flink (JobManager + TaskManager) and Redis
docker compose up -d

# 2. Run the Spring Boot API
cd geopulse
./mvnw spring-boot:run

# 3. Build and submit the Flink job
cd ../geopulse-flink
./mvnw clean package
docker compose exec jobmanager flink run /opt/flink/usrlib/geopulse-flink.jar
```

On Windows, use `.\mvnw.cmd` instead of `./mvnw`. The Flink web UI is at `http://localhost:8081`.

Try it:

```bash
curl -X POST http://localhost:8080/api/drivers/location \
  -H "Content-Type: application/json" \
  -d '{"driverId":"driver-42","latitude":25.2048,"longitude":55.2708}'

curl "http://localhost:8080/api/drivers/nearby?lat=25.20&lon=55.27&radiusKm=5&limit=10"
```

## Configuration

| Property | Default | Description |
| --- | --- | --- |
| `spring.kafka.bootstrap-servers` | `localhost:9092` | Kafka brokers |
| `app.kafka.topic` | `driver-locations` | Input topic |
| `app.geo.redis-key` | `drivers:geo` | Redis GEO key |
| `app.matching.max-radius-km` | `50` | Maximum search radius |
| `app.matching.max-limit` | `25` | Maximum drivers returned |
| `app.driver.stale-after-ms` | `300000` | Inactivity before a driver is marked stale |

## Project status

- [x] Location event model and validation
- [x] Kafka topic config and producer (keyed by `driverId`)
- [x] Redis GEO radius search (`MatchingService`)
- [ ] `POST /api/drivers/location` endpoint
- [ ] Flink job: out-of-order filtering, stale-driver timers, zone windows
- [ ] Consumer for `driver-updates` (GEOADD / ZREM)
- [ ] `GET /api/drivers/nearby` endpoint
- [ ] Docker Compose (Kafka, Flink, Redis)
- [ ] Tests for producer, Flink job and matching

## Repository layout

```
geopulse/          Spring Boot API, Kafka producer/consumer, Redis matching
geopulse-flink/    Apache Flink stream-processing job
docker-compose.yml Kafka, Flink and Redis for local development
```
