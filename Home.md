# Sync-to-Async REST API Pattern

## Overview

This project demonstrates a scalable pattern where REST APIs can respond synchronously to clients while performing heavy or delayed work asynchronously in the backend.

It is ideal for systems needing:

- Burst-handling
- Scalable workers
- Centralized queueing
- Deep observability

## Quick Start

1. Run `./swarm-init.sh`, `./network-create.sh`
2. Build with `./containers-build.sh`
3. Deploy using `./stack-deploy.sh`
4. Access services:
   - REST API: http://localhost:3000
   - Prometheus: http://localhost:9091
   - Grafana: http://localhost:3001
   - Traefik: http://localhost:8080

## Example Request

```get request
curl "http://localhost:3000/validate?content=balagan"
```

```get response
{
  "request_id": "...",
  "data": { "content": "BALAGAN", "result": true }
}
```