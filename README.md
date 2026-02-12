# Pulse

Pulse is a lightweight, durable background job processing system written in Go.

It is designed to demonstrate high-performance worker pools, durable job state management, retry mechanisms, and crash recovery without relying on external brokers like Redis or Kafka.

---

## Why Pulse?

Modern backend systems often need to process tasks asynchronously:

- Payroll computation
- Email dispatch
- Report generation
- Data aggregation
- File processing

Instead of blocking HTTP requests, these tasks should run in the background.

Pulse provides:

- Durable job storage (PostgreSQL)
- In-memory high-speed dispatch
- Configurable worker pools
- Exponential retry backoff
- Graceful shutdown & crash recovery
- At-least-once execution semantics

---

## Architecture Overview

Pulse follows a hybrid architecture:

1. PostgreSQL is the source of truth for job state.
2. Jobs are dispatched into an in-memory buffered channel for fast execution.
3. Worker pool processes jobs concurrently.
4. Job state is updated in DB after execution.

