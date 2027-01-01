# Getting Started

Run **MIDINecromancer** on your machine. These steps match `README.md`, `Makefile`, and
`docker-compose.yml`. Confirm Compose interpolation with `docker compose --profile dev config`.

## Option A — Docker Compose (recommended)

```bash
cp .env.example .env
docker compose --profile dev up --build
```

Compose also starts with its built-in defaults if you skip the `.env` copy.

- API: `http://localhost:8000` (OpenAPI at `/docs`)
- UI: `http://localhost:5173`
- Migrations run before the backend starts.

The Compose frontend proxies `/api` to the `backend-dev` service. Prefer this path for a first run.

See [Docker Setup](docker.md) for profiles and environment variables.

## Option B — Local backend and frontend

### Database

```bash
docker compose up -d db
```

### Backend

```bash
cd backend
uv sync
cp ../.env.example .env
uv run alembic upgrade head
uv run uvicorn midinecromancer.main:app --reload --port 8000
```

`midinecromancer.main:app` is the FastAPI application. The router module
`midinecromancer.api.main` does not expose `app`.

Keep `DATABASE_URL` pointed at localhost Postgres (`localhost:5432`), as in `.env.example`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

`frontend/vite.config.ts` currently proxies `/api` to `http://backend-dev:8000`, which resolves
inside the Compose network. A host-only `npm run dev` therefore needs Option A, or a proxy target
that reaches the local API. This guide does not change that application setting.

## First useful outcome

1. Create a project in the UI.
2. Generate or edit one short segment.
3. Press play — you should hear output (Tone.js if Web MIDI is unavailable).
4. Follow [Export MIDI](export.md) to download a file.

## MkDocs (this documentation site)

To preview **these docs** only:

```bash
pip install mkdocs-material
mkdocs serve
```

That does not start the MIDI application.

## Troubleshooting

See [Troubleshooting](troubleshooting.md) for audio silence, database connection errors, and CORS issues.
