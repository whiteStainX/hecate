# Hecate: UX/UI Design

> Interface design for concept-first, temporal, graph-based research exploration

---

## 1. Design Philosophy

### 1.1 Core Principles

| Principle | Description |
|-----------|-------------|
| **Concept-centric** | Concepts are the primary objects; papers appear as supporting evidence |
| **Time as dimension** | Time is not a filter—it's a structural axis for understanding evolution |
| **Progressive disclosure** | Start simple, reveal complexity on demand |
| **Flow state** | Support continuous exploration without interruption |
| **Minimal chrome** | UI should fade into background; content is the star |

### 1.2 Interaction Mental Model

```
                    "What is this about?"
                           │
                           ▼
    ┌─────────────────────────────────────────────────────┐
    │                    SEED                              │
    │              Enter a concept                         │
    └─────────────────────────────────────────────────────┘
                           │
                           ▼
    ┌─────────────────────────────────────────────────────┐
    │                   EXPLORE                            │
    │         Click nodes to expand and discover           │
    └─────────────────────────────────────────────────────┘
                           │
                           ▼
    ┌─────────────────────────────────────────────────────┐
    │                   UNDERSTAND                         │
    │      See relationships, evolution, key papers        │
    └─────────────────────────────────────────────────────┘
                           │
                           ▼
    ┌─────────────────────────────────────────────────────┐
    │                    DISCOVER                          │
    │       System suggests: "What to explore next?"       │
    └─────────────────────────────────────────────────────┘
```

### 1.3 Design Tenets

1. **One primary action per view** — User always knows what to do next
2. **Context preservation** — Never lose where you came from
3. **Graceful density** — Show more when user wants more, not by default
4. **Animate with purpose** — Motion clarifies relationships, not decorates

---

## 2. Information Architecture

### 2.1 View Hierarchy

```
Hecate
├── Home / Session List
│   ├── Recent Sessions
│   ├── Create New Session
│   └── Import Session
│
├── Exploration Canvas (Main View)
│   ├── Graph View
│   │   ├── Concept Nodes
│   │   ├── Work Nodes (on demand)
│   │   └── Relationship Edges
│   │
│   ├── Timeline Bar
│   │   ├── Year Range Selector
│   │   ├── Play/Animate Control
│   │   └── Current Year Indicator
│   │
│   ├── Search / Query Bar
│   │   ├── Text Search
│   │   └── Natural Language Mode
│   │
│   ├── Detail Panel (Right)
│   │   ├── Concept Details
│   │   ├── Work Details
│   │   └── Relationship Details
│   │
│   └── Discovery Panel (Bottom/Floating)
│       ├── Suggested Concepts
│       ├── Emerging Topics
│       └── Bridging Concepts
│
└── Session Management
    ├── Bookmarks
    ├── Notes
    └── Export Options
```

### 2.2 Primary User Flows

**Flow 1: Start New Exploration**
```
Home → "New Session" → Enter seed concept → Graph appears → Explore
```

**Flow 2: Expand Understanding**
```
Click concept node → Node expands → Related concepts appear →
Click another → Repeat
```

**Flow 3: Temporal Analysis**
```
Select concept → Drag timeline → Watch graph evolve →
Identify emergence/decline patterns
```

**Flow 4: Guided Discovery**
```
Exploring a concept → Discovery panel shows suggestions →
"Emerging: Quantum ML" → Click to add to graph
```

---

## 3. Layout Design

### 3.1 Main Layout Structure

```
┌─────────────────────────────────────────────────────────────────────────┐
│  ┌─────┐  Search / Natural Language Query                    [?] [⚙]  │
│  │ ≡   │  ┌─────────────────────────────────────────────────────────┐  │
│  └─────┘  │ "How did attention mechanisms evolve?"           🔍 ⌘K │  │
│           └─────────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│                                                                         │
│                                                     ┌─────────────────┐ │
│                                                     │  DETAIL PANEL   │ │
│                     ┌───────┐                       │                 │ │
│                     │       │                       │  Transformers   │ │
│              ┌──────┤  NLP  ├──────┐               │  ─────────────  │ │
│              │      │       │      │               │                 │ │
│              ▼      └───────┘      ▼               │  Field: CS      │ │
│         ┌───────┐            ┌───────┐             │  Works: 45,231  │ │
│         │Transf-│◄──────────►│ Bert  │             │  Citations: 2M  │ │
│         │ormers │            │       │             │                 │ │
│         └───┬───┘            └───────┘             │  ─────────────  │ │
│             │                                       │  Key Papers     │ │
│             ▼         GRAPH CANVAS                  │  • Attention... │ │
│         ┌───────┐                                   │  • BERT: Pre... │ │
│         │  GPT  │                                   │                 │ │
│         │       │                                   │  ─────────────  │ │
│         └───────┘                                   │  [Expand] [📑]  │ │
│                                                     └─────────────────┘ │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ ◄ 1990 ════════════●═══════════════════════════════════ 2025 ►  │  │
│  │                   2017                              [▶ Play]     │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                          TIMELINE BAR                                   │
├─────────────────────────────────────────────────────────────────────────┤
│  💡 Suggested: Quantum ML (emerging) │ Multimodal (bridging) │ See all │
└─────────────────────────────────────────────────────────────────────────┘
                              DISCOVERY BAR
```

### 3.2 Responsive Breakpoints

| Breakpoint | Layout Adaptation |
|------------|-------------------|
| Desktop (≥1280px) | Full layout with side panel |
| Tablet (768-1279px) | Panel becomes overlay/drawer |
| Mobile (≤767px) | Stacked views, simplified graph |

### 3.3 Panel States

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         PANEL BEHAVIOR                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  State 1: Nothing Selected              State 2: Concept Selected       │
│  ┌─────────────────────────────┐        ┌─────────────────────────────┐ │
│  │                             │        │                        [×]  │ │
│  │     Click a concept         │        │  ┌─────────────────────┐   │ │
│  │     to see details          │        │  │   Transformers      │   │ │
│  │                             │        │  │   ════════════════  │   │ │
│  │         ◉                   │        │  │                     │   │ │
│  │                             │        │  │   Field: Comp Sci   │   │ │
│  └─────────────────────────────┘        │  │   Works: 45,231     │   │ │
│                                         │  │   ...               │   │ │
│  State 3: Work Selected                 │  └─────────────────────┘   │ │
│  ┌─────────────────────────────┐        │                             │ │
│  │                        [×]  │        │  [Show Papers] [Timeline]   │ │
│  │  📄 Attention Is All...     │        └─────────────────────────────┘ │
│  │  ════════════════════════   │                                        │
│  │                             │                                        │
│  │  Authors: Vaswani et al.    │                                        │
│  │  Year: 2017                 │                                        │
│  │  Citations: 98,432          │                                        │
│  │                             │                                        │
│  │  Abstract:                  │                                        │
│  │  We propose a new...        │                                        │
│  │                             │                                        │
│  │  [Open DOI] [Bookmark]      │                                        │
│  └─────────────────────────────┘                                        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Component Specifications

### 4.1 Concept Node

```
┌──────────────────────────────────────────────────────────────────────┐
│                        CONCEPT NODE                                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Default State          Hover State           Selected State        │
│   ┌───────────┐          ┌───────────┐         ┌───────────┐        │
│   │           │          │           │         │░░░░░░░░░░░│        │
│   │  Transf-  │          │  Transf-  │         │░ Transf- ░│        │
│   │  ormers   │  ──►     │  ormers   │  ──►    │░ ormers  ░│        │
│   │           │          │   45,231  │         │░  45,231 ░│        │
│   │           │          │           │         │░░░░░░░░░░░│        │
│   └───────────┘          └───────────┘         └───────────┘        │
│                           ↑ shows count         ↑ highlighted        │
│                                                                       │
│   Expanded State (children visible)                                  │
│   ┌───────────┐                                                      │
│   │  Transf-  │                                                      │
│   │  ormers   ├──────┬──────┬──────┐                                │
│   │   ▼       │      │      │      │                                │
│   └───────────┘    ┌───┐  ┌───┐  ┌───┐                              │
│                    │GPT│  │BERT│ │ViT│                              │
│                    └───┘  └───┘  └───┘                              │
│                                                                       │
├──────────────────────────────────────────────────────────────────────┤
│  Visual Encoding:                                                     │
│  • Size: Proportional to works_count (log scale)                     │
│  • Color: By domain (Physical=blue, Life=green, Social=orange, etc.) │
│  • Border: Thicker = higher citation count                           │
│  • Opacity: Faded if outside current time filter                     │
│  • Glow: Pulsing glow for "emerging" or suggested concepts           │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.2 Work Node (Paper)

```
┌──────────────────────────────────────────────────────────────────────┐
│                          WORK NODE                                    │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Compact (in graph)         Hover (preview)                         │
│   ┌─────┐                    ┌─────────────────────────────┐        │
│   │  📄 │                    │ 📄 Attention Is All You Need │        │
│   └─────┘                    │    Vaswani et al., 2017      │        │
│   (small doc icon)           │    ⭐ 98,432 citations        │        │
│                              └─────────────────────────────┘        │
│                                                                       │
│   Badge indicators:                                                  │
│   ⭐ = Seminal (top 1% citations in concept)                         │
│   🔑 = Representative (good example of concept)                      │
│   📈 = Trending (recent high citation velocity)                      │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.3 Relationship Edge

```
┌──────────────────────────────────────────────────────────────────────┐
│                       RELATIONSHIP EDGES                              │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Hierarchical (parent-child)      Related (co-occurrence)          │
│                                                                       │
│   ┌───────┐                        ┌───────┐                         │
│   │Parent │                        │   A   │                         │
│   └───┬───┘                        └───┬───┘                         │
│       │  solid, thick                  ╎   dashed, varies by score   │
│       │                                ╎                              │
│   ┌───┴───┐                        ┌───┴───┐                         │
│   │ Child │                        │   B   │                         │
│   └───────┘                        └───────┘                         │
│                                                                       │
│   Bridging (cross-domain)          Hover: shows relationship label   │
│                                                                       │
│   ┌───────┐         ┌───────┐      ┌───────┐  co-occurs: 234 papers │
│   │Physics│ ═══════ │  CS   │      │   A   ├─────────────────────── │
│   └───────┘ gradient└───────┘      └───────┘                         │
│             color blend                                               │
│                                                                       │
│   Edge thickness = relationship strength (co-occurrence score)       │
│   Edge opacity = confidence or recency                               │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.4 Timeline Bar

```
┌──────────────────────────────────────────────────────────────────────┐
│                         TIMELINE BAR                                  │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Full Range View:                                                    │
│   ┌────────────────────────────────────────────────────────────────┐ │
│   │ 1990    1995    2000    2005    2010    2015    2020    2025  │ │
│   │   ├──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤   │ │
│   │         ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓                  │ │
│   │         │                               │                      │ │
│   │         └───────── selected range ──────┘                      │ │
│   │                                                                 │ │
│   │   [◄]  ════════════════●═══════════════════  [►]   [▶ Play]   │ │
│   │                       2017                                      │ │
│   │                    current focus                                │ │
│   └────────────────────────────────────────────────────────────────┘ │
│                                                                       │
│   Mini histogram shows publication volume over time                  │
│   Drag handles to select range                                       │
│   Play button animates through years                                 │
│   Current year marker is draggable                                   │
│                                                                       │
│   Animation Mode:                                                    │
│   ┌────────────────────────────────────────────────────────────────┐ │
│   │   [⏸]  ═══════════●════════════════════════   Speed: [1x ▼]   │ │
│   │              ▲                                                  │ │
│   │              │ animating through 2015                          │ │
│   │              │ Nodes fade in/out based on year                 │ │
│   └────────────────────────────────────────────────────────────────┘ │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.5 Search Bar

```
┌──────────────────────────────────────────────────────────────────────┐
│                          SEARCH BAR                                   │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Default State:                                                      │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │ 🔍  Search concepts, papers, or ask a question...      ⌘K  │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│   Typing (autocomplete):                                             │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │ 🔍  transform                                               │   │
│   ├─────────────────────────────────────────────────────────────┤   │
│   │   Concepts                                                   │   │
│   │   ├── Transformers (Neural Networks)        45,231 works    │   │
│   │   ├── Transformer (Electrical)               8,432 works    │   │
│   │   └── Transform Coding                       2,145 works    │   │
│   │                                                              │   │
│   │   Papers                                                     │   │
│   │   ├── 📄 Attention Is All You Need (2017)                   │   │
│   │   └── 📄 BERT: Pre-training of Deep... (2018)               │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│   Natural Language Mode (detected or toggled):                       │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │ 💬  How did attention mechanisms evolve after 2015?         │   │
│   ├─────────────────────────────────────────────────────────────┤   │
│   │   Understanding your question...                             │   │
│   │                                                              │   │
│   │   Interpreted as:                                            │   │
│   │   • Concepts: Attention Mechanisms, Self-Attention           │   │
│   │   • Time range: 2015-2025                                    │   │
│   │   • Action: Show temporal evolution                          │   │
│   │                                                              │   │
│   │   [Show Results]  [Refine]                                   │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.6 Discovery Panel

```
┌──────────────────────────────────────────────────────────────────────┐
│                       DISCOVERY PANEL                                 │
├──────────────────────────────────────────────────────────────────────┤
│                                                                       │
│   Collapsed (bottom bar):                                            │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │ 💡 Suggested: Quantum ML │ Multimodal Learning │ See all ▲  │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
│   Expanded:                                                          │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │ 💡 What to explore next?                               [▼]  │   │
│   ├─────────────────────────────────────────────────────────────┤   │
│   │                                                              │   │
│   │   🌱 Emerging                                                │   │
│   │   ┌─────────────────────────────────────────────────────┐   │   │
│   │   │  Quantum Machine Learning                           │   │   │
│   │   │  Growing 340% since 2022 • Related to: Transformers │   │   │
│   │   │                                         [+ Add]     │   │   │
│   │   └─────────────────────────────────────────────────────┘   │   │
│   │                                                              │   │
│   │   🌉 Bridging                                                │   │
│   │   ┌─────────────────────────────────────────────────────┐   │   │
│   │   │  Multimodal Learning                                │   │   │
│   │   │  Connects: NLP ↔ Computer Vision                    │   │   │
│   │   │                                         [+ Add]     │   │   │
│   │   └─────────────────────────────────────────────────────┘   │   │
│   │                                                              │   │
│   │   📚 Foundational                                            │   │
│   │   ┌─────────────────────────────────────────────────────┐   │   │
│   │   │  Statistical Learning Theory                        │   │   │
│   │   │  Ancestor of 3 concepts you're exploring            │   │   │
│   │   │                                         [+ Add]     │   │   │
│   │   └─────────────────────────────────────────────────────┘   │   │
│   │                                                              │   │
│   └─────────────────────────────────────────────────────────────┘   │
│                                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 5. Interaction Patterns

### 5.1 Node Interactions

| Action | Result |
|--------|--------|
| **Click** node | Select node, show details in panel |
| **Double-click** node | Expand node (show children/related) |
| **Right-click** node | Context menu: Bookmark, Add note, Hide, Set as center |
| **Drag** node | Reposition node (temporary, or pin if shift+drag) |
| **Hover** node | Show tooltip with quick stats |

### 5.2 Canvas Interactions

| Action | Result |
|--------|--------|
| **Scroll** | Zoom in/out |
| **Drag** (on canvas) | Pan view |
| **Double-click** (on canvas) | Reset view to fit all nodes |
| **⌘ + Click** | Multi-select nodes |
| **Escape** | Deselect all, close panels |

### 5.3 Timeline Interactions

| Action | Result |
|--------|--------|
| **Drag** range handles | Filter to year range |
| **Drag** current marker | Move to specific year |
| **Click** Play button | Animate through years |
| **Scroll** on timeline | Zoom time range |

### 5.4 Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘ + K` | Focus search bar |
| `⌘ + E` | Expand selected node |
| `⌘ + B` | Bookmark selected |
| `⌘ + N` | Add note to selected |
| `Space` | Play/pause timeline |
| `←` / `→` | Step timeline by year |
| `⌘ + S` | Save session |
| `⌘ + O` | Open session |
| `/` | Focus search (vim-style) |
| `?` | Show keyboard shortcuts |

---

## 6. Animation Guidelines

### 6.1 Transition Types

| Element | Animation | Duration | Easing |
|---------|-----------|----------|--------|
| Node appear | Fade in + scale up | 300ms | ease-out |
| Node disappear | Fade out + scale down | 200ms | ease-in |
| Node expand | Children fly out from parent | 400ms | spring |
| Node collapse | Children fly back to parent | 300ms | ease-in-out |
| Edge appear | Draw line + fade in | 300ms | ease-out |
| Panel slide | Slide from right | 250ms | ease-out |
| Timeline scrub | Nodes cross-fade | 150ms | linear |

### 6.2 Motion Principles

1. **Follow attention** — Animation should guide the eye to what changed
2. **Spatial continuity** — Expanded nodes come from parent, collapsed return
3. **Temporal fade** — Nodes outside time range fade smoothly, not disappear
4. **Stagger for clarity** — Multiple nodes animate with slight stagger (50ms each)

### 6.3 Timeline Animation (Concept Evolution)

```
Year 2015:                    Year 2017:                    Year 2020:
┌───────┐                     ┌───────┐                     ┌───────┐
│ RNNs  │ ●───────────        │ RNNs  │ ○──────┐           │ RNNs  │ ○ (faded)
└───────┘                     └───────┘        │           └───────┘
                                         ┌─────┴─────┐           │
         (Transformers                   │Transformers│     ┌────┴────┐
          not yet visible)               │   ●       │     │Transformers│
                                         └───────────┘     │     ●     │
                                                           └─────┬─────┘
                                                                 │
                                                           ┌─────┴─────┐
                                                           │   GPT-3   │
                                                           │     ●     │
                                                           └───────────┘

● = Active/prominent
○ = Fading/declining
```

---

## 7. Icon System

### 7.1 Icon Library: Lucide React

We use [Lucide React](https://lucide.dev/) for all icons:
- **Style**: Clean, flat, consistent 24x24 grid
- **Format**: SVG-based (perfect for Motion animations)
- **Size**: Tree-shakeable (only imports what you use)
- **Icons**: 1,400+ icons available

### 7.2 Icon Mapping

| Function | Icon | Lucide Name |
|----------|------|-------------|
| Search | 🔍 | `Search` |
| Expand node | ➕ | `Plus` or `ChevronDown` |
| Collapse node | ➖ | `Minus` or `ChevronUp` |
| Bookmark | 🔖 | `Bookmark` |
| Bookmark (filled) | 🔖 | `BookmarkCheck` |
| Note / Annotation | 📝 | `StickyNote` |
| Paper / Work | 📄 | `FileText` |
| External link | ↗ | `ExternalLink` |
| Settings | ⚙ | `Settings` |
| Help | ❓ | `HelpCircle` |
| Close | ✕ | `X` |
| Menu | ☰ | `Menu` |
| Play | ▶ | `Play` |
| Pause | ⏸ | `Pause` |
| Timeline | ⏱ | `Clock` or `CalendarRange` |
| Emerging | 🌱 | `TrendingUp` or `Sparkles` |
| Bridging | 🌉 | `GitBranch` or `Share2` |
| Foundational | 📚 | `Library` or `Layers` |
| Concept node | ○ | `Circle` |
| Session | 📁 | `FolderOpen` |
| Export | ⬇ | `Download` |
| Import | ⬆ | `Upload` |
| Zoom in | + | `ZoomIn` |
| Zoom out | - | `ZoomOut` |
| Fit view | ⛶ | `Maximize2` |
| Natural language | 💬 | `MessageSquare` |

### 7.3 Icon Sizing

| Context | Size | Usage |
|---------|------|-------|
| Inline with text | 16px | Buttons, labels |
| Toolbar / Actions | 20px | Action buttons, panel headers |
| Empty states | 48px | Illustrations |
| Graph nodes | 14-18px | Inside node circles |

### 7.4 Animated Icons with Motion

Icons can be subtly animated using Motion for micro-interactions:

```tsx
import { motion } from 'motion/react';
import { Bookmark, ChevronDown, Sparkles } from 'lucide-react';

// Bookmark animation: scale + color on click
const AnimatedBookmark = ({ isActive }: { isActive: boolean }) => (
  <motion.div
    whileTap={{ scale: 0.9 }}
    animate={{
      scale: isActive ? [1, 1.2, 1] : 1,
    }}
    transition={{ duration: 0.3 }}
  >
    <Bookmark
      className={isActive ? 'fill-current text-yellow-500' : 'text-gray-400'}
    />
  </motion.div>
);

// Expand chevron: rotate on expand
const ExpandIcon = ({ isExpanded }: { isExpanded: boolean }) => (
  <motion.div
    animate={{ rotate: isExpanded ? 180 : 0 }}
    transition={{ duration: 0.2 }}
  >
    <ChevronDown />
  </motion.div>
);

// Emerging indicator: subtle pulse
const EmergingIndicator = () => (
  <motion.div
    animate={{
      scale: [1, 1.1, 1],
      opacity: [0.7, 1, 0.7],
    }}
    transition={{
      duration: 2,
      repeat: Infinity,
      ease: 'easeInOut',
    }}
  >
    <Sparkles className="text-green-500" />
  </motion.div>
);

// Loading spinner: continuous rotation
const LoadingIcon = () => (
  <motion.div
    animate={{ rotate: 360 }}
    transition={{
      duration: 1,
      repeat: Infinity,
      ease: 'linear',
    }}
  >
    <Loader2 />
  </motion.div>
);
```

### 7.5 Icon Animation Guidelines

| Interaction | Animation | Duration |
|-------------|-----------|----------|
| Button hover | Slight scale up (1.05) | 150ms |
| Button press | Scale down (0.95) | 100ms |
| Toggle active | Scale pop (1 → 1.2 → 1) | 300ms |
| Expand/collapse | Rotate 180° | 200ms |
| Loading | Continuous rotate | 1s loop |
| Attention/pulse | Scale + opacity pulse | 2s loop |
| Success | Checkmark draw-in | 400ms |

### 7.6 Icon Component Wrapper

Create a reusable animated icon component:

```tsx
// components/ui/AnimatedIcon.tsx
import { motion, HTMLMotionProps } from 'motion/react';
import { LucideIcon } from 'lucide-react';

interface AnimatedIconProps extends HTMLMotionProps<'div'> {
  icon: LucideIcon;
  size?: number;
  className?: string;
}

export const AnimatedIcon = ({
  icon: Icon,
  size = 20,
  className,
  ...motionProps
}: AnimatedIconProps) => (
  <motion.div
    whileHover={{ scale: 1.05 }}
    whileTap={{ scale: 0.95 }}
    transition={{ duration: 0.15 }}
    {...motionProps}
  >
    <Icon size={size} className={className} />
  </motion.div>
);

// Usage
<AnimatedIcon icon={Bookmark} className="text-gray-500" />
<AnimatedIcon
  icon={Play}
  animate={{ scale: isPlaying ? [1, 1.1, 1] : 1 }}
/>
```

---

## 8. Color System

### 7.1 Domain Colors

| Domain | Color | Hex |
|--------|-------|-----|
| Physical Sciences | Blue | `#3B82F6` |
| Life Sciences | Green | `#22C55E` |
| Social Sciences | Orange | `#F97316` |
| Health Sciences | Red | `#EF4444` |
| Interdisciplinary | Purple | `#8B5CF6` |

### 7.2 Semantic Colors

| Purpose | Color | Usage |
|---------|-------|-------|
| Primary action | Blue | `#2563EB` |
| Success/Emerging | Green | `#16A34A` |
| Warning/Declining | Amber | `#D97706` |
| Error | Red | `#DC2626` |
| Neutral | Gray | `#6B7280` |
| Background | Off-white | `#F9FAFB` |
| Surface | White | `#FFFFFF` |
| Text primary | Near-black | `#111827` |
| Text secondary | Gray | `#6B7280` |

### 7.3 Dark Mode

| Element | Light | Dark |
|---------|-------|------|
| Background | `#F9FAFB` | `#111827` |
| Surface | `#FFFFFF` | `#1F2937` |
| Text primary | `#111827` | `#F9FAFB` |
| Node fill | White | `#374151` |
| Edge | `#D1D5DB` | `#4B5563` |

---

## 9. Empty & Loading States

### 8.1 Empty Session

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                      │
│                                                                      │
│                          ┌─────────────┐                            │
│                          │     🔮      │                            │
│                          └─────────────┘                            │
│                                                                      │
│                    Start your exploration                           │
│                                                                      │
│            Enter a concept to begin mapping the research            │
│                        landscape around it                          │
│                                                                      │
│         ┌───────────────────────────────────────────────┐          │
│         │ 🔍  e.g., "machine learning" or "CRISPR"      │          │
│         └───────────────────────────────────────────────┘          │
│                                                                      │
│                   Or try one of these:                              │
│                                                                      │
│            [Transformers]  [Climate Change]  [mRNA]                 │
│                                                                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 8.2 Loading States

```
Loading concept:              Loading expansion:
┌───────────────────┐         ┌───────────────────┐
│                   │         │                   │
│    ◌ ◌ ◌ ◌       │         │   ┌───────┐       │
│    Loading...     │         │   │Concept│       │
│                   │         │   └───┬───┘       │
└───────────────────┘         │       │ · · ·     │
                              │    loading...     │
                              │                   │
                              └───────────────────┘

Skeleton states for panels:
┌─────────────────────┐
│  ████████████       │
│  ─────────────────  │
│  ██████████████████ │
│  ██████████         │
│  ──────────         │
│  ████████████████   │
└─────────────────────┘
```

---

## 10. Responsive Behavior

### 9.1 Tablet (768-1279px)

- Detail panel becomes slide-over drawer (from right)
- Discovery panel becomes bottom sheet
- Timeline bar moves below graph
- Touch-friendly hit targets (min 44px)

### 9.2 Mobile (≤767px)

- Simplified graph view (fewer nodes visible)
- Full-screen detail views
- Bottom navigation for main actions
- Swipe gestures for panel navigation
- Timeline becomes horizontal scroll

---

## 11. Accessibility

### 10.1 Requirements

| Requirement | Implementation |
|-------------|----------------|
| Keyboard navigation | All interactive elements focusable |
| Screen readers | ARIA labels for nodes and actions |
| Color contrast | WCAG AA minimum (4.5:1 for text) |
| Reduced motion | Respect `prefers-reduced-motion` |
| Focus indicators | Visible focus rings on all elements |

### 10.2 Graph Accessibility

- Nodes are focusable with Tab key
- Arrow keys navigate between connected nodes
- Screen reader announces: "Concept: Transformers, 45,231 works, 3 connections"
- Alternative table view available for non-visual access

---

## 12. Wireframe Flows

### 11.1 New User First Exploration

```
┌─────────────────────────────────────────────────────────────────────┐
│ Step 1: Land on empty canvas                                        │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │                                                                  │ │
│ │              "Enter a concept to start exploring"               │ │
│ │                                                                  │ │
│ │              [________________________________]                  │ │
│ │                                                                  │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                 │                                    │
│                                 ▼                                    │
│ Step 2: User types "transformers", autocomplete appears             │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │  [transformers________________]                                  │ │
│ │  ├── Transformers (Neural Networks) ◄── selects this           │ │
│ │  └── Transformer (Electrical)                                   │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                 │                                    │
│                                 ▼                                    │
│ Step 3: Seed node appears with immediate context                    │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │                                              Detail Panel        │ │
│ │                    ┌───────────────┐       ┌──────────────────┐ │ │
│ │    ┌──────────┐   │  Transformers │       │ Transformers     │ │ │
│ │    │  Comp    │───│    (seed)     │       │ ──────────────   │ │ │
│ │    │  Science │   │               │       │ Field: CS > AI   │ │ │
│ │    └──────────┘   └───────────────┘       │ Works: 45,231    │ │ │
│ │         │                                  │                  │ │ │
│ │    (parent auto-shown for context)        │ [Expand] [📑]    │ │ │
│ │                                            └──────────────────┘ │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                 │                                    │
│                                 ▼                                    │
│ Step 4: User clicks "Expand" or double-clicks node                  │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │                                                                  │ │
│ │    ┌──────────┐        ┌───────────────┐                        │ │
│ │    │  Comp    │────────│  Transformers │                        │ │
│ │    │  Science │        └───────┬───────┘                        │ │
│ │    └──────────┘                │                                │ │
│ │                    ┌───────────┼───────────┐                    │ │
│ │                    ▼           ▼           ▼                    │ │
│ │              ┌─────────┐ ┌─────────┐ ┌─────────┐               │ │
│ │              │  BERT   │ │  GPT    │ │  ViT    │               │ │
│ │              └─────────┘ └─────────┘ └─────────┘               │ │
│ │                                                                  │ │
│ │    💡 Suggested: Vision Transformers (emerging)                  │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 11.2 Temporal Exploration Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│ Step 1: User has a graph, clicks "Timeline" or drags year marker    │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │                                                                  │ │
│ │      ┌─────────┐       ┌───────────┐                            │ │
│ │      │  RNNs   │───────│Transformers│                           │ │
│ │      └─────────┘       └─────┬─────┘                            │ │
│ │                              │                                   │ │
│ │                        ┌─────┴─────┐                            │ │
│ │                        │   GPT-3   │                            │ │
│ │                        └───────────┘                            │ │
│ │                                                                  │ │
│ │  ◄ 2010 ═══════════════════●═══════════════════════ 2025 ►     │ │
│ │                          2020   [▶ Play]                        │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                 │                                    │
│                                 ▼ User drags to 2015                │
│ Step 2: Graph updates to show 2015 state                            │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │                                                                  │ │
│ │      ┌─────────┐       ┌───────────┐                            │ │
│ │      │  RNNs   │───────│Transformers│  ← appears faded          │ │
│ │      │   ●     │       │     ○     │    (just emerging)         │ │
│ │      └─────────┘       └───────────┘                            │ │
│ │                                                                  │ │
│ │         (GPT-3 not visible - doesn't exist yet)                 │ │
│ │                                                                  │ │
│ │  ◄ 2010 ═══════●═══════════════════════════════════ 2025 ►     │ │
│ │              2015   [▶ Play]                                    │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                 │                                    │
│                                 ▼ User clicks Play                  │
│ Step 3: Animation plays, nodes fade in/out by year                  │
│ ┌─────────────────────────────────────────────────────────────────┐ │
│ │                                                                  │ │
│ │    Nodes animate: emerge, grow, potentially fade                │ │
│ │    Timeline marker moves automatically                          │ │
│ │    User can pause at any point                                  │ │
│ │                                                                  │ │
│ │  ◄ 2010 ═══════════════●───────────────────────────► 2025      │ │
│ │                      2018   [⏸ Pause]                          │ │
│ └─────────────────────────────────────────────────────────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

*Last updated: 2026-01-31*
