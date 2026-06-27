# Setup

## Prerequisites

- Node.js 18+
- Yarn 4+
- Supabase project (for web/mobile features)
- .NET SDK (for C# bindings, optional)
- JDK + Android SDK (for Kotlin bindings, optional)

## Install

```bash
yarn install
```

## Environment

Copy the example env file and fill in your values:

```bash
cp .env.local.example .env.local
```

Required variables include `SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `NEXT_PUBLIC_API_URL`.

## Build

```bash
# Full monorepo build (excludes mobile)
yarn build

# Shared packages only (when types/schemas change)
yarn workspace @metalmaster/shared-types build
yarn workspace @metalmaster/shared-validation build
yarn workspace @metalmaster/shared-schemas build

# alphaTab engine
cd apps/alphatab && yarn build
```

## Run

```bash
# Web app (http://localhost:3000)
yarn workspace @metalmaster/web dev

# Mobile (optional)
yarn workspace @metalmaster/mobile start
```

## Verify

```bash
curl http://localhost:3000/api/health
yarn test
yarn lint
```

For legacy setup notes, see [setup-legacy.md](setup-legacy.md).
