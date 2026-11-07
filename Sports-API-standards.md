# Sports API standards

Research into existing standards and de-facto data models for sports APIs, and how ts-sports-api aligns with them.

## 1. Open / formal standards

**IPTC SportsML-G2** ([iptc.org/standards/sportsml-g2](https://iptc.org/standards/sportsml-g2)) — the only genuine open, vendor-neutral standard for sports data interchange, maintained by the news-agency consortium IPTC. Used by BBC, AP, Reuters, ESPN, Yahoo Sports. Core hierarchy: **`tournament → tournament-part → sports-event → team → player → player-stat`**. `tournament-part` is a generic, typed element for sub-divisions (round, stage, group) — directly analogous to ngx-sport's round/poule concept. Top-level schema elements (v3.1): `sports-event`, `tournament`, `schedule`, `standing`, `statistic` — standings are a first-class sibling of events. XML/XSD based, but the naming is directly reusable.

**schema.org** ([SportsEvent](https://schema.org/SportsEvent), [SportsTeam](https://schema.org/SportsTeam)) — de-facto web vocabulary. `SportsEvent` has `homeTeam`/`awayTeam`/`competitor`. No native competition/season/standings types — event-centric, useful mainly for exposing individual games as JSON-LD, less for internal modeling.

**Olympic Data Feed (ODF)** — IOC's XML feed; access restricted to accredited partners, not usable as open reference. No ISO standard for sports competition data exists. World Athletics / OpenTrack: no single open standard; mostly proprietary formats or SportsML's athletics vocabulary.

## 2. De-facto commercial API conventions

Commercial/community APIs converge strongly on one resource vocabulary:

- **football-data.org**: `Competition → Season → Match (stage, group, matchday) → Standings / Scorers`
- **TheSportsDB**: `League → Season → Event (= fixture) → Table (standings)`; publishes an OpenAPI/Swagger spec
- **API-Football / Sportmonks / Sportradar / Opta**: converge on `league/competition → season → round/stage → fixture/match → standings → events/statistics`, with teams/players as shared reference entities and near-identical `status` enums (NOT_STARTED/LIVE/FINISHED)

Common denominator naming: **competition, season, round/stage/group, fixture/match, team, standing(s), score**.

## 3. OpenAPI-first specs in the wild

No canonical, widely-adopted open-source OpenAPI spec dedicated to tournament structures exists. Closest artifacts: [OpenLigaDB](https://github.com/OpenLigaDB/OpenLigaDB-Samples) (leagues → seasons → matchdays → matches) and reverse-engineered OpenAPI YAMLs for commercial feeds. This space is standard-less at the OpenAPI level — no risk of conflicting with an authoritative spec.

## 4. Alignment decisions for ts-sports-api

Align on the **intersection** of SportsML's formal model and the commercial de-facto convention (they already agree almost completely):

```
competition → season → round/stage → poule/group → game/fixture → score/result
                                                    ↘ standing/ranking
```

Concretely:

- Keep `competition` / `season` as top-level containers (matches football-data.org & TheSportsDB).
- Use **`round`** for the structural phase; treat `stage`/`group` as standards-aligned synonyms when cross-walking to external feeds.
- Call fixtures **`game`** internally (ngx-sport heritage) but expose **`match`/`fixture`** as documented aliases in the public API docs — all three are industry-interchangeable.
- Use **`standing`** as the external term for calculated rankings; "ranking" remains an internal/legacy alias.
- Document `poule` / `place` as ts-sports-api-specific: no standard models round-robin pool composition explicitly, so this is a legitimate original contribution, not a divergence.

## Sources

- https://iptc.org/standards/sportsml-g2
- https://iptc.org/std/SportsML/3.1/documentation/sportsml_xsd.html
- https://schema.org/SportsEvent · https://schema.org/SportsTeam
- https://www.football-data.org/documentation/api
- https://www.thesportsdb.com/documentation
- https://github.com/OpenLigaDB/OpenLigaDB-Samples
