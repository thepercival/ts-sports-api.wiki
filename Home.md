# ts-sports-api

## Project goal

**ts-sports-api** is a new sports library and REST API, written in TypeScript, that models competitions and tournaments: structures, rounds, poules, places, games, scores, rankings and planning.

It is the successor to [ngx-sport](https://github.com/thepercival/ngx-sport) (Angular-coupled TypeScript library) and aligns with the domain of [php-sports](https://github.com/thepercival/php-sports). The goals:

1. **Framework-agnostic TypeScript domain classes** — a clean, standalone library with no Angular (or other framework) dependency. The domain is defined first as TypeScript classes.
2. **A fully described REST API** — every endpoint is described (OpenAPI 3.x). The API specification is a first-class deliverable, not an afterthought.
3. **System-to-system only** — there are no end users. All consumers are other systems. Authentication and access are machine-to-machine.
4. **Behind Azure API Management (APIM)** — the API is published exclusively through APIM, following the same gateway setup as [fctoernooi-llm](https://github.com/thepercival/fctoernooi-llm).
5. **Primary consumer: fctoernooi-llm** — ts-sports-api acts largely as the backend for the fctoernooi-llm project (LLM/MCP tooling for tournaments).
6. **Replaces ngx-sport** — in the fctoernooi workspace, this library takes over the role currently fulfilled by ngx-sport.

## Storage

- **Cosmos DB (MongoDB API)** — same Cosmos type as used by fctoernooi-llm.
- **Own database** — ts-sports-api gets its own database, starting with a dedicated **dev** database.
- **Local development** — MongoDB 8 via docker-compose (same pattern as fctoernooi-llm `infra/mongodb/docker-compose.yml`).

## Pages

- [Architecture](Architecture) — technical design: domain layer, API layer, infrastructure
- [Sports API standards](Sports-API-standards) — alignment with existing sports data standards
- [Domain model](Domain-model) — the core entities and their relations

## Status

🚧 Project bootstrap phase — see the [project board](https://github.com/users/thepercival/projects) for tasks.
