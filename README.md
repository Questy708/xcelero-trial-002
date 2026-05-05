# xCelero Labs

The Circulatory System of the World.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4 + shadcn/ui
- **Animations**: Framer Motion
- **Database**: Prisma ORM (SQLite)
- **Runtime**: Bun

## Getting Started

```bash
# Install dependencies
bun install

# Start development server
bun run dev

# Push database schema
bun run db:push
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
src/
├── app/                    # Next.js App Router entry
│   └── page.tsx           # Main page with hash-based routing
├── artemis/
│   ├── components/        # Layout, SearchModal, ReviewSection
│   ├── data/              # ventures, routes, programs, insights, companies
│   ├── pages/             # All page components
│   │   ├── Home.tsx
│   │   ├── Manifesto.tsx
│   │   ├── Approach.tsx
│   │   ├── Platform.tsx
│   │   ├── RoutesPage.tsx  # Interactive SVG map of 6 route legs
│   │   ├── Programs.tsx
│   │   ├── ProgramDetail.tsx
│   │   ├── Ventures.tsx    # 200 ventures, 5-card grid
│   │   ├── VentureDetail.tsx
│   │   ├── Capital.tsx
│   │   ├── Insights.tsx
│   │   └── JoinPage.tsx
│   └── router.tsx         # Hash-based SPA router
├── components/ui/         # shadcn/ui components
└── lib/                   # Utilities
```

## Pages

| Route | Page |
|-------|------|
| `#/` | Home |
| `#/manifesto` | Manifesto |
| `#/approach` | Approach |
| `#/infrastructure` | Platform |
| `#/route` | The Routes — Interactive map |
| `#/programs` | Programs |
| `#/ventures` | 200 Ventures |
| `#/capital` | Capital |
| `#/join` | Join |
| `#/insights` | Insights |
