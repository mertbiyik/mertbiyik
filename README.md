# Mert Bıyık

3rd-year Computer Engineering student at Dokuz Eylül University, İzmir.  
Focused on high-concurrency backend systems, distributed consistency, and observability. Open to internships.

## Selected Work

- **[SeatLock](https://github.com/mertbiyik/seatlock)** — High-concurrency football club ticketing backend built with Java 17, Spring Boot 3.5, PostgreSQL 16, and Redis 7. Implements Redis atomic holds (`SET NX EX`) with Lua compare-and-delete release, PostgreSQL `@Version` + partial unique indexes for zero overselling, race-safe idempotency, `FOR UPDATE` transfer/refund workflows, and a `SKIP LOCKED` transactional outbox relay to Redis Streams. Verified with **45/45 tests** (Testcontainers + 50-thread concurrency proofs) and a live **k6 flash-sale benchmark** (`10/10` sold, `0` overselling, `0` 5xx, `p95 175ms`).
- **[LogScope](https://github.com/mertbiyik/LogScope)** — Self-hosted centralized log collection, full-text search, analytics, and alerting platform built with Java 17, Spring Boot, PostgreSQL, RabbitMQ, Elasticsearch, Prometheus/Grafana, and React. Verified with **90/90 tests** (Testcontainers) and **k6 load testing** (`109.3 req/s`, zero indexing loss).
- - **[huffman-file-compressor](https://github.com/mertbiyik/huffman-file-compressor)** — Zero-dependency Java 17 byte-level Huffman compression CLI with custom bit-packed I/O, deterministic tree construction, and lossless verification (`48.15%` space saved at `~46 MB/s`, 7/7 JUnit 5 tests).

## Tech Stack

- **Backend:** Java 17, Spring Boot, Spring Security (JWT/RBAC), JPA/Hibernate, Flyway
- **Data & Messaging:** PostgreSQL, Redis (Lua, Streams), Elasticsearch, RabbitMQ
- **Testing & Benchmarking:** JUnit 5, Mockito, Testcontainers, k6
- **Infra & Observability:** Docker, Docker Compose, GitHub Actions, Prometheus, Grafana, Linux, Git
- **Frontend:** TypeScript, React

## Contact

- **LinkedIn:** [linkedin.com/in/mert-bıyık](https://www.linkedin.com/in/mert-bıyık/)
- **Email:** [mertmustace@gmail.com](mailto:mertmustace@gmail.com)
