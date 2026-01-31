# Hecate: Overall Design

> A concept-first, temporal, graph-based academic research exploration tool

---

## Terminology

> **Important**: This section clarifies how Hecate terminology maps to external data sources.

| Hecate Term | Definition | OpenAlex Mapping |
|-------------|------------|------------------|
| **concept** | A research area, idea, or topic that users explore | Primarily **Topics** (~4,500), supplemented by **Concepts** on works for fine-grained tagging |
| **ConceptNode** | Our internal data model for a concept | `Topic` object from `/topics` API |
| **work** | A scholarly publication (paper, article, etc.) | `Work` object from `/works` API |
| **relationship** | Connection between concepts | Computed from co-occurrence + `siblings` from Topics |

**Why "concept" instead of "topic"?**
- "Concept" better captures the semantic richness of research ideas
- Aligns with our design philosophy: "concepts are first-class citizens"
- Avoids tight coupling to OpenAlex terminology (allows future data source flexibility)

**OpenAlex entity status:**
- `Topics` - Current, actively maintained (~4,500 items)
- `Concepts` - Deprecated as standalone entity, but still available on Works (~65K tags)

---

## 1. Background & Problem Statement

Academic research discovery tools today are largely **paper-centric** and **static**. Current approaches fall short when it comes to sense-making questions such as:

- How do concepts evolve over time?
- How do ideas branch, converge, or fade?
- What adjacent concepts should I explore next if I want to go deeper?

### Gaps in Existing Tools

| Limitation | Description |
|------------|-------------|
| Time as filter only | Existing tools treat time as a filtering dimension, not a structural one |
| Oversimplified relationships | Conceptual relationships are hidden or flattened |
| High prior knowledge required | Users must know what to search for upfront |

**There is a gap for a concept-first, temporal, and graph-based exploration tool.**

---

## 2. Goals

### 2.1 Progressive Exploration
Enable users to explore topics by expanding layer by layer, starting from a seed concept and drilling deeper organically.

### 2.2 Explicit Visual Connections
Make connections between **concepts**, **papers**, and **time** explicit and visual—not hidden behind search results.

### 2.3 Low-Barrier Querying
Allow users with limited schema/API knowledge to query the system naturally using plain language.

---

## 3. Primary Use Cases

### UC-1: Concept Expansion
- **Input**: User enters a concept (e.g., "transformer architecture")
- **Output**: System surfaces:
  - Closely related concepts
  - Seminal and representative papers
  - Concept hierarchy and co-occurrence links
- **Interaction**: User can expand any node to go deeper

### UC-2: Temporal Concept Evolution
- **Input**: User selects a concept or concept cluster
- **Output**: Visualization of how concepts emerge, peak, and decline over time
- **Interaction**: Interactive timeline with animated or stepwise graph evolution

### UC-3: Guided Discovery
- **System behavior**: Proactively highlights:
  - Emerging adjacent concepts
  - Bridging concepts between fields
- **Design intent**: Answer "What should I look at next?"

### UC-4: Natural Language Querying
- **Input**: User asks questions in plain English (e.g., "What concepts led to the development of attention mechanisms?")
- **Output**: System translates to structured queries and returns visual results

---

## 4. Data Foundation

### Primary Source: OpenAlex

[OpenAlex](https://openalex.org/) provides:
- Works (papers, articles)
- Concepts (hierarchical tagging)
- Citation relationships
- Publication years
- Rich metadata

### Key Advantages

| Advantage | Benefit |
|-----------|---------|
| Open | No vendor lock-in, free access |
| Reproducible | Consistent data for research |
| Vendor-neutral | No proprietary dependencies |
| Scalable | Supports large-scale graph analysis |

---

## 5. Design Principles

### 5.1 Conceptual
> **Concepts are first-class citizens. Papers are evidence, not the root.**

The system is organized around concepts. Papers serve as supporting evidence and entry points, but the primary navigation and sense-making happens at the concept level.

### 5.2 Technical
- **Decoupled**: Clear separation between data, logic, and presentation
- **Modular**: Components can be developed, tested, and replaced independently
- **Scalable**: Architecture supports growth in data volume and user load

---

## 6. Functional Requirements

| Requirement | Description |
|-------------|-------------|
| **Graph Exploration** | Interactive node-based exploration of concept relationships |
| **Temporal Visualization** | Time-aware views showing concept evolution |
| **Progressive Expansion** | Drill-down capability from high-level to detailed views |
| **Natural Language Interface** | Query system using plain language |

---

## Appendix

### A. Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Primary taxonomy | OpenAlex Topics (4,500) | Actively maintained, clean 4-level hierarchy |
| Fine-grained tags | OpenAlex Concepts on Works | 65K concepts for higher granularity |
| Cross-topic relationships | Computed from co-occurrence | Deprecated API fields unavailable |
| Scoring | OpenAlex scores first | Evaluate accuracy through usage, iterate |
| Temporal granularity | Year-level | Aligns with academic publishing cadence |
| Session persistence | Browser IndexedDB + Backend sync | Enables offline + continuous research |

### B. Related Design Documents
- [Data Model](./DATA_MODEL.md) - Entity definitions, graph schema, data pipeline
- [Technical Architecture](./TECHNICAL_ARCHITECTURE.md) - System design, API, deployment
- [UX/UI Design](./UX_UI_DESIGN.md) - Interface design, interactions, wireframes
- [Implementation Roadmap](./IMPLEMENTATION_ROADMAP.md) - Phases, MVP scope, milestones

### C. External References
- [OpenAlex Documentation](https://docs.openalex.org/)
- [OpenAlex API](https://api.openalex.org/)

---

*Last updated: 2026-01-31*
