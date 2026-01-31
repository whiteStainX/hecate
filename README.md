# Hecate

> A concept-first, temporal, graph-based academic research exploration tool

It is now more of my personal flavoured tool design, not sure how helpful it can be for other people.

Hecate helps researchers (in a wider sense) discover and understand the evolution of academic concepts. Unlike traditional paper-centric tools, Hecate treats **concepts as first-class citizens** and **time as a structural dimension**, enabling users to answer questions like:

- How do concepts evolve over time?
- How do ideas branch, converge, or fade?
- What adjacent concepts should I explore next?

## Features

- **Graph Exploration** - Interactive node-based exploration of concept relationships
- **Temporal Visualization** - See how concepts emerge, peak, and decline over time
- **Progressive Expansion** - Start with a seed concept and drill deeper layer by layer
- **Natural Language Queries** - Ask questions in plain English
- **Guided Discovery** - System suggests emerging, bridging, and foundational concepts
- **Session Persistence** - Save, export, and resume your research sessions

## Architecture

```
hecate/
├── frontend/          # React + Vite + TypeScript
│   └── src/
├── backend/           # Python + FastAPI
│   └── src/
└── docs/
    └── design/        # Design documentation
```

| Layer | Stack |
|-------|-------|
| Frontend | React 18, TypeScript, Zustand, D3.js, Motion, Tailwind |
| Backend | Python 3.11+, FastAPI, PostgreSQL, DuckDB, Redis |
| Data | OpenAlex API |

## Quick Start

### Prerequisites

- Node.js 18+
- Python 3.11+
- uv (Python package manager)
- PostgreSQL 15+
- Redis

### Development

```bash
# Frontend
cd frontend
npm install
npm run dev

# Backend
cd backend
uv sync
uv run uvicorn src.main:app --reload
```

## Documentation

Design documentation is in [`docs/design/`](./docs/design/):

| Document | Description |
|----------|-------------|
| [Overall Design](./docs/design/OVERALL_DESIGN.md) | Vision, goals, use cases |
| [Data Model](./docs/design/DATA_MODEL.md) | Entities, graph schema, storage |
| [Technical Architecture](./docs/design/TECHNICAL_ARCHITECTURE.md) | System design, API, stack |
| [UX/UI Design](./docs/design/UX_UI_DESIGN.md) | Interface, components, interactions |
| [Implementation Roadmap](./docs/design/IMPLEMENTATION_ROADMAP.md) | Phases, MVP scope |

## Data Source

Hecate uses [OpenAlex](https://openalex.org/) as its primary data source:
- 240M+ works
- ~4,500 topics (hierarchical taxonomy)
- Open, reproducible, vendor-neutral

## License

MIT License - see [LICENSE](./LICENSE)
