# aidev

AI development workspace for experiments, tooling, and prototypes.

## Tech stack

- **Runtime:** Node.js (ES modules)
- **Language:** TypeScript (strict mode)
- **Dev tooling:** [tsx](https://github.com/privatenumber/tsx) for watch mode, `tsc` for builds

## Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- npm

## Getting started

```bash
npm install
npm run dev
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Run `src/index.ts` with hot reload |
| `npm run build` | Compile TypeScript to `dist/` |
| `npm run start` | Run the compiled output |
| `npm run typecheck` | Type-check without emitting files |

## Project structure

```
aidev/
├── src/           # TypeScript source
│   └── index.ts   # Application entry point
├── dist/          # Compiled output (generated)
├── cursor.md      # Agent instructions for Cursor
├── package.json
└── tsconfig.json
```

## License

ISC
