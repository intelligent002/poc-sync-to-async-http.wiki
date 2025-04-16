![Sync-to-Async Flow](https://raw.githubusercontent.com/intelligent002/sync-to-async/refs/heads/main/charts/flow.png)

### Flow Summary

1. **Client** sends a request via **Balancer** to a **REST** instance.
2. **REST** pushes a job into a **Queue** and waits for a response.
3. **Worker** pops the job, processes it and pushes the result to a dedicated queue key.
4. **REST** receives the result and responds to the **Client**.

> The system is backend-agnostic and supports queue implementations like Redis, Kafka, RabbitMQ, etc.

## Implementation Details

### REST API – Go

The REST service is built in **Go**, utilizing goroutines and non-blocking I/O to efficiently hold thousands of
simultaneous connections. This enables REST instances to serve as "connection waiters" while the actual work is
offloaded.

### Queue – Redis

This PoC uses **Redis Lists** for simplicity and performance. Core operations:

- `RPUSH` – REST pushes jobs to `validate:queue`
- `BLPOP` – Workers pull jobs
- `RPUSH` – Workers push results to `validate:response:<request_id>`
- `BLPOP` – REST pulls result by request ID

Each result key has a **TTL** (default: 1 hour) to prevent memory leaks in case of dropped connections.

> The queue layer is abstracted, so Redis can be swapped for:
> - **Kafka** (keyed topics)
> - **RabbitMQ** (`correlation_id`)
> - **Amazon SQS**, **NATS**, etc.

### Redis Job Flow

| Action                         | Redis Command                          | Key Pattern                   |
|--------------------------------|----------------------------------------|-------------------------------|
| REST service pushes request    | `RPUSH validate:queue`                 | Shared job queue              |
| Worker service pulls request   | `BLPOP validate:queue`                 | Blocking consumer             |
| Worker service pushes response | `RPUSH validate:response:<request_id>` | One key per request           |
| REST service pulls response    | `BLPOP validate:response:<request_id>` | Blocking until worker replies |
