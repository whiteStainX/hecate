# Hecate Backend

> Python API for concept graph and OpenAlex integration

## Stack

| Technology | Purpose |
|------------|---------|
| Python 3.11+ | Runtime |
| FastAPI | Web framework |
| uv | Package management |
| PostgreSQL | Primary database (OLTP) |
| DuckDB | Analytics engine (OLAP) |
| Redis | Caching |
| httpx | Async HTTP client |

## Project Structure

```
src/
├── main.py              # FastAPI app entry
├── config.py            # Settings
├── api/                 # Route handlers
│   ├── concepts.py
│   ├── works.py
│   ├── graph.py
│   ├── search.py
│   ├── sessions.py
│   └── nl.py
├── services/            # Business logic
│   ├── graph_service.py
│   ├── openalex_service.py
│   ├── session_service.py
│   └── llm/             # LLM provider abstraction
├── models/              # SQLAlchemy models
├── schemas/             # Pydantic schemas
├── db/                  # Database setup
│   ├── database.py
│   └── repositories/
└── utils/
```

## Development

```bash
# Install dependencies
uv sync

# Run dev server
uv run uvicorn src.main:app --reload

# Run with specific port
uv run uvicorn src.main:app --reload --port 8000
```

## Environment Variables

Create `.env`:

```env
DATABASE_URL=postgresql://user:pass@localhost:5432/hecate
REDIS_URL=redis://localhost:6379

# LLM Provider (choose one)
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...

# Or for Anthropic
# LLM_PROVIDER=anthropic
# ANTHROPIC_API_KEY=sk-ant-...

# Or for local Ollama
# LLM_PROVIDER=ollama
# OLLAMA_BASE_URL=http://localhost:11434
```

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/concepts/{id}` | Get concept details |
| `GET /api/concepts/search` | Search concepts |
| `POST /api/graph/expand` | Expand concept node |
| `GET /api/works/{id}` | Get work details |
| `POST /api/search/nl` | Natural language query |
| `GET /api/sessions` | List sessions |
| `POST /api/sessions` | Create session |

See [Technical Architecture](../docs/design/TECHNICAL_ARCHITECTURE.md#4-api-design) for full API documentation.

## Database

```bash
# Run migrations
uv run alembic upgrade head

# Create new migration
uv run alembic revision --autogenerate -m "description"
```

## Design Reference

- [Data Model](../docs/design/DATA_MODEL.md) - Entity definitions
- [Technical Architecture](../docs/design/TECHNICAL_ARCHITECTURE.md) - API design, services
