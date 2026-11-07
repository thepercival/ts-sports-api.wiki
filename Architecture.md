# Architecture

## Layers

```
┌──────────────────────────────────────────────┐
│ Azure API Management (APIM)                  │  gateway, auth (subscription keys /
│                                              │  client credentials), rate limiting
├──────────────────────────────────────────────┤
│ REST API (Node.js / TypeScript)              │  OpenAPI 3.x described endpoints,
│                                              │  system-to-system only
├──────────────────────────────────────────────┤
│ Domain library (TypeScript classes)          │  competitions, structures, rounds,
│                                              │  poules, games, scores, rankings
├──────────────────────────────────────────────┤
│ Cosmos DB (MongoDB API)                      │  own database per environment,
│                                              │  dev: local MongoDB 8 via docker     │
└──────────────────────────────────────────────┘
```

## Domain layer

Pure TypeScript classes, no framework dependencies. The domain follows the proven model of ngx-sport / php-sports:

- `Sport`, `Association`, `League`, `Season`, `Competition`
- `Structure` → `Category` → `Round` → `Poule` → `Place`
- `Game` (against / together), `Score`, `Period`
- `Competitor`, `Team`, `Person`, `Referee`, `Field`
- `Qualify` rules, `Ranking` calculation, `Planning`

Design principles:

- **Classes first** — the domain is defined as TypeScript classes with behavior, not just interfaces/DTOs.
- **Immutable identifiers** — entities derive from an `Identifiable` base.
- **Serialization boundary** — explicit mapping between domain classes and JSON (API + persistence).
- **No framework imports** — the library compiles with plain `tsc` and is consumable by any TS/JS runtime.

## API layer

- OpenAPI 3.x specification describing **all** endpoints — contract-first where possible.
- Resource-oriented REST, aligned with common sports API conventions (see [Sports API standards](Sports-API-standards)).
- Node.js backend (same stack pattern as the fctoernooi-llm backend).
- Versioned (`/v1/...`).

## Security / APIM

- No end users: only systems call the API.
- Published behind Azure API Management, same pattern as fctoernooi-llm (`infra/gateway.bicep`).
- Machine-to-machine auth: APIM subscription keys and/or Entra ID client-credentials flow.
- The backend itself is not publicly reachable except through APIM.

## Persistence

- **Cosmos DB for MongoDB** (same Cosmos type as fctoernooi-llm), with a dedicated database for ts-sports-api.
- Environments: `dev` first (own database), later `prod`.
- Local development uses MongoDB 8 in docker-compose, mirroring the Cosmos Mongo API.

## Relation to other repositories

| Repository | Relation |
|---|---|
| ngx-sport | Will be **replaced** by ts-sports-api |
| php-sports | Same domain in PHP; reference for domain rules |
| fctoernooi-llm | Primary consumer of this API |
| sports-definitions | Shared sport definitions source |
