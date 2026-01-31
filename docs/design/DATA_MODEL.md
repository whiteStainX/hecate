# Hecate: Data Model Design

> Mapping OpenAlex data to a concept-first, temporal, graph-based model

---

## Terminology Mapping

| Hecate | OpenAlex Source | API Endpoint | Notes |
|--------|-----------------|--------------|-------|
| `ConceptNode` | **Topic** | `/topics/{id}` | Primary source for hierarchy and metadata |
| `ConceptNode` (fine-grained) | **Concept** (on Work) | `work.concepts[]` | Secondary source for detailed tagging |
| `WorkNode` | **Work** | `/works/{id}` | Papers, articles, datasets |
| `ConceptRelationship` (hierarchical) | Topic hierarchy | `/domains`, `/fields`, `/subfields` | Parent-child relationships |
| `ConceptRelationship` (sibling) | `topic.siblings` | `/topics/{id}` | Same-level related topics |
| `ConceptRelationship` (co-occurrence) | **Computed** | N/A | Derived from works tagged with multiple topics |

**Key distinction:**
- OpenAlex **Topics** (~4,500) → Our primary concept source (current, maintained)
- OpenAlex **Concepts** (~65,000) → Deprecated as entity, but still used for fine-grained work tagging

---

## 1. OpenAlex Data Landscape

### 1.1 Available Entities

| Entity | Count | Description |
|--------|-------|-------------|
| **Works** | 240M+ | Papers, articles, datasets, theses |
| **Topics** | ~4,500 | ML-classified research areas (replacing Concepts) |
| **Concepts** | ~65,000 | Legacy hierarchical tags (deprecated) |
| **Authors** | - | Researchers |
| **Sources** | - | Journals, venues |
| **Institutions** | - | Universities, orgs |

### 1.2 Topics Hierarchy (Primary for Hecate)

```
Domain (4)          <- Physical Sciences, Life Sciences, Social Sciences, Health Sciences
    └── Field (26)          <- e.g., Physics and Astronomy, Computer Science, Medicine
        └── Subfield (252)      <- e.g., Artificial Intelligence, Nuclear Physics
            └── Topic (~4,500)      <- e.g., "Transformer neural networks", "Quantum computing"
```

**Hierarchy endpoints available:**
- `/domains` - Returns all 4 domains with their fields list
- `/fields` - Returns all 26 fields with domain/subfields
- `/subfields` - Returns all 252 subfields with topics list
- `/topics` - Returns all ~4,500 topics with full hierarchy embedded

### 1.3 Key Work Fields for Our Use Cases

| Field | Type | Use Case |
|-------|------|----------|
| `id` | string | Unique identifier |
| `title` / `display_name` | string | Display |
| `publication_year` | int | Temporal analysis |
| `publication_date` | ISO date | Fine-grained temporal |
| `cited_by_count` | int | Influence/importance |
| `counts_by_year` | array | Citation trajectory |
| `primary_topic` | object | Main classification |
| `topics` | array | Multiple topic assignments with scores |
| `referenced_works` | array[id] | Outgoing citations (what it cites) |
| `related_works` | array[id] | Algorithmically similar works |
| `authorships` | array | Author-institution pairs |

### 1.4 Key Topic Fields

| Field | Type | Use Case |
|-------|------|----------|
| `id` | string | Unique identifier |
| `display_name` | string | Label |
| `description` | string | AI-generated description |
| `keywords` | array[string] | Representative terms |
| `domain` | object | Top-level classification |
| `field` | object | Mid-level classification |
| `subfield` | object | Narrow classification |
| `works_count` | int | Topic size |
| `cited_by_count` | int | Topic influence |
| `siblings` | array | Related topics at same level |

### 1.5 Legacy Concepts (API Status)

**Important finding:** Concept relationship fields are deprecated at API level:
- `ancestors`: Returns `null`
- `related_concepts`: Returns `null`
- `counts_by_year`: Returns `null`

**However**, Concepts are still available on Works:
```json
// Work.concepts array - still populated
{
  "id": "https://openalex.org/C154945302",
  "display_name": "Artificial intelligence",
  "level": 1,
  "score": 0.68  // Confidence score 0-1
}
```

**Strategy:** Use Topics for hierarchy + siblings, use Concepts on works for finer-grained tagging (65K vs 4.5K). Compute relationships ourselves from co-occurrence.

### 1.6 Score Systems Available

| Score Type | Source | Range | Description |
|------------|--------|-------|-------------|
| Topic score on Work | `work.topics[].score` | 0-1 | ML confidence that work belongs to topic |
| Concept score on Work | `work.concepts[].score` | 0-1 | ML confidence for concept tagging |
| Citation percentile | `work.cited_by_percentile_year` | 0-100 | Relative to same-year publications |
| FWCI | `work.fwci` | 0-∞ | Field-weighted citation impact |

**Decision:** Use OpenAlex scores as primary signal initially, evaluate accuracy through usage.

---

## 2. Hecate Data Model

### 2.1 Design Principles

1. **Concepts as first-class citizens** - Topics/Concepts are primary, Works are evidence
2. **Time as structure** - Temporal data is core, not just a filter
3. **Relationships are explicit** - Graph edges are modeled, not derived on-the-fly
4. **Progressive detail** - Support drill-down from domain → topic → work
5. **Hybrid approach** - Use Topics (current) + Concepts (relationships) strategically

### 2.2 Core Entities

#### 2.2.1 `ConceptNode`

Our unified abstraction representing a research area.

**OpenAlex mapping:**
- Primary source: `Topic` object from `/topics` API
- Hierarchy: `Domain` → `Field` → `Subfield` → `Topic`
- The `openalex_id` field stores the Topic ID (e.g., `T10102`)

```typescript
interface ConceptNode {
  // Identity
  id: string;                      // Hecate internal ID
  openalex_id: string;             // OpenAlex Topic ID (e.g., "T10102")
  wikidata_id?: string;            // For external linking

  // Display
  name: string;
  description?: string;
  keywords: string[];

  // Hierarchy
  level: 'domain' | 'field' | 'subfield' | 'topic';
  parent_id?: string;              // Parent ConceptNode

  // Metrics (aggregated)
  works_count: number;
  citation_count: number;

  // Temporal metrics (key for UC-2)
  temporal_stats: TemporalStats;
}

interface TemporalStats {
  first_appearance_year: number;
  peak_year: number;               // Year with most publications
  counts_by_year: YearCount[];     // Works per year
  citations_by_year: YearCount[];  // Citations per year
  trend: 'emerging' | 'stable' | 'declining' | 'volatile';
}

interface YearCount {
  year: number;
  count: number;
}
```

#### 2.2.2 `ConceptRelationship`

Explicit edges between concepts for graph exploration.

```typescript
interface ConceptRelationship {
  id: string;
  source_id: string;               // ConceptNode ID
  target_id: string;               // ConceptNode ID

  relationship_type: RelationshipType;

  // Strength metrics
  score: number;                   // 0-100, from OpenAlex or computed
  co_occurrence_count: number;     // Papers tagged with both

  // Temporal (when did this relationship emerge?)
  first_co_occurrence_year?: number;
  peak_co_occurrence_year?: number;
}

type RelationshipType =
  | 'hierarchical'     // Parent-child in taxonomy
  | 'sibling'          // Same parent
  | 'related'          // OpenAlex related_concepts
  | 'co_occurrence'    // Frequently appear together on works
  | 'citation_flow'    // Concepts often cited by each other's works
  | 'bridging';        // Connects otherwise distant fields
```

#### 2.2.3 `WorkNode`

Papers as evidence nodes, not primary navigation.

```typescript
interface WorkNode {
  // Identity
  id: string;
  openalex_id: string;
  doi?: string;

  // Display
  title: string;
  abstract?: string;

  // Temporal
  publication_year: number;
  publication_date?: string;

  // Metrics
  cited_by_count: number;
  citation_percentile?: number;    // Relative to same year/field

  // Classification
  primary_concept_id: string;      // Links to ConceptNode
  concept_scores: ConceptScore[];  // All assigned concepts with scores

  // Flags for discovery
  is_seminal: boolean;             // High influence in concept
  is_representative: boolean;      // Good example of concept
}

interface ConceptScore {
  concept_id: string;
  score: number;                   // Confidence 0-1
}
```

#### 2.2.4 `WorkRelationship`

Citation and similarity links between works.

```typescript
interface WorkRelationship {
  id: string;
  source_id: string;
  target_id: string;

  relationship_type: 'cites' | 'related' | 'same_concept';
}
```

### 2.3 Derived/Computed Data

For efficient querying and discovery features.

#### 2.3.1 `ConceptEvolution`

Pre-computed temporal evolution for UC-2.

```typescript
interface ConceptEvolution {
  concept_id: string;

  // Lifecycle stages
  emergence_period: [number, number];   // Years when concept emerged
  growth_period: [number, number];      // Rapid growth years
  maturity_period?: [number, number];   // Stable period
  decline_period?: [number, number];    // If applicable

  // Key works in each phase
  seminal_works: string[];              // WorkNode IDs
  peak_works: string[];                 // Most cited during peak

  // Branching/merging events
  branched_from?: string[];             // Parent concepts
  merged_into?: string[];               // If concept converged
  spawned_concepts?: string[];          // Child concepts that emerged
}
```

#### 2.3.2 `DiscoveryHint`

Pre-computed suggestions for UC-3 (Guided Discovery).

```typescript
interface DiscoveryHint {
  id: string;
  source_concept_id: string;       // User is exploring this
  suggested_concept_id: string;    // We suggest exploring this

  hint_type: HintType;
  reason: string;                  // Human-readable explanation
  confidence: number;              // 0-1

  created_at: string;              // When hint was computed
}

type HintType =
  | 'emerging_adjacent'    // Growing concept near user's focus
  | 'bridging'             // Connects user's field to another
  | 'foundational'         // Important ancestor concept
  | 'trending'             // Currently hot in this area
  | 'underexplored';       // Related but low attention
```

---

## 3. Graph Schema

### 3.1 Node Types

```
┌─────────────────────────────────────────────────────────────────┐
│                         NODES                                    │
├─────────────────────────────────────────────────────────────────┤
│  ConceptNode                                                     │
│  ├── level: domain    (4 nodes)                                 │
│  ├── level: field     (20+ nodes)                               │
│  ├── level: subfield  (250+ nodes)                              │
│  └── level: topic     (4,500 nodes)                             │
├─────────────────────────────────────────────────────────────────┤
│  WorkNode             (subset of 240M, loaded on demand)        │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Edge Types

```
┌─────────────────────────────────────────────────────────────────┐
│                         EDGES                                    │
├─────────────────────────────────────────────────────────────────┤
│  Concept → Concept                                               │
│  ├── PARENT_OF        (hierarchical)                            │
│  ├── SIBLING_OF       (same parent)                             │
│  ├── RELATED_TO       (scored similarity)                       │
│  ├── CO_OCCURS_WITH   (appear together on works)                │
│  └── BRIDGES_TO       (cross-field connection)                  │
├─────────────────────────────────────────────────────────────────┤
│  Work → Concept                                                  │
│  ├── TAGGED_WITH      (primary or secondary)                    │
├─────────────────────────────────────────────────────────────────┤
│  Work → Work                                                     │
│  ├── CITES            (citation)                                │
│  └── SIMILAR_TO       (algorithmic similarity)                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3.3 Visual Representation

```
                    ┌──────────────┐
                    │   Domain     │
                    │ (Physical    │
                    │  Sciences)   │
                    └──────┬───────┘
                           │ PARENT_OF
              ┌────────────┼────────────┐
              ▼            ▼            ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │  Field   │ │  Field   │ │  Field   │
        │(Physics) │ │(Comp Sci)│ │(Math)    │
        └────┬─────┘ └────┬─────┘ └────┬─────┘
             │            │            │
             │     RELATED_TO          │
             │      ◄─────────────►    │
             │            │            │
        ┌────┴────┐  ┌────┴────┐  ┌────┴────┐
        │Subfield │  │Subfield │  │Subfield │
        │(Quantum)│  │  (AI)   │  │(Algebra)│
        └────┬────┘  └────┬────┘  └────┬────┘
             │            │            │
             │   BRIDGES_TO            │
             │  ◄─────────────────►    │
             │            │            │
        ┌────┴────┐  ┌────┴────┐  ┌────┴────┐
        │ Topic   │  │ Topic   │  │ Topic   │
        │(Quantum │  │(Transf- │  │(Quantum │
        │ Comp)   │◄─┤ormers)  ├─►│ Algebra)│
        └────┬────┘  └────┬────┘  └────┬────┘
             │            │            │
             │   TAGGED_WITH           │
             ▼            ▼            ▼
        ┌─────────────────────────────────┐
        │            Works                │
        │  ┌─────┐ ┌─────┐ ┌─────┐       │
        │  │Paper│→│Paper│→│Paper│       │
        │  └─────┘ └─────┘ └─────┘       │
        │         CITES                   │
        └─────────────────────────────────┘
```

---

## 4. Data Pipeline Strategy

### 4.1 What We Import vs. Compute

| Data | Source | Strategy |
|------|--------|----------|
| Topics hierarchy | OpenAlex API | Import directly |
| Topic metadata | OpenAlex API | Import directly |
| Concept relationships | OpenAlex Concepts | Import `related_concepts` |
| Works (subset) | OpenAlex API | Import on-demand, cache |
| Co-occurrence scores | Computed | Aggregate from work tagging |
| Temporal stats | Computed | Aggregate from `counts_by_year` |
| Discovery hints | Computed | Periodic batch job |
| Bridging concepts | Computed | Graph analysis |

### 4.2 Suggested Import Priority

1. **Phase 1: Core Graph**
   - All Topics (~4,500)
   - Topic hierarchy (domain/field/subfield)
   - Topic siblings relationships

2. **Phase 2: Relationships**
   - Import legacy Concepts (~65,000) for `related_concepts`
   - Map Concepts ↔ Topics where possible
   - Compute co-occurrence from work samples

3. **Phase 3: Works (On-Demand)**
   - Don't bulk import all 240M works
   - Fetch when user explores a topic
   - Cache seminal/representative works per topic

4. **Phase 4: Computed Analytics**
   - Temporal stats per concept
   - Discovery hints
   - Bridging concept detection

---

## 5. Mapping to Use Cases

| Use Case | Primary Entities | Key Queries |
|----------|------------------|-------------|
| UC-1: Concept Expansion | ConceptNode, ConceptRelationship | Get related concepts, get hierarchy, get representative works |
| UC-2: Temporal Evolution | ConceptNode.temporal_stats, ConceptEvolution | Get counts by year, get lifecycle stages |
| UC-3: Guided Discovery | DiscoveryHint, ConceptRelationship | Get emerging adjacent, get bridging concepts |
| UC-4: Natural Language | All | Translate NL → filters/graph queries |

---

## 6. Design Decisions

### 6.1 Topics vs Concepts → Hybrid Compute Strategy

**Decision:** Use Topics as primary structure, compute rich relationships ourselves.

| Data | Source | Rationale |
|------|--------|-----------|
| Hierarchy | Topics API | Clean 4-level structure, actively maintained |
| Siblings | Topics API | Available via `siblings` field |
| Fine-grained tags | Concepts on Works | 65K concepts vs 4.5K topics = higher granularity |
| Cross-topic relationships | **Computed** | Derive from work co-tagging patterns |

**Relationship computation strategy:**
```
Co-occurrence score = count(works tagged with both A and B) / min(works_A, works_B)
```

### 6.2 Scoring Strategy → OpenAlex First

**Decision:** Use OpenAlex scores as baseline, iterate based on user feedback.

- Topic/concept scores on works: Use directly (0-1 confidence)
- Relationship strength: Compute from co-occurrence + OpenAlex siblings
- Importance: Use `cited_by_count` and `cited_by_percentile_year`

**Future:** May introduce user feedback signals (bookmarks, expansions) to personalize.

### 6.3 Temporal Granularity → Year-Level

**Decision:** Year-level for primary analysis.

- OpenAlex `counts_by_year` provides clean yearly aggregates
- Publication dates available for drill-down if needed
- Academic publishing cadence aligns with yearly analysis

## 7. Open Questions

1. **Co-occurrence sampling**: How many works to sample per topic for relationship computation?
2. **Relationship threshold**: Minimum co-occurrence score to create an edge?
3. **Refresh strategy**: How often to recompute derived relationships?

---

## 8. Session & Storage Architecture

> Enable continuous research experience: pause, resume, export, re-open

### 8.1 Design Goals

1. **Continuous sessions** - User can close browser, return later, continue where they left off
2. **Fast exploration** - Frequently accessed data cached locally
3. **Exportable** - User can export their exploration graph for sharing or backup
4. **Portable** - Exported sessions can be re-imported and continued

### 8.2 Storage Tiers

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         STORAGE ARCHITECTURE                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐     │
│  │   TIER 1        │    │   TIER 2        │    │   TIER 3        │     │
│  │   Base Graph    │    │   Session Data  │    │   Live API      │     │
│  ├─────────────────┤    ├─────────────────┤    ├─────────────────┤     │
│  │ • All Topics    │    │ • User sessions │    │ • Work details  │     │
│  │ • Hierarchy     │    │ • Explored nodes│    │ • Fresh metrics │     │
│  │ • Siblings      │    │ • Expanded works│    │ • Search results│     │
│  │ • Pre-computed  │    │ • Annotations   │    │                 │     │
│  │   relationships │    │ • Bookmarks     │    │                 │     │
│  ├─────────────────┤    ├─────────────────┤    ├─────────────────┤     │
│  │ Backend DB      │    │ Per-user store  │    │ OpenAlex API    │     │
│  │ (PostgreSQL)    │    │ (SQLite/IndexDB)│    │ (HTTP + cache)  │     │
│  └─────────────────┘    └─────────────────┘    └─────────────────┘     │
│                                                                          │
│         Shared, static         User-specific        On-demand           │
│         Load once              Persistent           Cached briefly      │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.3 Research Session Model

```typescript
interface ResearchSession {
  id: string;                        // UUID
  name: string;                      // User-provided name
  created_at: string;
  updated_at: string;

  // Exploration state
  seed_concepts: string[];           // Starting points
  explored_nodes: ExploredNode[];    // Concepts user has visited
  expanded_works: string[];          // Works user has loaded

  // User annotations
  bookmarks: Bookmark[];
  notes: Note[];
  custom_tags: CustomTag[];

  // Graph state (for visualization)
  viewport: ViewportState;
  visible_nodes: string[];
  layout_positions: Record<string, Position>;

  // Temporal state
  time_filter?: TimeRange;
  current_timeline_year?: number;
}

interface ExploredNode {
  concept_id: string;
  first_visited_at: string;
  visit_count: number;
  expanded: boolean;                 // Did user expand children?
  depth_from_seed: number;           // How many hops from seed
}

interface Bookmark {
  id: string;
  target_type: 'concept' | 'work';
  target_id: string;
  created_at: string;
  note?: string;
}

interface Note {
  id: string;
  target_type: 'concept' | 'work' | 'session';
  target_id: string;
  content: string;                   // Markdown
  created_at: string;
  updated_at: string;
}

interface ViewportState {
  center_x: number;
  center_y: number;
  zoom: number;
}
```

### 8.4 Caching Strategy

```
┌──────────────────────────────────────────────────────────────────┐
│                      CACHE HIERARCHY                              │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Request: Get works for Topic T10102                             │
│                                                                   │
│  1. Check Session Cache (IndexedDB)                              │
│     └── HIT? Return cached works                                 │
│     └── MISS? Continue                                           │
│                                                                   │
│  2. Check API Response Cache (Redis/Memory)                      │
│     └── HIT (< 1 hour old)? Return + store in session            │
│     └── MISS or STALE? Continue                                  │
│                                                                   │
│  3. Fetch from OpenAlex API                                      │
│     └── Store in API cache (TTL: 1 hour)                         │
│     └── Store in session cache (permanent for session)           │
│     └── Return                                                   │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

**Cache invalidation:**
- API cache: TTL-based (1 hour for works, 24 hours for topics)
- Session cache: Never auto-invalidate, user can refresh manually
- Base graph: Refresh weekly via background job

### 8.5 Export Format

```typescript
interface SessionExport {
  version: "1.0";
  exported_at: string;
  session: ResearchSession;

  // Embedded data for offline viewing
  embedded_concepts: ConceptNode[];    // All explored concepts
  embedded_works: WorkNode[];          // All expanded works
  embedded_relationships: ConceptRelationship[];

  // Checksum for integrity
  checksum: string;
}
```

**Export options:**
- **Full export** (`.hecate`): Complete session with embedded data, can re-import
- **Light export** (`.hecate-ref`): Session state only, re-fetches data on import
- **Shareable** (`.json`): Read-only snapshot for sharing

### 8.6 Session Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                     SESSION LIFECYCLE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐                │
│  │  Create  │────►│  Active  │────►│  Saved   │                │
│  └──────────┘     └──────────┘     └──────────┘                │
│       │                │                 │                       │
│       │                │    ┌────────────┘                       │
│       ▼                ▼    ▼                                    │
│  User enters      Auto-save     User closes                      │
│  seed concept     every 30s     browser                          │
│                                                                  │
│  ┌──────────┐     ┌──────────┐     ┌──────────┐                │
│  │  Resume  │◄────│  Saved   │────►│  Export  │                │
│  └──────────┘     └──────────┘     └──────────┘                │
│       │                                  │                       │
│       │                                  ▼                       │
│       ▼                            .hecate file                  │
│  Continue                                                        │
│  exploration                                                     │
│                                                                  │
│  ┌──────────┐                     ┌──────────┐                  │
│  │  Import  │◄────────────────────│  Share   │                  │
│  └──────────┘                     └──────────┘                  │
│       │                                                          │
│       ▼                                                          │
│  Creates new                                                     │
│  session from                                                    │
│  export file                                                     │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 8.7 Storage Technology Choices

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Base Graph | PostgreSQL | Relational + JSONB, good for hierarchy |
| Session (Browser) | IndexedDB | Large storage, async, persistent |
| Session (Backend) | PostgreSQL | Same DB, user table |
| API Cache | Redis or In-memory | Fast TTL-based cache |
| Export Files | JSON + gzip | Portable, compressible |

**Alternative consideration:** SQLite for backend simplicity (single file, embeddable).

---

## 9. Technology Considerations

| Concern | Options | Notes |
|---------|---------|-------|
| Graph Storage | PostgreSQL + recursive CTEs, Neo4j | PostgreSQL sufficient for 4-level hierarchy |
| Time-Series | PostgreSQL arrays | `counts_by_year` fits in JSONB |
| API Cache | Redis, In-memory LRU | Redis if multi-instance, else memory |
| Session Storage | IndexedDB (browser), PostgreSQL (backend) | Hybrid for offline + sync |
| Search | PostgreSQL FTS, Typesense | Start with pg_trgm, upgrade if needed |
| Export | JSON + gzip | Standard, portable |

---

*Last updated: 2026-01-31*
