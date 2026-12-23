# Price Radar

Resilient automated price tracker and analytics dashboard with alerts, idempotent ingestion, and best-buy detection.

## Local development

The local stack runs the Python API, PostgreSQL, and Nginx with Docker Compose. The API is exposed through Nginx at `http://localhost:8080`.

1. Copy `.env.example` to `.env`. The example credentials are for local development only.
2. Start the stack:

   ```sh
   docker compose up --build
   ```

3. Check the API through Nginx:

   ```sh
   curl http://localhost:8080/health
   ```

   The endpoint returns `{"status":"ok"}` when the API is ready.

Stop the stack with `docker compose down`. To remove the local database volume as well, run `docker compose down --volumes`.

## Project layout

- `api/`: Python API and container definition.
- `collector/`: price collection code.
- `web/`: web dashboard.
- `tests/`: automated tests.
- `nginx/`: local reverse proxy configuration.
