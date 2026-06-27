# MetalMaster

A multi-language framework for compiling, transforming, and executing modular tooling across TypeScript, C#, and Kotlin — plus a full-stack music learning platform for metal guitarists.

## Features

- Modular compiler architecture
- Multi-language runtime support (TypeScript, C#, Kotlin)
- Extensible plugin system (Vite, Webpack)
- CI-ready monorepo with Yarn workspaces
- AI-agent friendly tooling
- Web (Next.js) and Mobile (Expo) learning clients

## Architecture

```
metalmaster/
├── apps/
│   └── alphatab/          # alphaTab reference app & build tooling
├── packages/
│   ├── core/              # runtime engine (TypeScript)
│   ├── compiler/          # multi-language compilation pipeline
│   ├── csharp/            # .NET integration
│   ├── kotlin/            # JVM integration
│   ├── web/               # Next.js client
│   ├── mobile/            # Expo client
│   ├── api/               # Express / Python services
│   └── shared*/           # shared types & validation
└── docs/
```

| Package | Role |
|---------|------|
| `packages/core` | alphaTab runtime |
| `packages/compiler` | Code generation & transpilation |
| `packages/csharp` | .NET bindings |
| `packages/kotlin` | JVM/Android bindings |
| `apps/alphatab` | Build, test, and playground for the engine |

## Getting Started

```bash
git clone https://github.com/RBurbank85/metalmaster.git
cd metalmaster
yarn install
yarn build
```

## Development

```bash
yarn dev          # web + mobile dev servers
yarn test         # run Jest tests
yarn lint         # ESLint across the repo
```

### alphaTab app

```bash
cd apps/alphatab
yarn start        # playground
yarn build        # build dist bundles
```

## Documentation

- [Setup](docs/setup.md)
- [Monorepo Architecture](docs/monorepo-architecture.md)
- [Platform Architecture](docs/ARCHITECTURE.md)
- [Roadmap](docs/roadmap.md)
- [GitHub publish guide](docs/github-publish.md)

## License

See [LICENSE](apps/alphatab/LICENSE) for alphaTab (MPL-2.0).
