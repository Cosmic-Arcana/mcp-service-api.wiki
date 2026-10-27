# mcp-service-api

Cosmic Arcana MCP service (NestJS): the AI agent's doorway. Exposes app capabilities as MCP tools, with agent auth, on-behalf-of tokens and user-scoped data access. Built with Claude Code Remote Control from my smartphone, wherever I am, whenever I have tokens left worth spending

## Where it sits

Read from the compose files that start the application for validation.

```mermaid
flowchart LR
  cosmic_arcana_storefront[cosmic-arcana-storefront]
  mcp_service_api[mcp-service-api]
  cosmic_arcana_storefront -->|HTTP| mcp_service_api
  classDef store fill:#eef2ff,stroke:#6366f1;
  classDef external stroke-dasharray: 4 3;
```

### Called by

- [cosmic-arcana-storefront](https://github.com/Cosmic-Arcana/cosmic-arcana-storefront/wiki) over HTTP

## Contracts

- Depends on [cosmic-arcana-sdk](https://github.com/Cosmic-Arcana/cosmic-arcana-sdk/wiki), asking for `^0.1.0` (runtime)

## Security and dependencies

Open Dependabot alerts: 3 critical, 9 high, 14 medium, 1 low.
Packages in GitHub's dependency graph: 674.

- [Security policy](https://github.com/Cosmic-Arcana/mcp-service-api/security/policy)
- [Dependabot alerts](https://github.com/Cosmic-Arcana/mcp-service-api/security/dependabot)
- [Dependency graph](https://github.com/Cosmic-Arcana/mcp-service-api/network/dependencies)

Generated from the repositories by `npm run wiki` in [cosmic-arcana-infrastructure](https://github.com/Cosmic-Arcana/cosmic-arcana-infrastructure/wiki); edits made here are overwritten.
