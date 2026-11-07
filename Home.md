# ts-sports-api

## Project goal

**ts-sports-api** is a new sports library and REST API, written in TypeScript, that models competitions and tournaments: structures, rounds, poules, places, games, scores, rankings and planning.

It is the successor to [ngx-sport](https://github.com/thepercival/ngx-sport) (Angular-coupled TypeScript library) and aligns with the domain of [php-sports](https://github.com/thepercival/php-sports). The goals:

1. **Framework-agnostic TypeScript domain classes** — a clean, standalone library with no Angular (or other framework) dependency. The domain is defined first as TypeScript classes.
2. **Domain library published as npm package** — besides powering the API, the domain library is published separately as an npm package so TypeScript consumers can use the classes directly.
3. **All sports/games supported** — the model must hold for *every* sport and game type (against and together game modes, team and individual sports, cyclic schedules such as bridge/whist movements).
4. **A fully described REST API** — every endpoint is described (OpenAPI 3.x). The API specification is a first-class deliverable, not an afterthought.
5. **System-to-system only** — there are no end users. All consumers are other systems. Authentication and access are machine-to-machine.
6. **Behind Azure API Management (APIM)** — the API is published exclusively through APIM, following the same gateway setup as [fctoernooi-llm](https://github.com/thepercival/fctoernooi-llm).
7. **Multiple consumers** — the API serves ~5 sports-related applications, among which [fctoernooi-llm](https://github.com/thepercival/fctoernooi-llm) (it acts largely as its backend).
8. **Replaces ngx-sport** — in the fctoernooi workspace, this library takes over the role currently fulfilled by ngx-sport.

## Subdomains

ts-sports-api is split into three subdomains:

| # | Subdomain | Scope |
|---|---|---|
| 1 | **organization** | everything from `Association` up to `Competition` incl. `Category`, plus participants (`Competitor`/`Team`/`Person`) and resources (`Referee`, `Field`/venue). A **consumer** (system/app) is coupled to an association and may create/manage everything under that association; nothing outside an association can be created via the API. |
| 2 | **structure** | rounds, qualification, poules, places — and the games themselves, but *only* the games as schedule elements (no details) |
| 3 | **game details** | all game details: score, periods/phases, events (goals/cards/subs), statistics, lineups — plus the games themselves. Start time, field and referee are plain game attributes (no separate planning concept); referees and fields are organization entities referenced from games. |

Notes:
- Games appear in both *structure* (as structure/schedule elements) and *game details* (with scores, events and statistics).
- **Logic is separated from the object classes**: standings are calculated dynamically from rules + poules + games, and structure generation is calculation logic as well. Both live in ts-sports-api, but apart from the data classes.

## Storage

See [Storage](Storage): local & dev on the external MongoDB at `db.cdkdev.nl` (own database), prod on Cosmos DB (MongoDB API) — the same Cosmos type as the other fctoernooi-cloud applications.

## Pages

- [Architecture](Architecture) — technical design: domain layer, API layer, infrastructure
- [Storage](Storage) — database strategy per environment
- [Sports API standards](Sports-API-standards) — alignment with existing sports data standards
- [Domain model](Domain-model) — the core entities and their relations

## Status

🚧 Project bootstrap phase — see the [project board](https://github.com/users/thepercival/projects) for tasks.
