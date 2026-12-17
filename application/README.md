# ShopEasy Application (`application/`)

- `frontend/` — React web storefront (`PROD` public entry point)
- `backend/` — `.NET 10 LTS` microservices (Catalog API, Order API, Background Worker, Admin Portal)
- `tests/` — Unit, integration, and end-to-end test suites

> All services run as minimal, non-root Linux Docker containers with `/health/live` and `/health/ready` probes (`HLD-01`, `HLD-10`).
