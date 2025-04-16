### Requirements

- Docker + Docker Swarm
- Internet access to pull docker base images:
    - `traefik:v3.3` – used as the reverse proxy and load balancer
    - `golang:1.24.2-alpine3.21` – for building the REST and Worker services
    - `redis:7` – used as the message queue
    - `prom/prometheus:v2.53.4` – metrics collection
    - `grafana/grafana:11.6.0` – metrics visualization

### Why Docker Swarm?

Prometheus requires **DNS-based service discovery** (e.g. `tasks.rest`) to scrape metrics from all REST replicas. This
feature is **not supported** in Docker Compose. Swarm also simplifies multi-replica networking and Traefik routing.

#### Prometheus config snippet:

```yaml
  - job_name: 'rest'
    dns_sd_configs:
      - names: [ 'tasks.rest' ]
        type: A
        port: 3000
```

# Deployment Steps

### 1. Initialize Docker Swarm

Enabling Docker Swarm mode activates additional orchestration features on your local Docker environment, such as service
scaling, load balancing and DNS-based service discovery.

```bash
  ./swarm-init.sh
```

### 2. Create the external network

The external overlay network is created once and reused. This is to avoid issues from Docker’s async network operations,
such as race conditions or leftover resources.

```bash
  ./network-create.sh
```

### 3. Build & Deploy

After making changes to the source code (e.g. REST or Worker services), you can rebuild and redeploy the updated
containers using:

```bash
  ./containers-build.sh
  ./stack-deploy.sh
```

### 4. Cleanup

To fully reset the environment or free up space from unused resources:

Remove the stack:

```bash
  ./stack-remove.sh
```

Remove the network:

```bash
  ./network-remove.sh
```

Leave Swarm mode:

```bash
  ./swarm-leave.sh
```

# Access the Deployment

> After deployment, allow about a minute for the system to initialize. The following services will then be accessible:

## Prometheus

* **GUI:** http://localhost:9091
* **Credentials:** none
* **Purpose:** scrape metrics from services for further analysis.

[![Prometheus](https://raw.githubusercontent.com/intelligent002/sync-to-async/refs/heads/main/charts/prometheus.png)](http://localhost:9091/)

### Prometheus Configuration

> This setup ensures all REST instances are monitored without needing to enumerate IPs or hardcode targets.

Prometheus is preconfigured to automatically scrape metrics from all REST service replicas using Docker Swarm’s built-in
DNS-based service discovery. The configuration targets the `tasks.rest` DNS name on port `3000`, ensuring metrics
collection remains consistent even as containers scale or restart.

The scrape configuration is embedded in `prometheus.yml` and bundled with the deployment, requiring no manual changes.

> 📌 Note: Service discovery is DNS-based, so Prometheus may take a few minutes to detect newly added REST instances
> during scaling operations.

## Grafana

* **GUI:** http://localhost:3001
* **Credentials:** admin / very-secret
* **Purpose:** renders informative dashboards based on data stored in prometheus.

[![Grafana](https://raw.githubusercontent.com/intelligent002/sync-to-async/refs/heads/main/charts/grafana.png)](http://localhost:3001/)

### Grafana Dashboard:

A preconfigured Grafana dashboard is included in the deployment and automatically loaded on container startup. It
visualizes key metrics exposed by the REST service, including request success/failure counts, full roundtrip durations,
and internal processing stages.

The dashboard is designed to auto-bind to the Prometheus data source using the name `"prometheus"`, avoiding hardcoded
internal IDs. This ensures compatibility across deployments, even if Prometheus is redeployed and assigned a new
datasource ID.

> 📌 Note: Grafana performs several internal migrations and provisioning tasks on first startup. Please allow a few
> minutes for it to fully initialize before accessing the dashboard.

# Traefik

* **GUI:** http://localhost:8080
* **Credentials:** none
* **Purpose:** Traefik’s dashboard provides a real-time view of active routes and services.

[![Traefik](https://raw.githubusercontent.com/intelligent002/sync-to-async/refs/heads/main/charts/traefik.png)](http://localhost:8080/)

Traefik serves as the reverse proxy and load balancer for the `REST` service in this stack. It is deployed in Docker
Swarm
mode and dynamically discovers services based on labels in metadata, requiring no static configuration files.

> 📌 Note: All instances of the scaled REST service will receive their fair share of traffic once Traefik updates its
> routing table based on Swarm service metadata.

### Example API request:

```bash
  curl "http://localhost:3000/validate?content=balagan"
```

* The service accepts a string input and returns the corresponding uppercase output.

### Example API response:

```jsonc
{
    "request_id": "69281e0d-a5e5-4136-af9c-e1dec6e4787b",  // Unique identifier assigned to the request (used for tracing).
    "meta": {
        "rest_request_received_ns":   1744645157689149983, // When the REST service first received the request.
        "rest_request_pushed_ns":     1744645157689161384, // When the job was pushed into the queue.
        "worker_request_pulled_ns":   1744645157689906528, // When the worker pulled the job from the queue.
        "worker_response_pushed_ns":  1744645157689910728, // When the worker pushed the result back into the queue.
        "rest_response_pulled_ns":    1744645157690571568, // When the REST service pulled the result to respond to the client.
        "rest_roundtrip_duration_ns": 1421585              // Full round-trip duration (from receive to response), in nanoseconds.
    },
    "data": {
        "content": "BALAGAN",                              // Returned result - uppercase of the input.
        "result": true                                     // Result/Error indication.
    }
}
```
