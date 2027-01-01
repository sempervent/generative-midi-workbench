# Getting Started

Run **MIDINecromancer** on your machine. These steps match the repository `README.md`; verify flags with
`make help` or `docker compose config` if your checkout differs.

## Option A — Docker Compose (recommended)

```bash
cp .env.example .env
docker compose --profile dev up --build
```

- API: `http://localhost:8000` (OpenAPI at `/docs`)
- UI: `http://localhost:5173`
- Migrations run before the backend starts.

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
uv run alembic upgrade head
uv run uvicorn midinecromancer.api.main:app --reload --port 8000
```

Use a `.env` with `DATABASE_URL` pointing at the Compose Postgres service (see `README.md`).

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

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
