# AI Agents

Guidance for AI coding agents working in this repository.

## Repository map

- **Engine**: `packages/core`, `packages/compiler`, `apps/alphatab`
- **Platform**: `packages/web`, `packages/mobile`, `packages/api`
- **Shared**: `packages/shared-types`, `packages/shared-validation`, `packages/shared-schemas`

## Conventions

- Use Yarn 4 workspaces — run commands from repo root with `yarn workspace <name> <script>`
- TypeScript strict mode is enabled; avoid adding `any` or `@ts-ignore`
- Client-side env vars must use the `NEXT_PUBLIC_` prefix
- Prefer workspace imports (`@metalmaster/*`, `@core/*`) over deep relative paths

## Common tasks

```bash
yarn install
yarn workspace @metalmaster/web dev
yarn lint
yarn test
cd apps/alphatab && yarn build
```

## Legacy agent docs

- [ai-agents-legacy.md](ai-agents-legacy.md) — original AGENTS.md
- [claude.md](claude.md) — Claude-specific notes
- [gemini.md](gemini.md) — Gemini-specific notes

## Tools

PowerShell helper: `tools/ai/mm.ps1`
