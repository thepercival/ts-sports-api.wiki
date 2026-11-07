# Domain model

The core entities, based on the proven ngx-sport / php-sports domain. Subject to refinement during design.

## Competition context

| Entity | Description |
|---|---|
| `Sport` | A sport definition (football, tennis, …) incl. game mode (against/together), default scoring |
| `Association` | Governing organisation (federation/club) |
| `League` | A named league within an association |
| `Season` | A period (e.g. 2026/2027) |
| `Competition` | League + season: the thing that is actually played |

## Structure

| Entity | Description |
|---|---|
| `Structure` | The complete bracket/grouping layout of a competition |
| `Category` | Top-level split within a structure (e.g. age groups) |
| `Round` | A stage in the knock-out/qualification tree |
| `Poule` | A group within a round |
| `Place` | A slot within a poule which a competitor can occupy |
| `QualifyGroup` / `QualifyRule` | How places qualify to next rounds |

## Games & scores

| Entity | Description |
|---|---|
| `Game` | A match: *against* (2 sides) or *together* (shared, e.g. athletics heats) |
| `GamePlace` | Participation of a place in a game |
| `Score` | Score of a game (possibly multiple phases/units) |
| `Period` | Game period / timing |

## Participants & resources

| Entity | Description |
|---|---|
| `Competitor` | Occupant of a starting place (team or person) |
| `Team` / `Person` | The actual participant |
| `Referee` | Game official |
| `Field` | Playing field/court assigned to games |

## Derived

| Concept | Description |
|---|---|
| `Ranking` | Calculated standings per poule/round, with configurable rules |
| `Planning` | Assignment of games to fields, referees and time slots |

## Persistence

Documents are stored in Cosmos DB (MongoDB API). Aggregate boundaries (which entities form one document) are a design task — candidate: `Competition` (with structure) as the main aggregate.
