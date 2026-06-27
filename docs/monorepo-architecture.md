# Monorepo Architecture

## Layout

MetalMaster uses Yarn workspaces with a clear separation between **apps** (runnable projects) and **packages** (libraries).

### Engine packages

| Package | Path | Purpose |
|---------|------|---------|
| `@metalmaster/core` | `packages/core` | alphaTab TypeScript runtime — rendering, audio, importers |
| `@metalmaster/compiler` | `packages/compiler` | Generates serializers, cloners, and C#/Kotlin transpilation |
| `@metalmaster/csharp` | `packages/csharp` | .NET library and tests |
| `@metalmaster/kotlin` | `packages/kotlin` | JVM/Android library |

### Application packages

| Package | Purpose |
|---------|---------|
| `@metalmaster/web` | Next.js web client + API routes |
| `@metalmaster/mobile` | Expo React Native client |
| `@metalmaster/api` | Standalone Express / Python services |

### Shared packages

- `@metalmaster/shared-types` — TypeScript models
- `@metalmaster/shared-validation` — Zod schemas
- `@metalmaster/shared-schemas` — Buildable schema bundle

## Build pipeline

1. **TypeScript generation** — `packages/compiler` reads `packages/core` and emits generated code into `packages/core/generated/`
2. **Web bundles** — `apps/alphatab` uses Vite to produce `dist/alphaTab.{js,mjs,d.ts}`
3. **C# / Kotlin** — compiler transpiles core types into `packages/csharp` and `packages/kotlin`

## Path aliases

Root `tsconfig.base.json` defines workspace aliases:

- `@core/*` → `packages/core/*`
- `@compiler/*` → `packages/compiler/*`
- `@src/*` → `packages/core/*` (legacy alphaTab alias)

## Platform architecture

For the full-stack learning platform (API routes, Supabase, billing, tab player), see [ARCHITECTURE.md](ARCHITECTURE.md).
