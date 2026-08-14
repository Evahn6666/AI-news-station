# AI News Station (AINS)

**Permanent production system** — AI-powered fictional universe news network with world engine, 3D globe, AI newsroom, live events, broadcast, and administration.

> All content is from a **FICTIONAL UNIVERSE** — never presented as real-world news.

## Quick Start

```bash
docker compose up -d
cd services/api && pip install -r requirements.txt && python run.py
cd apps/web && npm install && npm run dev
```

Optional dedicated worker: `cd services/worker && python main.py`

| Service | URL |
|---------|-----|
| Website | http://localhost:3000 |
| Editor | http://localhost:3000/editor |
| Command Center | http://localhost:3000/command-center |
| Admin | http://localhost:3000/admin |
| API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |

## Architecture

```
Event → World State → AI Newsroom → Article/Alert/Broadcast → Archive
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details.

## Production Features

- **World engine** — regions, locations, organizations, people, events, timelines
- **News CMS** — editorial workflow, revisions, entity linking, archives
- **Breaking alerts** — L1–L5 severity with real-time SSE
- **3D Earth** — react-three-fiber globe with event markers
- **AI newsroom** — modular provider abstraction, 8 agent roles, consistency engine
- **Broadcast** — script generation, studio player, ticker, lower thirds
- **Admin** — permissions, audit logs, feature flags, system status
- **Infrastructure** — Alembic migrations, dedicated worker, health checks, CI

## Key API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1/world/time` | Fictional universe clock |
| `GET /api/v1/world/events?geo=true` | Geo events for globe |
| `GET /api/v1/breaking-alerts` | Active breaking alerts |
| `GET /api/v1/feed/home` | Ranked home feed |
| `GET /api/v1/archives?period=week` | Historical browse |
| `GET /api/v1/stream/breaking` | SSE breaking news |
| `GET /api/v1/ai/newsroom/status` | AI newsroom status |
| `GET /health/*` | Component health checks |

## Project Structure

```
ai-news-station/
├── apps/web/              Next.js 15 frontend
├── services/api/          FastAPI backend
├── services/worker/       Dedicated job worker
├── docs/                  Architecture, deployment, security
├── scripts/               PDF generators
└── docker-compose.yml
```

## Documentation

- [ARCHITECTURE.md](docs/ARCHITECTURE.md)
- [DATABASE.md](docs/DATABASE.md)
- [DEPLOYMENT.md](docs/DEPLOYMENT.md)
- [SECURITY.md](docs/SECURITY.md)
- [TESTING.md](docs/TESTING.md)
- [ROADMAP.md](docs/ROADMAP.md)
- [PROTOTYPE_MIGRATION.md](docs/PROTOTYPE_MIGRATION.md)

## PDF Specs

```bash
pip install reportlab
python scripts/build_master_spec_pdf.py
python scripts/build_architecture_pdf.py
```

## License

Private — all rights reserved.
