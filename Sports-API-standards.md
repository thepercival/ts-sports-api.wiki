# Existing Sports API Approaches

This page records existing standards and API conventions for awareness only. **ts-sports-api does not adopt or align itself to an external sports standard.** Its domain model, terminology and API contract will be designed for the requirements of ts-sports and its consumers. External sources may be consulted as background, but they do not prescribe design decisions.

## 1. Open / formal standards

**IPTC SportsML-G2** ([iptc.org/standards/sportsml-g2](https://iptc.org/standards/sportsml-g2)) — an open, vendor-neutral XML/XSD standard for sports data interchange, maintained by IPTC. Its model includes `tournament`, `tournament-part`, `sports-event`, `team`, `player`, `schedule`, `standing` and `statistic`. This is documented as an example of an existing approach, not as a model or naming source ts-sports-api intends to follow.

**schema.org** ([SportsEvent](https://schema.org/SportsEvent), [SportsTeam](https://schema.org/SportsTeam)) — de-facto web vocabulary. `SportsEvent` has `homeTeam`/`awayTeam`/`competitor`. No native competition/season/standings types — event-centric, useful mainly for exposing individual games as JSON-LD, less for internal modeling.

**Olympic Data Feed (ODF)** — IOC's XML feed; access restricted to accredited partners, not usable as open reference. No ISO standard for sports competition data exists. World Athletics / OpenTrack: no single open standard; mostly proprietary formats or SportsML's athletics vocabulary.

## 2. De-facto commercial API conventions (informational)

Commercial/community APIs converge strongly on one resource vocabulary:

- **football-data.org**: `Competition → Season → Match (stage, group, matchday) → Standings / Scorers`
- **TheSportsDB**: `League → Season → Event (= fixture) → Table (standings)`; publishes an OpenAPI/Swagger spec
- **API-Football / Sportmonks / Sportradar / Opta**: converge on `league/competition → season → round/stage → fixture/match → standings → events/statistics`, with teams/players as shared reference entities and near-identical `status` enums (NOT_STARTED/LIVE/FINISHED)

These APIs use overlapping terms such as competition/league, season, round/stage, match/fixture/event and standings. This is descriptive only; it does not establish preferred terminology for ts-sports-api.

## 3. OpenAPI-first specs in the wild

No canonical, widely-adopted open-source OpenAPI spec dedicated to tournament structures exists. Closest artifacts: [OpenLigaDB](https://github.com/OpenLigaDB/OpenLigaDB-Samples) (leagues → seasons → matchdays → matches) and reverse-engineered OpenAPI YAMLs for commercial feeds. This space is standard-less at the OpenAPI level — no risk of conflicting with an authoritative spec.

## ts-sports-api decision

No external sports standard or commercial API convention will be adopted as the design baseline. The project will choose its own domain model and API terminology based on its sports requirements and consumer needs. Compatibility mappings can be considered later if a concrete integration requires them.

## Sources

- https://iptc.org/standards/sportsml-g2
- https://iptc.org/std/SportsML/3.1/documentation/sportsml_xsd.html
- https://schema.org/SportsEvent · https://schema.org/SportsTeam
- https://www.football-data.org/documentation/api
- https://www.thesportsdb.com/documentation
- https://github.com/OpenLigaDB/OpenLigaDB-Samples
