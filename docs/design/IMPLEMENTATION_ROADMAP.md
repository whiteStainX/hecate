# Hecate: Implementation Roadmap

> Phased approach from MVP to full product

---

## Overview

| Phase | Focus | Goal |
|-------|-------|------|
| **Phase 1** | Foundation | Core graph exploration working end-to-end |
| **Phase 2** | Temporal | Time-based visualization and evolution |
| **Phase 3** | Intelligence | NL queries and guided discovery |
| **Phase 4** | Polish | Sessions, export, performance optimization |

---

## Phase 1: Foundation (MVP)

> Goal: User can search a concept and explore related concepts visually

### 1.1 Backend Core
- [ ] FastAPI project setup with uv
- [ ] OpenAlex proxy service with caching (Redis)
- [ ] PostgreSQL schema: `concepts`, `concept_relationships`
- [ ] API endpoints: `/concepts/{id}`, `/concepts/search`, `/graph/expand`
- [ ] Initial data import: Topics hierarchy (~4,500)

### 1.2 Frontend Core
- [ ] Vite + React + TypeScript setup
- [ ] Zustand stores: `graphStore`, basic state
- [ ] D3 force-directed graph canvas
- [ ] Concept node component (click to select, double-click to expand)
- [ ] Search bar with autocomplete
- [ ] Basic detail panel (concept info)

### 1.3 Integration
- [ ] Frontend ↔ Backend API connection
- [ ] Basic error handling (loading states, API errors)

**Deliverable**: Working prototype where user searches "transformers" → sees node → expands → sees related concepts

---

## Phase 2: Temporal

> Goal: User can see how concepts evolve over time

### 2.1 Backend
- [ ] Temporal stats aggregation (works by year)
- [ ] DuckDB integration for analytics queries
- [ ] API endpoints: `/timeline/concept/{id}`, `/timeline/evolution`

### 2.2 Frontend
- [ ] Timeline bar component (year range selector)
- [ ] `timelineStore` for temporal state
- [ ] Graph filtering by year range (fade out-of-range nodes)
- [ ] Play/animate through years

### 2.3 Data
- [ ] Compute and cache temporal stats per concept
- [ ] Background job for stats refresh

**Deliverable**: User can scrub timeline and watch concepts emerge/fade over time

---

## Phase 3: Intelligence

> Goal: Natural language queries and smart suggestions

### 3.1 Backend
- [ ] LLM provider abstraction (OpenAI, Anthropic, Ollama)
- [ ] NL query parsing service
- [ ] Discovery hints computation (emerging, bridging)
- [ ] API endpoints: `/search/nl`, `/discovery/suggestions`

### 3.2 Frontend
- [ ] NL mode in search bar (query interpretation UI)
- [ ] Discovery panel (suggestions bar)
- [ ] "Add to graph" action for suggestions

### 3.3 Data
- [ ] Co-occurrence relationship computation
- [ ] Bridging concept detection
- [ ] Background jobs for relationship scoring

**Deliverable**: User asks "How did attention mechanisms evolve?" → system interprets and visualizes

---

## Phase 4: Polish

> Goal: Production-ready with persistence and performance

### 4.1 Sessions & Persistence
- [ ] `sessionStore` with full state
- [ ] IndexedDB for browser persistence
- [ ] Backend session storage (PostgreSQL)
- [ ] Session list, save, load UI
- [ ] Export/import (.hecate files)

### 4.2 Works Integration
- [ ] Work nodes in graph (on-demand loading)
- [ ] Work detail panel
- [ ] Representative/seminal paper badges
- [ ] Bookmarks and notes

### 4.3 Performance & Polish
- [ ] Graph virtualization (large node counts)
- [ ] Optimized animations (reduce re-renders)
- [ ] Responsive layout (tablet, mobile)
- [ ] Keyboard shortcuts
- [ ] Accessibility audit

### 4.4 Deployment
- [ ] Docker compose for local dev
- [ ] Production deployment (cloud or VPS)
- [ ] CI/CD pipeline

**Deliverable**: Full product ready for users

---

## MVP Definition (Phase 1 Complete)

Users can:
- [x] Search for a concept by name
- [x] See the concept as a node in a graph
- [x] View concept details (name, field, works count)
- [x] Expand a concept to see related concepts
- [x] Navigate the graph (pan, zoom)
- [x] Click nodes to see details

Users cannot yet:
- [ ] See temporal evolution (Phase 2)
- [ ] Use natural language queries (Phase 3)
- [ ] Save sessions or export (Phase 4)

---

## Tech Stack Quick Reference

| Layer | Technology | Design Doc |
|-------|------------|------------|
| Frontend | React, Zustand, D3, Motion, Lucide | [Technical Architecture](./TECHNICAL_ARCHITECTURE.md#2-frontend-architecture) |
| Backend | FastAPI, PostgreSQL, DuckDB, Redis | [Technical Architecture](./TECHNICAL_ARCHITECTURE.md#3-backend-architecture) |
| Data Model | ConceptNode, WorkNode, relationships | [Data Model](./DATA_MODEL.md#2-hecate-data-model) |
| UI Components | Graph, Timeline, Search, Panels | [UX/UI Design](./UX_UI_DESIGN.md#4-component-specifications) |
| API | REST endpoints | [Technical Architecture](./TECHNICAL_ARCHITECTURE.md#4-api-design) |

---

## Estimated Scope

| Phase | Complexity | Dependencies |
|-------|------------|--------------|
| Phase 1 | Medium | OpenAlex API access |
| Phase 2 | Medium | Phase 1 complete |
| Phase 3 | High | LLM API access, Phase 2 complete |
| Phase 4 | Medium | Phase 1-3 complete |

---

*Last updated: 2026-01-31*
