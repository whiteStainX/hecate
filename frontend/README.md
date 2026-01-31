# Hecate Frontend

> React-based interface for concept exploration

## Stack

| Technology | Purpose |
|------------|---------|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite | Build tool |
| Zustand | State management |
| D3.js | Graph visualization |
| Motion | Animations |
| Lucide React | Icons |
| Tailwind CSS | Styling |
| TanStack Query | API data fetching |
| Dexie.js | IndexedDB for session persistence |

## Project Structure

```
src/
├── components/
│   ├── graph/           # Graph canvas, nodes, edges
│   ├── timeline/        # Timeline bar, year selector
│   ├── search/          # Search bar, NL query
│   ├── panels/          # Detail panel, discovery panel
│   └── session/         # Session management
├── stores/              # Zustand stores
├── services/            # API client, storage
├── hooks/               # Custom hooks
├── types/               # TypeScript types
└── utils/               # Helpers
```

## Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Lint
npm run lint
```

## Environment Variables

Create `.env.local`:

```env
VITE_API_URL=http://localhost:8000
```

## Design Reference

See [UX/UI Design](../docs/design/UX_UI_DESIGN.md) for:
- Component specifications
- Interaction patterns
- Color system
- Icon usage
