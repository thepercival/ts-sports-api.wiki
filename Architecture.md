# Architecture

## Layers

```
┌──────────────────────────────────────────────┐
│ Azure API Management (APIM)                  │  gateway, authentication,
│                                              │  rate limiting
├──────────────────────────────────────────────┤
│ ts-sports-api (Node.js / TypeScript)         │  OpenAPI 3.x REST backend,
│                                              │  system-to-system only (~5 consumers)
├──────────────────────────────────────────────┤
│ ts-sports npm library                        │  domain classes + calculation logic
│                                              │  (standings, structure generation)
├──────────────────────────────────────────────┤
│ MongoDB (local/dev: db.cdkdev.nl)            │  own database per environment,
│ Cosmos DB MongoDB API (prod)                 │  see Storage page
└──────────────────────────────────────────────┘
```

## ts-sports library

Pure TypeScript classes, no framework dependencies, split into three subdomains (see [Domain model](Domain-model)):

1. **organization** — `Sport`, `SportVariant`, `Association` (parent/children), `Referee`, `FieldVenue`, `League`, `Season`, `Competition`, `Competitor` (`TeamCompetitor` or `PersonCompetitor`), `Team`, `Person`, `CompetitionReferee`, `CompetitionSport`, `CompetitionField`
2. **competition structure** (working domain name) — participant progression by category (categories may share or differ in progression), stages, groups/poules, places, qualification/progression rules. Legacy names and the need for a separate `StructureCell` entity remain under discussion.
3. **game** (working domain name) — one canonical Game and its participation, scores/results, periods, events, statistics and lineups. How its relationship to structure and planning is represented remains to be designed.

Design principles:

- **Classes first** — the domain is defined as TypeScript classes with invariants.
- **Logic separated from data classes** — standings calculation and structure generation are separate logic modules in ts-sports.
- **All sports/games** — variants distinguish head-to-head, performance comparison and field contests, independently of person/team entry. Competition formats support cyclic schedules and performance/history-based reassignment of temporary sides for individual competitors (see [Sport definition](Sport-definition)).
- **Catalogue versus competition configuration** — administrators maintain sports and variants; a competition selects one or more variants. Next game-round generation belongs to ts-sports logic; generated game sides and assignments are retained as data.
- **Planning remains to be designed** — planning may cover a complete stage, part of a stage or be manual; dynamic formats may also generate assignments incrementally per GameRound. Do not treat schedule representation and game details as two separate Game entities.
- **Immutable identifiers** — entities derive from an `Identifiable` base.
- **Serialization boundary** — explicit mapping between domain classes and JSON (API + persistence).
- **No framework imports** — the library compiles with plain `tsc`, is consumable by any TS/JS runtime and is **published as the ts-sports npm package**.

## ts-sports-api layer

The REST backend depends on the ts-sports npm package. It handles transport, API validation, persistence and machine-to-machine authorization; sports-domain calculations remain in ts-sports. Consumer applications manage their own user/tenant usage boundaries across associations; the API validates association ownership and resource-reference consistency.

- OpenAPI 3.x specification describing **all** endpoints — contract-first where possible.
- Resource-oriented REST, aligned with common sports API conventions (see [Sports API standards](Sports-API-standards)).
- Node.js backend (same stack pattern as the fctoernooi-llm backend).
- Versioned (`/v1/...`).

## Security / APIM

- No end users: only systems (**consumers**, ~5 sports-related applications) call the API.
- Consumer is an external application/ownership boundary, not a sports-domain entity; `consumerId` is a stable opaque reference. Consumer authentication, registration and ID mapping stay at the API boundary.
- A consumer application can use multiple Associations; there is no one-consumer/one-association restriction.
- Each Association records its owning application through `consumerId` and at most one parent through nullable `parentId`. Parent and child must have the same owning consumer; see [agreed Association properties](Domain-model#association--agreed-json-properties).
- The application tracks how each association is used and enforces its own user, tenant and usage boundaries. Association ownership is an organizational scope, not automatically an application tenant.
- Association parent/child relations must remain within the same consumer scope; the API must reject cross-consumer links, self-links and cycles. Hierarchy membership does not automatically grant resource access or inheritance.
- Associations own reusable Referee records; Consumers own reusable FieldVenue locations. Competition-specific assignments retain their own category eligibility and game references, and a competition can only reference a FieldVenue from its Consumer.
- Machine-to-machine authorization remains an API responsibility. Detailed consumer access rules are still to be designed and must not assume that authentication grants unrestricted access to every association.
- Published behind Azure API Management, same pattern as fctoernooi-llm (`infra/gateway.bicep`).
- Machine-to-machine auth through APIM subscription keys.
- The backend itself is not publicly reachable except through APIM.

## Persistence

See [Storage](Storage): local & dev use the external MongoDB on `db.cdkdev.nl` (own dedicated database, VPS outside Azure); prod uses Cosmos DB for MongoDB (same Cosmos type as the other fctoernooi-cloud applications). The persistence layer targets the MongoDB wire protocol so both work.

## Relation to other repositories

| Repository | Relation |
|---|---|
| ngx-sport | Will be **replaced** by the ts-sports library; ts-sports-api provides the REST API |
| ts-sports | Domain classes and sports calculation logic; consumed by ts-sports-api and published as an npm package |
| php-sports | Same domain in PHP; reference for domain rules |
| fctoernooi-llm | Primary consumer of this API |
