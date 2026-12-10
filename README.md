# Mama UI (Clean Reference Repo)

Clean frontend-only copy of the companion UI, with **no memories, no journals, no keys, no `.env`, and no backend server code**.

## What is included
- `src/` — React + TypeScript + Tailwind UI components, hooks, types, and frontend-only helpers
- `public/` — static icons/assets
- `index.html`, `vite.config.ts`, `tsconfig.json`, `postcss.config.mjs`, `eslint.config.js`, `package.json`
- `GOOGLE_AI_STUDIO_INSTRUCTIONS.md` — Standing Rules and build prompt for generating the native Kotlin/Compose Android APK in Google AI Studio

## What is excluded
- All `data/`, SQLite databases, memory stores, journals, inbox files, and backups
- All `.env` files, API keys, tokens, and identity/soul files
- All backend server files (`server.ts`, `src/server/`, MCP servers)

> **Note:** Because the backend is intentionally excluded, the React web app's `/api/...` routes will not serve live chat on their own — this repo is a clean frontend visual/UX reference. The native Kotlin/Compose Android APK project lives in the separate `Mamma-ui` repository.

## Next step
Use `GOOGLE_AI_STUDIO_INSTRUCTIONS.md` with Google AI Studio to build the native Android APK, then verify the generated source zip before installing or importing any local memories.
