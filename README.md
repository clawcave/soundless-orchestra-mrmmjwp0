# Soundless Orchestra

A playful “silent music” composer where users build looping songs by arranging animated instrument cards on a grid—each card represents a rhythm pattern and plays a synthesized tone using the Web Audio API. The app includes a step sequencer view, a live visualizer (waves/bars/particles) that reacts to the mix, and preset “styles” (lo-fi, chiptune, ambient) that swap instruments and scales. Users can save multiple compositions to localStorage, export/import as JSON, and share a compact link-friendly code that recreates the arrangement.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
