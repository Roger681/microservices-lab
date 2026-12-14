# Microservices Lab — Node.js + MySQL

Completed implementation of the instructor's Levels 0–5 starter kit.

## Requirements
- Docker Desktop with Docker Compose v2 (recommended), or Node.js 20+ and MySQL 8.4.

## Run the full project (recommended)
1. Copy `.env.example` to `.env` and change `JWT_SECRET` for any non-lab use.
2. From this directory run: `docker compose up --build -d`
3. Wait until containers are healthy, then open `http://localhost:8080/health`.
4. Run the end-to-end checks: `node tests/e2e.mjs`.
5. Stop: `docker compose down`. To reset all database data: `docker compose down -v`.

Only the gateway (8080) and MySQL Workbench port (3307) are published. Product, Cart and Order are private on the backend network.

## Demo logins
| username | password | role |
|---|---|---|
| alice | alice123 | user |
| bob | bob123 | user |
| admin | admin123 | admin |

## Useful API paths
- `POST /auth/login`
- `GET /health`, `GET /healthz`
- `GET /api/products`, `GET/POST/PUT/DELETE /api/products/:id` (writes require admin)
- `/api/cart` and `/api/cart/items`
- `/api/orders`, `/api/orders/:id`, `/api/orders/:id/cancel`

## Notes
This is a teaching lab: demo passwords are intentionally plain text, payment is simulated, and JWT secret defaults are for local use only. Do not deploy publicly without production authentication, secret management, TLS, and payment integration.
