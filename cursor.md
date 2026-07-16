# aidev — Agent Instructions

## Project overview

- Node.js + TypeScript workspace for AI experiments, tooling, and prototypes.
- Primary audience: developers building and iterating on AI-assisted workflows.

## Tech stack

- **Runtime:** Node.js (ES modules)
- **Language:** TypeScript (strict mode)
- **Dev tooling:** `tsx` for watch mode, `tsc` for builds

## Repository layout

```
aidev/
├── src/           # TypeScript source
│   └── index.ts   # Application entry point
├── dist/          # Compiled output (generated)
├── cursor.md      # Agent instructions for Cursor
├── package.json
└── tsconfig.json
```

## Commands

- **Install:** `npm install`
- **Dev:** `npm run dev` — runs `src/index.ts` with hot reload
- **Build:** `npm run build` — compiles to `dist/`
- **Start:** `npm run start` — runs compiled output
- **Typecheck:** `npm run typecheck` — type-check without emitting files

## Coding conventions

- Use ES modules (`import` / `export`); `package.json` sets `"type": "module"`.
- Keep source in `src/`; never edit files in `dist/` directly.
- Prefer strict TypeScript; avoid `any` unless unavoidable.
- Use `NodeNext` module resolution for Node-compatible imports.

## Workflow notes

- Run `npm run typecheck` before finishing a task.
- Run `npm run build` to verify the project compiles.
- Add new modules under `src/` and export from the entry point or dedicated modules.

## Security

- Do not commit `.env` or credential files.
- Keep secrets in environment variables, not in source code.
