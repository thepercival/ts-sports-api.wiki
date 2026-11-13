# ts-sports-api

## Project goal

**ts-sports-api** is a TypeScript REST API for sports competitions and tournaments. The sports domain classes and calculation logic belong in the separate **ts-sports** library; ts-sports-api exposes them to system consumers through a fully described API.

It is the successor to [ngx-sport](https://github.com/thepercival/ngx-sport) (Angular-coupled TypeScript library) and aligns with the domain of [php-sports](https://github.com/thepercival/php-sports). The goals:

1. **Framework-agnostic TypeScript domain classes** — a clean, standalone library with no Angular (or other framework) dependency. The domain is defined first as TypeScript classes.
2. **Separate ts-sports library** — domain classes and sports logic are developed in ts-sports and published as an npm package; ts-sports-api consumes that package and exposes API endpoints.
3. **All sports/games supported** — the model must hold for *every* sport and game type (head-to-head, performance comparison and field contest modes, team and individual entries, cyclic schedules such as bridge/whist movements).
4. **A fully described REST API** — every endpoint is described (OpenAPI 3.x). The API specification is a first-class deliverable, not an afterthought.
5. **System-to-system only** — there are no end users. All consumers are other systems. Authentication and access are machine-to-machine.
6. **Behind Azure API Management (APIM)** — the API is published exclusively through APIM, following the same gateway setup as [fctoernooi-llm](https://github.com/thepercival/fctoernooi-llm).
7. **Multiple consumers** — the API serves ~5 sports-related applications, among which [fctoernooi-llm](https://github.com/thepercival/fctoernooi-llm) (it acts largely as its backend).
8. **Replaces ngx-sport** — the ts-sports library takes over ngx-sport's role in the fctoernooi workspace; ts-sports-api provides the system-to-system API.

## Subdomains

ts-sports-api is split into three subdomains:

| # | Subdomain | Scope |
|---|---|---|
| 1 | **organization** | everything from `Association` up to `Competition`, including association-owned `Referee` and Consumer-owned `FieldVenue` records, participants (`Competitor`/`TeamCompetitor`/`PersonCompetitor`) and competition-scoped `CompetitionReferee` / `CompetitionField` assignments. A competition has only one competitor kind. A consumer application can use multiple associations and tracks/enforces how they are used within its own boundaries. Associations may have parents/children, but all hierarchy relations must stay within the same consumer scope. Resources retain their defined Association or Consumer ownership. |
| 2 | **structure** | categories, structure cells, rounds, qualification, poules, places — and the games themselves, but *only* the games as schedule elements (no details). Categories organize the structure; different categories can share competition fields and referees, each with explicit category eligibility. |
| 3 | **game details** | all game details: score, periods/phases, events (goals/cards/subs), statistics, lineups — plus the games themselves. Start time is game data; a game may reference its competition's `CompetitionField` and `CompetitionReferee` (no separate planning concept). |

Notes:
- Categories and structure cells belong to *structure*. Games appear in both *structure* (as schedule elements) and *game details* (with scores, events and statistics).
- **Sports logic belongs in ts-sports**: standings are calculated dynamically from rules + poules + games, and structure generation is calculation logic as well. This logic is separate from the object classes and is exposed to consumers through ts-sports-api.
- **Sports/variants are administrator-managed**: competition configuration selects one or more existing variants. Individual competitors may play in temporary doubles sides, reassigned after each game round using performance/history (e.g. king-of-the-court or a ladder-toernooi). These reassignment policies belong to the competition format, not the sport's interaction mode.

## Storage

See [Storage](Storage): local & dev on the external MongoDB at `db.cdkdev.nl` (own database), prod on Cosmos DB (MongoDB API) — the same Cosmos type as the other fctoernooi-cloud applications.

## Pages

- [Architecture](Architecture) — technical design: domain layer, API layer, infrastructure
- [Storage](Storage) — database strategy per environment
- [Existing Sports API Approaches](Sports-API-standards) — informational research only; no external standard is adopted
- [Domain model](Domain-model) — the core entities and their relations
- [Entity and property migration inventory](Entity-property-inventory) — PHP/ngx-sport properties, naming and deprecation evidence; temporary reference for the entity-by-entity walkthrough before implementing ts-sports classes
- [Sport definition](Sport-definition) — agreed sport/variant direction, interaction modes, administration, dynamic partners and an example sports catalogue; detailed schemas/API contract still to be designed

## Status

🚧 Project bootstrap phase — see the [project board](https://github.com/users/thepercival/projects) for tasks.
