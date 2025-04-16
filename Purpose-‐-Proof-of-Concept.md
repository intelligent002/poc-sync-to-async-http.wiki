This project demonstrates a scalable architectural pattern for REST APIs that return synchronous responses to clients
while handling processing asynchronously in the background.

This approach addresses several limitations of traditional worker-based systems with internal buffers:

- Long-running tasks block shorter ones (no reordering or prioritization)
- Worker-local queues limit burst-handling capabilities
- Graceful degradation is difficult due to isolated overflow logic
- Centralized QoS, SLA-aware routing and retries are impractical
- Observability is fragmented and debugging becomes harder

To overcome these issues, this pattern introduces a **centralized queue** between the REST layer and workers. This
decouples request handling from processing, allowing elastic scaling, fine-grained control and robust fault tolerance —
all while maintaining a synchronous API surface.

## Core Components

1. **Scalable REST API layer** – Accepts requests and holds client connections while awaiting results.
2. **Centralized queue** – Stores jobs, supports backpressure and allows prioritization (in future iterations).
3. **Scalable Workers layer** – Consumes and processes jobs asynchronously, independent of client connections.

## Benefits

- **Buffering Under Pressure** – Queue absorbs spikes, preserving responsiveness.
- **Optimized Load Distribution** – Short tasks can bypass long ones.
- **Graceful Degradation** – Queue TTLs and timeouts preserve system health.
- **Elastic Worker Scaling** – Scale workers based on demand and queue size.
- **Fault Isolation** – REST remains functional even if workers crash.
- **Efficient Resource Use** – REST handles I/O; workers handle compute.
- **QoS-Ready** – Future support for SLA-aware queues and priorities.
- **Centralized Retry Logic** – Retries managed server-side, not by clients.
- **Loosely Coupled** – Any service can be upgraded/replaced independently.
- **Deep Observability** – Latency, throughput and errors measurable at each stage.
- **Mixed Workloads** – Lightweight requests can return fast; heavy ones queue.
- **Simple API** – Clients interact with a traditional REST interface.