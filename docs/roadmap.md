# Roadmap

## Completed

- [x] Monorepo restructure: `apps/alphatab`, `packages/core`, `packages/compiler`, `packages/csharp`, `packages/kotlin`
- [x] Workspace path aliases (`@core`, `@compiler`)
- [x] Documentation consolidation under `docs/`

## In progress

- [ ] Wire `@metalmaster/core` as a workspace dependency in `packages/web` (replace npm `@coderline/alphatab`)
- [ ] CI workflow updates for new package layout
- [ ] Standardize linting across all workspaces

## Planned

- [ ] Publish `@metalmaster/core` as an internal package
- [ ] Incremental `any` / `@ts-ignore` cleanup (see [plan.md](plan.md))
- [ ] Bundle size analysis for web and mobile
- [ ] Comprehensive test coverage per package
