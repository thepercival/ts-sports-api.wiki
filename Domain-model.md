# Domain model

The core entities, organised by the three subdomains. Based on the proven ngx-sport / php-sports domain; subject to refinement during design.

## Design principles

- **Data classes separated from logic** — the object classes hold data and invariants; calculations (standings, structure generation) are separate logic modules in the ts-sports library. ts-sports-api consumes and exposes this functionality.
- **Must hold for all sports/games** — against and together game modes, team and individual sports, cyclic schedules (e.g. bridge/whist movements).
- **Multi-tenant by association** — a *consumer* (system/app) is coupled to an `Association` and manages everything under it. Nothing outside an association can be created via the API.

## Subdomain 1 — organization

| Entity | Description |
|---|---|
| `Sport` | A sport definition (football, tennis, …) incl. game mode (against/together), default scoring. Creatable via the API (details to be worked out). |
| `Association` | Governing organisation; the tenant boundary — each consumer is coupled to one association |
| `League` | A named league within an association |
| `Season` | A period (e.g. 2026/2027) |
| `Competition` | League + season: the thing that is actually played. Owns its competitors and referee assignments; configures fields through its `CompetitionSport` variants. |
| `Competitor` | Abstract/shared contract for a participant entry in exactly one competition. Common capabilities include start location, name, presence and public/private information. |
| `TeamCompetitor` | A competition entry that refers to a team. |
| `PersonCompetitor` | A competition entry that refers to a person. |
| `Team` / `Person` | The underlying participant referenced by its corresponding competitor variant. |
| `CompetitionReferee` | A referee assignment belonging to a competition (e.g. initials, priority and optional contact/info), with the categories in which it may be used; games can reference it. |
| `CompetitionSport` | A sport/game-mode configuration belonging to a competition. |
| `CompetitionField` | A competition field entry belonging to a `CompetitionSport` (e.g. name and priority), with the categories in which it may be used; games can reference it. This is a competition-scoped field entry, not necessarily a reusable venue entity. |

### Competitor invariant

A competition has exactly one competitor kind: either `TeamCompetitor` entries or `PersonCompetitor` entries, never a mixture. Both variants implement the shared `Competitor` contract; the specific participant reference is the variant-specific part.

The existing php-sports model is useful prior art: it defines a shared `Competitor` interface and a `TeamCompetitor` implementation with competition, start-location, presence and public/private-info behavior. Its current model does not define a `PersonCompetitor`; that is a required extension for ts-sports, not an existing PHP class.

### Competition relationships

- `Competition` → `CompetitionReferee` (competition-scoped assignments).
- `Competition` → `CompetitionReferee`, and `Competition` → `CompetitionSport` → `CompetitionField`; the same competition resources may be shared across multiple categories.
- **Confirmed rule for ts-sports:** each `CompetitionField` and `CompetitionReferee` records which categories it is allowed to serve; game assignment must respect that category eligibility.
- `Competition` → one homogeneous collection of `Competitor` entries, all of the same subtype.
- Games may reference a `CompetitionReferee` and a `CompetitionField`; those references must belong to the same competition and be eligible for the game's category.

This category-eligibility rule is a ts-sports requirement. The inspected php-sports `CompetitionField` and `CompetitionReferee` classes do not currently model category eligibility.

## Subdomain 2 — structure

| Entity | Description |
|---|---|
| `Category` | A competition subdivision (e.g. age group), used to organize its structure and games. Multiple categories may be scheduled using the same competition fields and referees, subject to each resource's category eligibility. |
| `Structure` | The complete bracket/grouping layout of a competition, containing its categories |
| `StructureCell` | The structure for one category at one round number; contains the rounds for that category/round stage |
| `Round` | A stage in the knock-out/qualification tree |
| `Poule` | A group within a round |
| `Place` | A slot within a poule which a competitor can occupy |
| `QualifyGroup` / `QualifyRule` | How places qualify to next rounds |
| `Game` (schedule view) | A match as structure element: which places meet, in which poule/round. No details. |

Structure generation (e.g. 16 participants → 4 poules, incl. round-robin and cyclic schedules) is **calculation logic in ts-sports**, separate from these classes.

## Subdomain 3 — game details

| Entity | Description |
|---|---|
| `Game` (detail view) | The match itself, incl. start time and optional references to its competition's `CompetitionField` and `CompetitionReferee`; each reference must be allowed for the game's category (there is no separate planning concept) |
| `GamePlace` | Participation of a place in a game (against or together mode) |
| `Score` | Score of a game, possibly per phase/unit (sets, periods) |
| `Period` / phases | Halves, sets, extra time, shoot-out |
| `Event` | Goals, cards, substitutions |
| `Statistic` | Statistics per player/team |
| `Lineup` | Lineups/formations |

## Calculated (logic, not stored)

| Concept | Description |
|---|---|
| `Standing`/ranking | Calculated dynamically from rules + poules + games, with configurable rules. Not stored; calculation logic lives in ts-sports, apart from the data classes. |
| Structure generation | Generates a structure from participant counts and settings; calculation logic lives in ts-sports, apart from the data classes. |

## Persistence

Documents are stored per environment (see [Storage](Storage)). Aggregate boundaries (which entities form one document) are a design task — candidate: one aggregate per subdomain around `Competition`.
