# Hecate: Technical Architecture

> System design for a concept-first, temporal, graph-based research exploration tool

---

## Terminology & API Mapping

When building API clients and services, use this mapping:

| Hecate Endpoint | OpenAlex Endpoint | Transform |
|-----------------|-------------------|-----------|
| `GET /api/concepts/{id}` | `GET /topics/{id}` | Topic → ConceptNode |
| `GET /api/concepts/hierarchy` | `GET /domains`, `/fields`, `/subfields` | Aggregate hierarchy |
| `GET /api/concepts/{id}/siblings` | `topic.siblings` field | Extract from Topic response |
| `GET /api/works/{id}` | `GET /works/{id}` | Work → WorkNode |
| `GET /api/works?concept_id=X` | `GET /works?filter=primary_topic.id:X` | Filter by topic |

**Service naming convention:**
- User-facing: "concept" (e.g., `ConceptService`, `/api/concepts`)
- Internal/OpenAlex: "topic" (e.g., `openalex.get_topic()`)

---

## 1. System Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              HECATE SYSTEM                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         FRONTEND (Vite + React)                      │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│  │  │   Graph     │  │  Timeline   │  │   Search    │  │  Session   │  │   │
│  │  │   Canvas    │  │   View      │  │   + NL      │  │  Manager   │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘  │   │
│  │                              │                                       │   │
│  │                    ┌─────────┴─────────┐                            │   │
│  │                    │   IndexedDB       │                            │   │
│  │                    │   (Session Cache) │                            │   │
│  │                    └───────────────────┘                            │   │
│  └─────────────────────────────────┬───────────────────────────────────┘   │
│                                    │ HTTP/WebSocket                         │
│  ┌─────────────────────────────────┴───────────────────────────────────┐   │
│  │                         BACKEND (Python/FastAPI)                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │   │
│  │  │   Graph     │  │  OpenAlex   │  │    NL       │  │  Session   │  │   │
│  │  │   Service   │  │   Proxy     │  │  Processor  │  │  Service   │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  └────────────┘  │   │
│  │         │                │                │               │          │   │
│  │         └────────────────┼────────────────┼───────────────┘          │   │
│  │                          │                │                          │   │
│  │              ┌───────────┴────────┐  ┌────┴─────┐                   │   │
│  │              │    PostgreSQL      │  │  Redis   │                   │   │
│  │              │  (Graph + Sessions)│  │ (Cache)  │                   │   │
│  │              └────────────────────┘  └──────────┘                   │   │
│  └─────────────────────────────────┬───────────────────────────────────┘   │
│                                    │ HTTPS                                  │
│  ┌─────────────────────────────────┴───────────────────────────────────┐   │
│  │                         EXTERNAL SERVICES                            │   │
│  │  ┌─────────────────────────────┐  ┌─────────────────────────────┐   │   │
│  │  │        OpenAlex API         │  │      LLM Service (NL)       │   │   │
│  │  │   api.openalex.org          │  │   (Claude/OpenAI/Local)     │   │   │
│  │  └─────────────────────────────┘  └─────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Component Responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Graph Canvas** | Interactive node-link visualization, pan/zoom, expand/collapse |
| **Timeline View** | Temporal visualization, year selection, evolution animation |
| **Search + NL** | Text search, natural language query input |
| **Session Manager** | Save/load/export sessions, manage bookmarks/notes |
| **Graph Service** | Concept hierarchy, relationships, expansion logic |
| **OpenAlex Proxy** | Cached access to OpenAlex API, rate limiting |
| **NL Processor** | Translate natural language to structured queries |
| **Session Service** | User sessions, persistence, sync |

---

## 2. Frontend Architecture

### 2.1 Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | React 18+ | Component model, ecosystem |
| Build | Vite | Fast dev, good DX |
| Language | TypeScript | Type safety for complex data |
| State | **Zustand** | Centralized store, easy serialization for session export |
| Graph Viz | **D3.js + React** | Full control over force layouts, better for exploration vs building |
| Animation | **Motion** (Framer Motion) | Micro-interactions, smooth transitions |
| Icons | **Lucide React** | Flat design, SVG-based (animatable), tree-shakeable |
| Timeline | Custom (D3 time scales) | Integrated with graph visualization |
| HTTP | TanStack Query | Caching, deduplication, background refresh |
| Storage | IndexedDB (Dexie.js) | Large session data, offline |
| Styling | Tailwind CSS | Utility-first, fast iteration |

#### Technology Decision Notes

**Why Zustand over Jotai?**
- Centralized store fits our domain (graph, session, timeline are distinct stores)
- Easy serialization for session export/import
- Larger community (~47k stars vs ~19k)
- Simpler mental model for team onboarding

**Why D3.js over React Flow?**
- React Flow is optimized for *building* node-based UIs (workflow editors)
- D3 is better for *exploring* data visualizations
- Our interaction pattern is "click to expand and explore", not "drag to connect"
- Full control over force-directed layouts and temporal animations
- Native support for animated transitions

**Why Motion?**
- 12M+ monthly downloads, most popular React animation library
- Simple declarative API for hover, expand, page transitions
- Great for making UI feel alive without heavy configuration

### 2.2 Frontend Structure

```
frontend/
├── src/
│   ├── main.tsx                    # Entry point
│   ├── App.tsx                     # Root component
│   │
│   ├── components/
│   │   ├── graph/
│   │   │   ├── GraphCanvas.tsx     # Main graph view
│   │   │   ├── ConceptNode.tsx     # Concept node component
│   │   │   ├── WorkNode.tsx        # Work node component
│   │   │   ├── EdgeRenderer.tsx    # Relationship edges
│   │   │   └── GraphControls.tsx   # Zoom, filter, layout
│   │   │
│   │   ├── timeline/
│   │   │   ├── TimelineBar.tsx     # Year range selector
│   │   │   ├── EvolutionView.tsx   # Animated concept evolution
│   │   │   └── YearSlider.tsx      # Single year selection
│   │   │
│   │   ├── search/
│   │   │   ├── SearchBar.tsx       # Main search input
│   │   │   ├── NLQueryInput.tsx    # Natural language mode
│   │   │   └── SearchResults.tsx   # Result list
│   │   │
│   │   ├── panels/
│   │   │   ├── ConceptDetail.tsx   # Concept info panel
│   │   │   ├── WorkDetail.tsx      # Work info panel
│   │   │   └── DiscoveryPanel.tsx  # Suggestions, hints
│   │   │
│   │   └── session/
│   │       ├── SessionList.tsx     # Saved sessions
│   │       ├── BookmarkList.tsx    # User bookmarks
│   │       └── ExportDialog.tsx    # Export options
│   │
│   ├── stores/
│   │   ├── graphStore.ts           # Graph state (nodes, edges, viewport)
│   │   ├── sessionStore.ts         # Current session state
│   │   ├── timelineStore.ts        # Time filter state
│   │   └── searchStore.ts          # Search state
│   │
│   ├── services/
│   │   ├── api.ts                  # Backend API client
│   │   ├── storage.ts              # IndexedDB operations
│   │   └── export.ts               # Export/import logic
│   │
│   ├── hooks/
│   │   ├── useGraph.ts             # Graph operations
│   │   ├── useSession.ts           # Session operations
│   │   ├── useTimeline.ts          # Timeline operations
│   │   └── useSearch.ts            # Search operations
│   │
│   ├── types/
│   │   ├── concept.ts              # ConceptNode types
│   │   ├── work.ts                 # WorkNode types
│   │   ├── session.ts              # Session types
│   │   └── api.ts                  # API response types
│   │
│   └── utils/
│       ├── graph-layout.ts         # Layout algorithms
│       └── temporal.ts             # Time utilities
│
├── public/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

### 2.3 State Management Design

```typescript
// graphStore.ts - Core graph state
interface GraphState {
  // Nodes
  concepts: Map<string, ConceptNode>;
  works: Map<string, WorkNode>;

  // Edges
  conceptEdges: ConceptRelationship[];
  workEdges: WorkRelationship[];

  // Viewport
  viewport: ViewportState;
  selectedNodeId: string | null;
  expandedNodeIds: Set<string>;

  // Actions
  addConcept: (concept: ConceptNode) => void;
  expandConcept: (id: string) => Promise<void>;
  collapseConcept: (id: string) => void;
  selectNode: (id: string | null) => void;
  setViewport: (viewport: ViewportState) => void;
}

// sessionStore.ts - Session persistence
interface SessionState {
  currentSession: ResearchSession | null;
  savedSessions: ResearchSessionMeta[];

  // Actions
  createSession: (name: string, seedConcepts: string[]) => void;
  saveSession: () => Promise<void>;
  loadSession: (id: string) => Promise<void>;
  exportSession: (format: ExportFormat) => Promise<Blob>;
  importSession: (file: File) => Promise<void>;
}

// timelineStore.ts - Temporal state
interface TimelineState {
  mode: 'range' | 'single' | 'animation';
  yearRange: [number, number];
  currentYear: number | null;
  isAnimating: boolean;

  // Actions
  setYearRange: (range: [number, number]) => void;
  setCurrentYear: (year: number) => void;
  startAnimation: () => void;
  stopAnimation: () => void;
}
```

### 2.4 Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    FRONTEND DATA FLOW                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  User Action                                                     │
│      │                                                           │
│      ▼                                                           │
│  ┌─────────────┐                                                │
│  │   Store     │ ◄─── Zustand/Jotai                             │
│  │   Action    │                                                 │
│  └──────┬──────┘                                                │
│         │                                                        │
│         ├─────────────────┐                                     │
│         │                 │                                      │
│         ▼                 ▼                                      │
│  ┌─────────────┐   ┌─────────────┐                              │
│  │  IndexedDB  │   │ TanStack    │                              │
│  │   (Local)   │   │   Query     │                              │
│  └──────┬──────┘   └──────┬──────┘                              │
│         │                 │                                      │
│         │                 ▼                                      │
│         │          ┌─────────────┐                              │
│         │          │  Backend    │                              │
│         │          │    API      │                              │
│         │          └──────┬──────┘                              │
│         │                 │                                      │
│         ▼                 ▼                                      │
│  ┌─────────────────────────────┐                                │
│  │        Store Update         │                                │
│  └──────────────┬──────────────┘                                │
│                 │                                                │
│                 ▼                                                │
│  ┌─────────────────────────────┐                                │
│  │     React Re-render         │                                │
│  └─────────────────────────────┘                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Backend Architecture

### 3.1 Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | FastAPI | Async, type hints, auto docs |
| Language | Python 3.11+ | Data science ecosystem, uv for deps |
| Database (OLTP) | PostgreSQL 15+ | Sessions, API serving, JSONB, recursive CTEs |
| Database (OLAP) | **DuckDB** | Aggregations, co-occurrence computation, analytics |
| Cache | Redis | API response caching |
| Task Queue | (Optional) ARQ | Background relationship computation |
| HTTP Client | httpx | Async OpenAlex requests |
| LLM Integration | **Configurable** | Support multiple providers (see below) |

#### Technology Decision Notes

**Why DuckDB + PostgreSQL?**
- PostgreSQL excels at OLTP: sessions, CRUD, API serving
- DuckDB excels at OLAP: aggregations, batch analytics, temporal stats
- DuckDB is embedded (no server), perfect for compute jobs
- Real-world benchmarks show 100-1000x speedup for analytical queries
- Options:
  - `pg_duckdb`: DuckDB embedded in PostgreSQL (unified)
  - Separate DuckDB: For batch jobs reading from Parquet/PostgreSQL

**DuckDB Use Cases in Hecate:**
```
┌────────────────────────────────────────────────────────────────┐
│                    COMPUTE ENGINE SPLIT                         │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PostgreSQL (OLTP)              DuckDB (OLAP)                  │
│  ├── Session CRUD               ├── Co-occurrence computation  │
│  ├── Concept/Work cache         ├── Temporal aggregations      │
│  ├── API query serving          ├── Citation flow analysis     │
│  ├── User bookmarks/notes       ├── Discovery hint generation  │
│  └── Real-time updates          └── Batch relationship scoring │
│                                                                 │
│  Access: Always-on server       Access: On-demand compute      │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

### 3.2 Backend Structure

```
backend/
├── src/
│   ├── main.py                     # FastAPI app entry
│   ├── config.py                   # Settings, env vars
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── router.py               # API router aggregation
│   │   ├── concepts.py             # /concepts endpoints
│   │   ├── works.py                # /works endpoints
│   │   ├── graph.py                # /graph endpoints
│   │   ├── search.py               # /search endpoints
│   │   ├── sessions.py             # /sessions endpoints
│   │   └── nl.py                   # /nl (natural language) endpoints
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   ├── graph_service.py        # Graph traversal, expansion
│   │   ├── openalex_service.py     # OpenAlex API client
│   │   ├── cache_service.py        # Redis caching logic
│   │   ├── session_service.py      # Session CRUD
│   │   ├── nl_service.py           # NL query processing
│   │   ├── relationship_service.py # Co-occurrence computation
│   │   └── llm/                    # LLM provider abstraction
│   │       ├── __init__.py
│   │       ├── base.py             # Abstract LLM interface
│   │       ├── openai_provider.py  # OpenAI/compatible APIs
│   │       ├── anthropic_provider.py # Claude API
│   │       └── ollama_provider.py  # Local Ollama
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── concept.py              # ConceptNode model
│   │   ├── work.py                 # WorkNode model
│   │   ├── relationship.py         # Edge models
│   │   └── session.py              # Session model
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── concept.py              # Pydantic schemas
│   │   ├── work.py
│   │   ├── graph.py
│   │   └── session.py
│   │
│   ├── db/
│   │   ├── __init__.py
│   │   ├── database.py             # DB connection
│   │   ├── migrations/             # Alembic migrations
│   │   └── repositories/
│   │       ├── concept_repo.py
│   │       ├── work_repo.py
│   │       └── session_repo.py
│   │
│   └── utils/
│       ├── __init__.py
│       ├── openalex.py             # OpenAlex response parsing
│       └── temporal.py             # Time utilities
│
├── tests/
│   ├── test_api/
│   ├── test_services/
│   └── conftest.py
│
├── pyproject.toml                  # uv/pip dependencies
├── alembic.ini                     # DB migrations config
└── Dockerfile
```

### 3.3 Service Layer Design

```python
# services/graph_service.py

class GraphService:
    """
    Core graph operations for concept exploration.

    This service uses Hecate terminology (concept, ConceptNode) while
    internally calling OpenAlexService which uses OpenAlex terminology (topic).
    """

    def __init__(
        self,
        concept_repo: ConceptRepository,
        openalex: OpenAlexService,
        cache: CacheService,
    ):
        self.concept_repo = concept_repo
        self.openalex = openalex
        self.cache = cache

    async def get_concept(self, concept_id: str) -> ConceptNode:
        """
        Get single concept with metadata.

        Args:
            concept_id: Hecate concept ID (maps to OpenAlex topic ID)

        Returns:
            ConceptNode (transformed from OpenAlex Topic)
        """
        # Check local DB first
        concept = await self.concept_repo.get(concept_id)
        if concept:
            return concept

        # Fetch from OpenAlex (uses topic terminology internally)
        topic_data = await self.openalex.get_topic(concept_id)

        # Transform OpenAlex Topic → Hecate ConceptNode
        concept = self._transform_topic_to_concept(topic_data)

        # Store locally
        await self.concept_repo.upsert(concept)
        return concept

    async def expand_concept(
        self,
        concept_id: str,
        include_works: bool = False,
        limit: int = 20,
    ) -> ExpansionResult:
        """
        Expand a concept node to show related concepts.
        Returns children, siblings, and related concepts.
        """
        concept = await self.get_concept(concept_id)

        # Get hierarchical relations
        children = await self._get_children(concept_id)
        siblings = await self._get_siblings(concept_id)

        # Get computed relations (co-occurrence)
        related = await self._get_related(concept_id, limit)

        # Optionally load representative works
        works = []
        if include_works:
            works = await self._get_representative_works(concept_id, limit=5)

        return ExpansionResult(
            concept=concept,
            children=children,
            siblings=siblings,
            related=related,
            works=works,
        )

    async def get_temporal_evolution(
        self,
        concept_id: str,
        year_range: tuple[int, int] | None = None,
    ) -> TemporalEvolution:
        """Get concept metrics over time."""
        # Aggregate from works or use pre-computed stats
        pass
```

```python
# services/openalex_service.py

class OpenAlexService:
    """
    Cached proxy to OpenAlex API.

    Naming convention:
    - Methods use OpenAlex terminology (get_topic, search_works)
    - Returns raw OpenAlex data structures
    - ConceptService transforms these into Hecate ConceptNodes
    """

    BASE_URL = "https://api.openalex.org"

    def __init__(self, cache: CacheService, http_client: httpx.AsyncClient):
        self.cache = cache
        self.http = http_client

    async def get_topic(self, topic_id: str) -> dict:
        """
        Fetch topic from OpenAlex with caching.

        Args:
            topic_id: OpenAlex topic ID (e.g., "T10102")

        Returns:
            Raw OpenAlex Topic object (to be transformed into ConceptNode)
        """
        cache_key = f"openalex:topic:{topic_id}"

        # Check cache
        cached = await self.cache.get(cache_key)
        if cached:
            return cached

        # Fetch from API
        url = f"{self.BASE_URL}/topics/{topic_id}"
        response = await self.http.get(url)
        response.raise_for_status()
        data = response.json()

        # Cache with TTL
        await self.cache.set(cache_key, data, ttl=86400)  # 24 hours
        return data

    async def search_works(
        self,
        topic_id: str | None = None,
        query: str | None = None,
        year_range: tuple[int, int] | None = None,
        sort: str = "cited_by_count:desc",
        per_page: int = 25,
    ) -> list[dict]:
        """Search works with filters."""
        filters = []
        if topic_id:
            filters.append(f"primary_topic.id:{topic_id}")
        if year_range:
            filters.append(f"publication_year:{year_range[0]}-{year_range[1]}")

        params = {
            "filter": ",".join(filters) if filters else None,
            "search": query,
            "sort": sort,
            "per_page": per_page,
        }

        # Cache key based on params
        cache_key = f"openalex:works:{hash(frozenset(params.items()))}"
        cached = await self.cache.get(cache_key)
        if cached:
            return cached

        response = await self.http.get(f"{self.BASE_URL}/works", params=params)
        response.raise_for_status()
        data = response.json()["results"]

        await self.cache.set(cache_key, data, ttl=3600)  # 1 hour
        return data
```

### 3.4 LLM Provider Configuration

The NL (Natural Language) processing system uses a configurable LLM provider interface, allowing users to choose their preferred provider.

#### Provider Interface

```python
# services/llm/base.py

from abc import ABC, abstractmethod
from pydantic import BaseModel

class LLMConfig(BaseModel):
    """Base configuration for LLM providers."""
    provider: str                    # "openai", "anthropic", "ollama"
    model: str                       # e.g., "gpt-4", "claude-3-sonnet", "llama3"
    api_key: str | None = None       # Required for cloud providers
    base_url: str | None = None      # Custom endpoint (OpenAI-compatible, Ollama)
    temperature: float = 0.7
    max_tokens: int = 1024

class LLMProvider(ABC):
    """Abstract interface for LLM providers."""

    @abstractmethod
    async def complete(self, prompt: str, system: str | None = None) -> str:
        """Generate a completion for the given prompt."""
        pass

    @abstractmethod
    async def parse_nl_query(self, query: str) -> dict:
        """Parse a natural language query into structured filters."""
        pass
```

#### Supported Providers

```python
# services/llm/openai_provider.py

class OpenAIProvider(LLMProvider):
    """
    OpenAI and OpenAI-compatible APIs (Azure, Together, Groq, etc.)
    """
    def __init__(self, config: LLMConfig):
        self.client = AsyncOpenAI(
            api_key=config.api_key,
            base_url=config.base_url,  # Allows custom endpoints
        )
        self.model = config.model

# services/llm/anthropic_provider.py

class AnthropicProvider(LLMProvider):
    """Claude API via Anthropic."""
    def __init__(self, config: LLMConfig):
        self.client = AsyncAnthropic(api_key=config.api_key)
        self.model = config.model

# services/llm/ollama_provider.py

class OllamaProvider(LLMProvider):
    """Local LLM via Ollama."""
    def __init__(self, config: LLMConfig):
        self.base_url = config.base_url or "http://localhost:11434"
        self.model = config.model
```

#### Configuration File

Users configure their preferred provider via `config.json` or environment variables:

```json
{
  "llm": {
    "provider": "openai",
    "model": "gpt-4o",
    "api_key": "${OPENAI_API_KEY}",
    "base_url": null,
    "temperature": 0.7,
    "max_tokens": 1024
  }
}
```

**Alternative configurations:**

```json
// Anthropic Claude
{
  "llm": {
    "provider": "anthropic",
    "model": "claude-sonnet-4-20250514",
    "api_key": "${ANTHROPIC_API_KEY}"
  }
}

// Local Ollama
{
  "llm": {
    "provider": "ollama",
    "model": "llama3",
    "base_url": "http://localhost:11434"
  }
}

// OpenAI-compatible (e.g., Together, Groq)
{
  "llm": {
    "provider": "openai",
    "model": "meta-llama/Llama-3-70b-chat-hf",
    "api_key": "${TOGETHER_API_KEY}",
    "base_url": "https://api.together.xyz/v1"
  }
}
```

#### Provider Factory

```python
# services/llm/__init__.py

def create_llm_provider(config: LLMConfig) -> LLMProvider:
    """Factory function to create the appropriate LLM provider."""
    providers = {
        "openai": OpenAIProvider,
        "anthropic": AnthropicProvider,
        "ollama": OllamaProvider,
    }

    provider_class = providers.get(config.provider)
    if not provider_class:
        raise ValueError(f"Unknown LLM provider: {config.provider}")

    return provider_class(config)
```

---

## 4. API Design

### 4.1 API Overview

| Endpoint Group | Base Path | Purpose |
|----------------|-----------|---------|
| Concepts | `/api/concepts` | Concept CRUD, hierarchy |
| Graph | `/api/graph` | Expansion, relationships |
| Works | `/api/works` | Work details, search |
| Search | `/api/search` | Text and NL search |
| Sessions | `/api/sessions` | User session management |
| Timeline | `/api/timeline` | Temporal aggregations |

### 4.2 Key Endpoints

```yaml
# Concept Endpoints
GET /api/concepts/{id}
  # Get single concept with metadata
  Response: ConceptNode

GET /api/concepts/{id}/hierarchy
  # Get ancestors and descendants
  Response: { ancestors: ConceptNode[], descendants: ConceptNode[] }

# Graph Endpoints
POST /api/graph/expand
  # Expand a concept node
  Request: { concept_id: string, include_works: boolean, limit: number }
  Response: ExpansionResult

GET /api/graph/path
  # Find path between two concepts
  Request: { from_id: string, to_id: string }
  Response: { path: ConceptNode[], edges: ConceptRelationship[] }

GET /api/graph/related
  # Get related concepts by co-occurrence
  Request: { concept_id: string, limit: number, min_score: number }
  Response: { concepts: ConceptNode[], relationships: ConceptRelationship[] }

# Work Endpoints
GET /api/works/{id}
  # Get work details
  Response: WorkNode

GET /api/works/search
  # Search works with filters
  Request: { query: string, topic_id?: string, year_range?: [number, number] }
  Response: { results: WorkNode[], total: number }

GET /api/works/representative
  # Get representative works for a concept
  Request: { concept_id: string, limit: number }
  Response: WorkNode[]

# Search Endpoints
GET /api/search/concepts
  # Text search over concepts
  Request: { query: string, limit: number }
  Response: ConceptNode[]

POST /api/search/nl
  # Natural language query
  Request: { query: string }
  Response: {
    interpreted_as: string,
    concepts: ConceptNode[],
    works: WorkNode[],
    suggestions: string[]
  }

# Session Endpoints
GET /api/sessions
  # List user sessions
  Response: ResearchSessionMeta[]

POST /api/sessions
  # Create new session
  Request: { name: string, seed_concepts: string[] }
  Response: ResearchSession

GET /api/sessions/{id}
  # Get session with full state
  Response: ResearchSession

PUT /api/sessions/{id}
  # Update session state
  Request: Partial<ResearchSession>
  Response: ResearchSession

DELETE /api/sessions/{id}
  # Delete session

POST /api/sessions/{id}/export
  # Export session
  Request: { format: 'full' | 'light' | 'shareable' }
  Response: binary file

POST /api/sessions/import
  # Import session from file
  Request: multipart file
  Response: ResearchSession

# Timeline Endpoints
GET /api/timeline/concept/{id}
  # Get temporal stats for concept
  Response: TemporalStats

GET /api/timeline/evolution
  # Get evolution data for animation
  Request: { concept_ids: string[], year_range: [number, number] }
  Response: { years: YearSnapshot[] }
```

### 4.3 Response Schemas

```typescript
// API Response Types

interface ExpansionResult {
  concept: ConceptNode;
  children: ConceptNode[];
  siblings: ConceptNode[];
  related: Array<{
    concept: ConceptNode;
    relationship: ConceptRelationship;
  }>;
  works?: WorkNode[];
}

interface YearSnapshot {
  year: number;
  concepts: Array<{
    id: string;
    works_count: number;
    citation_count: number;
    trend: 'up' | 'down' | 'stable';
  }>;
  new_concepts: string[];      // Concepts that emerged this year
  declining_concepts: string[]; // Concepts losing momentum
}

interface NLQueryResult {
  interpreted_as: string;      // "Find papers about transformers in NLP from 2020-2023"
  query_type: 'concept_search' | 'work_search' | 'exploration' | 'temporal';
  concepts: ConceptNode[];
  works: WorkNode[];
  filters_applied: {
    topic_ids?: string[];
    year_range?: [number, number];
    min_citations?: number;
  };
  suggestions: string[];       // Follow-up query suggestions
}
```

---

## 5. Database Schema

### 5.1 PostgreSQL Tables

```sql
-- Core concept table (pre-loaded from OpenAlex)
CREATE TABLE concepts (
    id VARCHAR(64) PRIMARY KEY,          -- e.g., "T10102"
    openalex_id VARCHAR(128) UNIQUE,     -- Full OpenAlex URL
    name VARCHAR(512) NOT NULL,
    description TEXT,
    keywords JSONB,                       -- Array of keywords
    level VARCHAR(32) NOT NULL,          -- 'domain', 'field', 'subfield', 'topic'
    parent_id VARCHAR(64) REFERENCES concepts(id),

    -- Metrics
    works_count INTEGER DEFAULT 0,
    citation_count INTEGER DEFAULT 0,

    -- Temporal
    counts_by_year JSONB,                -- [{year: 2020, count: 100}, ...]

    -- Metadata
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for hierarchy traversal
CREATE INDEX idx_concepts_parent ON concepts(parent_id);
CREATE INDEX idx_concepts_level ON concepts(level);

-- Full-text search
CREATE INDEX idx_concepts_search ON concepts
    USING gin(to_tsvector('english', name || ' ' || COALESCE(description, '')));

-- Concept relationships (computed + imported)
CREATE TABLE concept_relationships (
    id SERIAL PRIMARY KEY,
    source_id VARCHAR(64) REFERENCES concepts(id),
    target_id VARCHAR(64) REFERENCES concepts(id),
    relationship_type VARCHAR(32) NOT NULL,  -- 'sibling', 'co_occurrence', 'bridging'

    -- Strength metrics
    score FLOAT,                          -- 0-1 normalized
    co_occurrence_count INTEGER,

    -- Temporal
    first_year INTEGER,
    peak_year INTEGER,

    created_at TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE(source_id, target_id, relationship_type)
);

CREATE INDEX idx_relationships_source ON concept_relationships(source_id);
CREATE INDEX idx_relationships_target ON concept_relationships(target_id);

-- Works cache (populated on-demand)
CREATE TABLE works_cache (
    id VARCHAR(64) PRIMARY KEY,
    openalex_id VARCHAR(128) UNIQUE,
    title TEXT NOT NULL,
    abstract TEXT,
    publication_year INTEGER,
    cited_by_count INTEGER,
    primary_concept_id VARCHAR(64) REFERENCES concepts(id),

    -- Full topic/concept scores
    topic_scores JSONB,                   -- [{id: "T10102", score: 0.95}, ...]
    concept_scores JSONB,

    -- Citation data
    counts_by_year JSONB,

    -- Flags
    is_seminal BOOLEAN DEFAULT FALSE,
    is_representative BOOLEAN DEFAULT FALSE,

    -- Metadata
    fetched_at TIMESTAMPTZ DEFAULT NOW(),

    CONSTRAINT works_year_check CHECK (publication_year > 1900)
);

CREATE INDEX idx_works_concept ON works_cache(primary_concept_id);
CREATE INDEX idx_works_year ON works_cache(publication_year);
CREATE INDEX idx_works_citations ON works_cache(cited_by_count DESC);

-- User sessions
CREATE TABLE sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id VARCHAR(128),                 -- Optional, for multi-user
    name VARCHAR(256) NOT NULL,

    -- State
    seed_concepts JSONB,                  -- Initial concepts
    explored_nodes JSONB,                 -- Exploration history
    viewport_state JSONB,

    -- Annotations
    bookmarks JSONB,
    notes JSONB,

    -- Timestamps
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_updated ON sessions(updated_at DESC);
```

### 5.2 Hierarchy Query Example

```sql
-- Get full ancestor path for a concept
WITH RECURSIVE ancestors AS (
    -- Base case: start with the concept
    SELECT id, name, level, parent_id, 0 as depth
    FROM concepts
    WHERE id = 'T10102'

    UNION ALL

    -- Recursive case: get parent
    SELECT c.id, c.name, c.level, c.parent_id, a.depth + 1
    FROM concepts c
    JOIN ancestors a ON c.id = a.parent_id
)
SELECT * FROM ancestors ORDER BY depth DESC;

-- Get descendants to a certain depth
WITH RECURSIVE descendants AS (
    SELECT id, name, level, parent_id, 0 as depth
    FROM concepts
    WHERE id = 'fields/17'  -- Computer Science field

    UNION ALL

    SELECT c.id, c.name, c.level, c.parent_id, d.depth + 1
    FROM concepts c
    JOIN descendants d ON c.parent_id = d.id
    WHERE d.depth < 2  -- Limit depth
)
SELECT * FROM descendants;
```

---

## 6. Caching Strategy

### 6.1 Cache Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                      CACHE ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Layer 1: Browser (IndexedDB)                                   │
│  ├── Session state (permanent)                                  │
│  ├── Explored concepts (session lifetime)                       │
│  └── Recent works (LRU, 1000 items)                            │
│                                                                  │
│  Layer 2: Backend Memory (per-request)                          │
│  └── Parsed/transformed objects                                 │
│                                                                  │
│  Layer 3: Redis                                                  │
│  ├── OpenAlex API responses (TTL-based)                         │
│  │   ├── Topics: 24 hours                                       │
│  │   ├── Works: 1 hour                                          │
│  │   └── Search results: 15 minutes                            │
│  └── Computed relationships (24 hours)                          │
│                                                                  │
│  Layer 4: PostgreSQL                                            │
│  ├── Concepts (permanent, refreshed weekly)                     │
│  ├── Relationships (permanent, recomputed daily)               │
│  └── Works cache (LRU eviction)                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 6.2 Cache Keys

```python
# Redis cache key patterns
CACHE_KEYS = {
    # OpenAlex raw responses
    "openalex:topic:{id}": "24h TTL",
    "openalex:works:search:{hash}": "1h TTL",
    "openalex:works:{id}": "1h TTL",

    # Computed data
    "graph:expansion:{concept_id}": "24h TTL",
    "graph:related:{concept_id}": "24h TTL",
    "timeline:stats:{concept_id}": "24h TTL",

    # Search
    "search:concepts:{query_hash}": "15m TTL",
    "search:nl:{query_hash}": "15m TTL",
}
```

---

## 7. Background Jobs

### 7.1 Scheduled Tasks

| Job | Schedule | Purpose |
|-----|----------|---------|
| `sync_topics` | Weekly | Refresh topics from OpenAlex |
| `compute_relationships` | Daily | Recalculate co-occurrence scores |
| `evict_stale_works` | Daily | Remove old cached works |
| `generate_discovery_hints` | Daily | Pre-compute suggestions |
| `update_temporal_stats` | Weekly | Refresh temporal aggregates |

### 7.2 Job Implementation

```python
# Background job for relationship computation
async def compute_cooccurrence_relationships():
    """
    Compute co-occurrence relationships between topics.
    Samples works from each topic pair and calculates overlap.
    """
    topics = await get_all_topics()

    for i, topic_a in enumerate(topics):
        for topic_b in topics[i+1:]:
            # Sample works from each topic
            works_a = await sample_works(topic_a.id, limit=1000)
            works_b = await sample_works(topic_b.id, limit=1000)

            # Calculate Jaccard similarity on work IDs
            set_a = {w.id for w in works_a}
            set_b = {w.id for w in works_b}

            intersection = len(set_a & set_b)
            union = len(set_a | set_b)

            if intersection > 10:  # Minimum threshold
                score = intersection / union
                await upsert_relationship(
                    source_id=topic_a.id,
                    target_id=topic_b.id,
                    relationship_type='co_occurrence',
                    score=score,
                    co_occurrence_count=intersection,
                )
```

---

## 8. Deployment Architecture

### 8.1 Development

```yaml
# docker-compose.yml for local dev
services:
  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    volumes:
      - ./frontend:/app
    command: npm run dev

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    volumes:
      - ./backend:/app
    environment:
      - DATABASE_URL=postgresql://postgres:postgres@db:5432/hecate
      - REDIS_URL=redis://redis:6379
    command: uvicorn src.main:app --reload --host 0.0.0.0

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: hecate
      POSTGRES_PASSWORD: postgres
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

### 8.2 Production Options

```
┌─────────────────────────────────────────────────────────────────┐
│                   PRODUCTION DEPLOYMENT                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Option A: Simple (Single VPS)                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  VPS (4GB+ RAM)                                          │   │
│  │  ├── Nginx (reverse proxy + static)                     │   │
│  │  ├── FastAPI (Gunicorn + Uvicorn)                       │   │
│  │  ├── PostgreSQL                                          │   │
│  │  └── Redis                                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Option B: Scalable (Cloud)                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  CDN (Cloudflare/Vercel)                                 │   │
│  │       │                                                   │   │
│  │       ▼                                                   │   │
│  │  Static Frontend (Vercel/Netlify)                        │   │
│  │       │                                                   │   │
│  │       ▼                                                   │   │
│  │  API (Fly.io / Railway / Render)                         │   │
│  │       │                                                   │   │
│  │       ├──► Managed PostgreSQL (Supabase/Neon)            │   │
│  │       └──► Managed Redis (Upstash)                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 9. Technology Decisions Summary

| Category | Choice | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| **Frontend** |
| State Management | Zustand | Jotai | Centralized store, easy serialization, larger community |
| Graph Visualization | D3.js + React | React Flow | Better for exploration vs. building, full layout control |
| Animation | Motion (Framer Motion) | React Spring, GSAP | Simple API, 12M+ downloads, great for micro-interactions |
| **Backend** |
| OLTP Database | PostgreSQL | SQLite | Sessions, API serving, mature ecosystem |
| OLAP Compute | DuckDB | PostgreSQL only | 100-1000x faster for aggregations, embedded |
| LLM Integration | Configurable | Single provider | User choice: OpenAI, Anthropic, Ollama |
| **Data Flow** |
| API Cache | Redis | In-memory | TTL-based, shared across instances |
| Session Storage | IndexedDB + PostgreSQL | LocalStorage | Large data, offline support, sync |

---

## 10. Security Considerations

| Concern | Mitigation |
|---------|------------|
| API Rate Limiting | Rate limit per IP/user, respect OpenAlex limits |
| Input Validation | Pydantic schemas, SQL parameterization |
| Session Security | UUID session IDs, optional auth layer |
| Data Privacy | No PII stored, sessions tied to anonymous IDs |
| CORS | Restrict to known frontend origins |
| Export Files | Validate on import, sanitize content |

---

## 11. Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| Initial load | < 2s | Pre-load base hierarchy, lazy load details |
| Concept expansion | < 500ms | Cache relationships, batch OpenAlex calls |
| Graph render (100 nodes) | 60fps | Virtualization, WebGL if needed |
| Search response | < 300ms | PostgreSQL FTS, cached results |
| Session save | < 100ms | Debounced auto-save, IndexedDB |

---

*Last updated: 2026-01-31*
