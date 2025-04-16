The REST service exposes the following **custom Prometheus metrics**, alongside the **default Go and Fiber runtime
metrics** (e.g., goroutines, memory usage, HTTP request durations).
Metrics are exposed at the default endpoint: `http://localhost:3000/metrics`

### Counters

| Metric Name          | Description                         |
|----------------------|-------------------------------------|
| `rest_success_total` | Total number of successful requests |
| `rest_failure_total` | Total number of failed requests     |

### Gauges

| Metric Name         | Description                                                   |
|---------------------|---------------------------------------------------------------|
| `rest_queued_count` | Queue size gauge, updated every 30s. Similar across replicas. |

### Histograms

| Metric Name                              | Description                                                   |
|------------------------------------------|---------------------------------------------------------------|
| `duration_rest_request_to_queue_push_ms` | Duration from HTTP request received to Redis push (REST)      |
| `duration_rest_push_to_worker_pull_ms`   | Duration from Redis push (REST) to Redis pull (Worker)        |
| `duration_worker_pull_to_worker_push_ms` | Duration from Redis pull (Worker) to Redis push (Worker)      |
| `duration_worker_push_to_rest_pull_ms`   | Duration from Redis push (Worker) to Redis pull (REST)        |
| `duration_rest_pull_to_rest_response_ms` | Duration from Redis pull (REST) to final HTTP response (REST) |
| `duration_total_roundtrip_ms`            | Total roundtrip time from HTTP request to HTTP response       |
