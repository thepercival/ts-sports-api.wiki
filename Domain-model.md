# Domain model

The core entities, organised by the three subdomains. The ngx-sport / php-sports domain is supporting prior art, not a binding specification; subject to refinement during design. This page is an entity overview, not yet a complete definition of every entity. Detailed definitions are developed entity by entity, starting with the [Sport definition proposal](Sport-definition).

See the [Entity and property migration inventory](Entity-property-inventory) for the PHP/TypeScript property comparison, source names, deprecation evidence and provisional migration decisions. Review the inventory before implementing the new ts-sports classes; later each entity will link to its library definition, with OpenAPI derived after schema/serialization decisions.

## Design principles

- **Data classes separated from logic** — the object classes hold data and invariants; calculations (standings, structure generation) are separate logic modules in the ts-sports library. ts-sports-api consumes and exposes this functionality.
- **Must hold for all sports/games** — direct contests and performance comparison, team and individual entries, cyclic schedules (e.g. bridge/whist movements). The [Sport definition](Sport-definition) distinguishes `headToHead`, `performanceComparison` and `fieldContest` variants; this domain direction is agreed, while detailed schemas remain to be designed.
- **Association scope, not application tenancy** — a consumer application can use multiple Associations. The application tracks how each association is used and enforces its own user, tenant and usage boundaries; these are not defined by a one-consumer/one-association mapping. Association-scoped competition resources retain their owning association and must have consistent references.
- **Shared administrator-managed sport catalogue** — an authorized administrator adds sports and variants on request; competition configuration selects existing variants. Sports/variants are not association-owned. Catalogue administration is distinct from competition management.

## Subdomain 1 — organization

| Entity | Description |
|---|---|
| `Sport` | A shared administrator-managed activity definition. Agreed JSON properties: `id`, `name`, nullable `description`, `isArchived`. No association ownership or gameplay configuration; see the [Sport definition](Sport-definition). |
| `SportVariant` | An administrator-managed reusable format of one sport: interaction mode, participation composition, result definition, outcome rules and optional standing defaults. Revision/schema details remain to be designed. |
| `Association` | Governing organisation and organizational scope for leagues, seasons, referees and field venues. Can have a parent and/or children, with hierarchy relations restricted to the same consumer. A consumer application can use multiple associations and manages its own usage boundaries; an association is not inherently an application tenant. |
| `Referee` | A reusable referee record belonging to an association, distinct from a referee's assignment to a particular competition. |
| `FieldVenue` | A reusable named playing location (e.g. a pitch or court) belonging to an association, distinct from its competition-specific field configuration. Detailed location properties remain to be designed. |
| `League` | A named league within an association |
| `Season` | A period (e.g. 2026/2027) belonging to exactly one Association; leagues within that association may use it for their competitions. |
| `Competition` | League + season: the thing that is actually played. Selects one or more sport variants through `CompetitionSport`, owns its competitors and referee assignments, and configures fields through those sport configurations. |
| `Competitor` | Abstract/shared contract for a participant entry in exactly one competition. Common capabilities include start location, name, presence and public/private information. |
| `TeamCompetitor` | A competition entry that refers to a team. |
| `PersonCompetitor` | A competition entry that refers to a person. |
| `Team` / `Person` | The underlying participant referenced by its corresponding competitor variant. |
| `CompetitionReferee` | An association's assignment of a Referee to a particular competition. Contains competition-specific priority and category eligibility; games reference this assignment, not the reusable referee record directly. |
| `CompetitionSport` | A sport configuration belonging to a competition. Proposed refinement: selects one SportVariant revision and retains validated effective rules so later catalogue edits cannot change existing competitions. |
| `CompetitionField` | An association's assignment of a FieldVenue to a particular competition, configured under a `CompetitionSport` (e.g. name and priority). Holds competition-specific category eligibility; games reference this assignment, not the reusable venue directly. |

**Agreed variant participation rules:** head-to-head uses an exact `competitorsPerSide` count. Performance comparison and field contests use `minCompetitorsPerGame` / `maxCompetitorsPerGame` solely as sport-rule limits; a null maximum means no sport-rule maximum. Competition configuration sets actual group sizes within those limits and resource capacity. See the [JSON properties and examples](Sport-definition#3-agreed-properties-and-rule-definitions).

### Association — agreed JSON properties

| Property | JSON type | Required | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `consumerId` | string | Yes | No | 1 / 128; no whitespace | Owning consumer application; one consumer can own multiple associations. |
| `name` | string | Yes | No | 2 / 40 | Organization name; not whitespace-only. PHP length limits. |
| `description` | string or null | Yes | Yes | Non-null: 1 / 50 | Optional explanation; null when absent. Unlike PHP normalization, supplied empty/whitespace-only text is invalid; use null. |
| `parentId` | string or null | Yes | Yes | Non-null: 1 / 128; no whitespace | Reference to at most one parent Association; null for a root. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; archiving preserves existing references. |

**Required versus nullable:** all six properties must be present in a complete Association JSON representation. Only `description` and `parentId` may be null; `name` must not be empty or whitespace-only. A nullable property is not an omitted property. Create/update request requirements, identifier generation and server-applied defaults will be defined separately in the API contract; the complete representation does not prescribe those request shapes.

```json
{
  "id": "association-padelclub",
  "consumerId": "consumer-tournament-app",
  "name": "Padelclub Zwolle",
  "description": null,
  "parentId": null,
  "isArchived": false
}
```

Children are queried through their `parentId`; do not store a duplicate `childrenIds` collection. Leagues, seasons, referees and field venues reference their association through `associationId`, rather than duplicating their collections on Association. JSON contains identifiers, not circular object references.

### Referee — agreed JSON properties

A reusable referee record belonging to exactly one Association.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `associationId` | string | Yes | No | 1 / 128; no whitespace | Reference to the owning Association. |
| `name` | string | Yes | No | 1 / 30 | Display name; must not be empty or whitespace-only. PHP length limits. |
| `initials` | string or null | Yes | Yes | Non-null: 1 / 3 | Optional short label; null when absent. PHP length limits. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; archiving preserves existing references. |

```json
{
  "id": "referee-123",
  "associationId": "association-padelclub",
  "name": "Scheidsrechter A",
  "initials": null,
  "isArchived": false
}
```

Competition assignment, priority and category eligibility belong to CompetitionReferee, not Referee. Contact fields are omitted for now; add them only if a concrete requirement arises. Required fields above describe the complete JSON representation; create/update request shapes and generated/defaulted values remain a separate API-contract decision.

Name/description/initial length values above follow PHP declarations as requested. All string IDs/references are 1–128 characters without whitespace. Human-readable text is trimmed before validation and lengths count Unicode code points; optional empty text must be represented by null, not an empty string. See [validation limits](Sport-definition#validation-limits-php-reference-and-review-findings) for agreed semantics and remaining legacy name/initial-pattern questions.

### Association hierarchy and reusable resources

- An association may have a parent and/or child associations. A root has no parent; a leaf has no children.
- **Confirmed constraint:** every parent/child relation must be within the same consumer application scope. Reject cross-consumer hierarchy links, self-parenting and cycles; validate the constraint when creating or changing a relation.
- One consumer can have many associations. The hierarchy does not replace the application's responsibility for enforcing its own user/tenant usage boundaries.
- **Agreed ownership:** each Association has exactly one `consumerId` and at most one `parentId`. A parent and child must have equal `consumerId` values. Validate this invariant on changes to either ownership or parent references, including existing children; access by two consumers is not ownership.
- `Association` → `Referee` and `Association` → `FieldVenue`: reusable association resources, separate from competition assignments.
- **Confirmed:** CompetitionReferee and CompetitionField remain domain entities. The association assigns its reusable referees and field venues to a particular competition through these entities; a reusable resource can have separate assignments in multiple competitions.
- Parent/child relations do not automatically grant access to or inherit referees, venues, leagues or seasons. Any ancestor/child resource-sharing policy needs an explicit definition; same-consumer membership alone does not establish resource eligibility.
- Reusable referee/venue references must satisfy the configured association access rules. Competition assignment and game validation continue to enforce competition ownership and category eligibility.

### Competitor invariant

A competition has exactly one competitor kind: either `TeamCompetitor` entries or `PersonCompetitor` entries, never a mixture. Both variants implement the shared `Competitor` contract; the specific participant reference is the variant-specific part.

Individual entry does not require individual play. In dynamic doubles formats (e.g. individual-entry padel king-of-the-court or a ladder-toernooi), PersonCompetitors form temporary game sides. Partners can be reassigned after each GameRound using performance and history without creating TeamCompetitors or changing the competition's competitor kind. Preserve actual side membership and individual result attribution for each historical game; see [dynamic partners and competition formats](Sport-definition#dynamic-partners-and-competition-formats).

The existing php-sports model is useful prior art: it defines a shared `Competitor` interface and a `TeamCompetitor` implementation with competition, start-location, presence and public/private-info behavior. Its current model does not define a `PersonCompetitor`; that is a required extension for ts-sports, not an existing PHP class.

### Competition relationships

- `Association` → `League` and `Association` → `Season`; each league and season belongs to exactly one association.
- A `Competition` combines a league and a season from the same association. Reject league/season combinations from different associations; an identical season label does not make two associations' seasons the same entity.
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
| `GameRound` (required concept; representation to be designed) | A numbered batch of games within a poule/structure scope; can be the boundary for performance/history-based reassignment. Distinct from a structural Round and not necessarily simultaneous games. |
| `Poule` | A group within a round |
| `Place` | A slot within a poule which a competitor can occupy |
| `QualifyGroup` / `QualifyRule` | How places qualify to next rounds |
| `Game` (schedule view) | A match as structure element: which places meet, in which poule/round. No details. |

Structure generation (e.g. 16 participants → 4 poules, incl. round-robin and cyclic schedules) is **calculation logic in ts-sports**, separate from these classes.

Competition-format policies also belong to this logic: king-of-the-court court movement, ladder movement and dynamic partner/opponent selection. They configure how subsequent games are generated, not a new SportVariant for every scheduling policy. Generated assignments and their game-round context are retained; standings and assignment calculations remain separate from the data classes.

**Scheduling boundary:** king-of-the-court plans assignments per GameRound using preceding results/history. Other formats can determine the complete schedule at the start of the structural Round when their scheduling inputs are known. This boundary belongs to the competition format; configuring courts/time slots up front is distinct from determining the actual assignments.

## Subdomain 3 — game details

| Entity | Description |
|---|---|
| `Game` (detail view) | The match itself, incl. start time and optional references to its competition's `CompetitionField` and `CompetitionReferee`; each reference must be allowed for the game's category (there is no separate planning concept) |
| `GamePlace` | Participation of a place in a game; identifies its opposing side for head-to-head variants, otherwise represents an independently classified entry. Temporary sides may group individual competitors; membership is preserved per game. |
| `Score` | Recorded game result data, possibly per phase/attempt (sets, periods); the Sport proposal requires typed measurements/statuses and distinguishes recorded results, game outcomes and cross-game standings. |
| `Period` / phases | Halves, sets, extra time, shoot-out |
| `Event` | Goals, cards, substitutions |
| `Statistic` | Statistics per player/team |
| `Lineup` | Lineups/formations |

## Calculated (logic, not stored)

| Concept | Description |
|---|---|
| `Standing`/ranking | Calculated dynamically from rules + poules + games, with configurable rules. Not stored; calculation logic lives in ts-sports, apart from the data classes. |
| Structure generation | Generates a structure from participant counts and settings; calculation logic lives in ts-sports, apart from the data classes. |
| Next game-round generation | Calculates partners, opponents and court/ladder assignments from configured competition-format policies, finalized performance and participation history. Actual generated game assignments are retained, not recalculated silently. |

## Persistence

Documents are stored per environment (see [Storage](Storage)). Aggregate boundaries (which entities form one document) are a design task — candidate: one aggregate per subdomain around `Competition`.
