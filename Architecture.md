# Architecture

## Layers

```
┌──────────────────────────────────────────────┐
│ Azure API Management (APIM)                  │  gateway, auth (subscription keys /
│                                              │  client credentials), rate limiting
├──────────────────────────────────────────────┤
│ REST API (Node.js / TypeScript)              │  OpenAPI 3.x described endpoints,
│                                              │  system-to-system only (~5 consumers)
├──────────────────────────────────────────────┤
│ Domain library (TypeScript classes)          │  three subdomains: organization,
│ + calculation logic (standings, generation)  │  structure, game details
├──────────────────────────────────────────────┤
│ MongoDB (local/dev: db.cdkdev.nl)            │  own database per environment,
│ Cosmos DB MongoDB API (prod)                 │  see Storage page
└──────────────────────────────────────────────┘
```

## Domain layer

Pure TypeScript classes, no framework dependencies, split into three subdomains (see [Domain model](Domain-model)):

1. **organization** — `Sport`, `Association`, `League`, `Season`, `Competition`, `Category`, `Competitor`, `Team`, `Person`, `Referee`, `Field`
2. **structure** — `Structure`, `Round`, `Poule`, `Place`, `QualifyGroup`/`QualifyRule`, `Game` (schedule view)
3. **game details** — `Game`, `GamePlace`, `Score`, `Period`, events, statistics, lineups

Design principles:

- **Classes first** — the domain is defined as TypeScript classes with invariants.
- **Logic separated from data classes** — standings calculation and structure generation are separate logic modules within ts-sports-api.
- **All sports/games** — the model holds for every sport: against/together modes, team and individual, cyclic schedules.
- **Immutable identifiers** — entities derive from an `Identifiable` base.
- **Serialization boundary** — explicit mapping between domain classes and JSON (API + persistence).
- **No framework imports** — the library compiles with plain `tsc`, is consumable by any TS/JS runtime and is **published separately as an npm package**.

## API layer

- OpenAPI 3.x specification describing **all** endpoints — contract-first where possible.
- Resource-oriented REST, aligned with common sports API conventions (see [Sports API standards](Sports-API-standards)).
- Node.js backend (same stack pattern as the fctoernooi-llm backend).
- Versioned (`/v1/...`).

## Security / APIM

- No end users: only systems (**consumers**, ~5 sports-related applications) call the API.
- A consumer is coupled to an `Association` and is authorized for everything under that association only.
- Published behind Azure API Management, same pattern as fctoernooi-llm (`infra/gateway.bicep`).
- Machine-to-machine auth: APIM subscription keys and/or Entra ID client-credentials flow.
- The backend itself is not publicly reachable except through APIM.

## Persistence

See [Storage](Storage): local & dev use the external MongoDB on `db.cdkdev.nl` (own dedicated database, VPS outside Azure); prod uses Cosmos DB for MongoDB (same Cosmos type as the other fctoernooi-cloud applications). The persistence layer targets the MongoDB wire protocol so both work.

## Relation to other repositories

| Repository | Relation |
|---|---|
| ngx-sport | Will be **replaced** by ts-sports-api |
| php-sports | Same domain in PHP; reference for domain rules |
| fctoernooi-llm | Primary consumer of this API |
| sports-definitions | Shared sport definitions source |
