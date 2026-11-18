# Domain model

The core entities, organised by the three subdomains. The ngx-sport / php-sports domain is supporting prior art, not a binding specification; subject to refinement during design. This page is an entity overview, not yet a complete definition of every entity. Detailed definitions are developed entity by entity, starting with the [Sport definition proposal](Sport-definition).

See the [Entity and property migration inventory](Entity-property-inventory) for the PHP/TypeScript property comparison, source names, deprecation evidence and provisional migration decisions. Review the inventory before implementing the new ts-sports classes; later each entity will link to its library definition, with OpenAPI derived after schema/serialization decisions.

## Subdomain table of contents

- [Subdomain 1 — organization](#subdomain-1--organization)
- [Subdomain 2 — structure](#subdomain-2--structure)
- [Subdomain 3 — game details](#subdomain-3--game-details)

## Design principles

- **Data classes separated from logic** — the object classes hold data and invariants; calculations (standings, structure generation) are separate logic modules in the ts-sports library. ts-sports-api consumes and exposes this functionality.
- **Must hold for all sports/games** — direct contests and performance comparison, team and individual entries, cyclic schedules (e.g. bridge/whist movements). The [Sport definition](Sport-definition) distinguishes `headToHead`, `performanceComparison` and `fieldContest` variants; this domain direction is agreed, while detailed schemas remain to be designed.
- **Association scope, not application tenancy** — a consumer application can use multiple Associations. The application tracks how each association is used and enforces its own user, tenant and usage boundaries; these are not defined by a one-consumer/one-association mapping. Association-scoped competition resources retain their owning association and must have consistent references.
- **Shared administrator-managed sport catalogue** — an authorized administrator adds sports and variants on request; competition configuration selects existing variants. Sports/variants are not association-owned. Catalogue administration is distinct from competition management.

## Subdomain 1 — organization

| Entity | Description |
|---|---|
| `Sport` | A shared administrator-managed activity definition. Agreed base JSON properties: `id`, `name`, nullable `description`, `isArchived`. No association ownership or fixed interaction mode or team flag; scoring configuration placement remains open. See the [Sport definition](Sport-definition). |
| `SportVariant` | An administrator-managed reusable format of one sport, including interaction mode, participation composition and the standing criteria it supports. It may also define default standing orders. |
| `Association` | Governing organisation and organizational scope for leagues, seasons and referees. Can have a parent and/or children, with hierarchy relations restricted to the same consumer. A consumer application can use multiple associations and manages its own usage boundaries; an association is not inherently an application tenant. |
| `Referee` | An association-specific referee role referencing a Person, distinct from its assignment to a particular competition. |
| `FieldVenue` | A reusable Consumer-owned location, with a name, optional short name/description, optional WGS84 coordinates and allowed sports. Distinct from its competition-specific room/pitch/court assignment; see agreed properties below. |
| `League` | A named recurring competition series within one association. Defines one or more Sports; changing the set of sports requires a new League. Each Competition selects variants of those sports. |
| `Season` | A period (e.g. 2026/2027) belonging to exactly one Association; leagues within that association may use it for their competitions. |
| `Competition` | League + season: the thing that is actually played. Selects sport variants through `CompetitionSport`, owns its competitors and referee assignments, and configures fields through those sport configurations. |
| `Competitor` | Shared contract for a person or team entry in exactly one competition, with presence and public/private information. A Person or Team can have at most one entry in that Competition. Name is derived; starting placement belongs to the competition structure, not the Competitor. |
| `TeamCompetitor` | A competition entry that refers to a team. |
| `PersonCompetitor` | A competition entry that refers to a person. |
| `Team` / `Person` | The underlying participant referenced by its corresponding competitor variant. Team belongs to one Association; Person belongs to one Consumer and may be reused across that Consumer's Associations. |
| `PlayerPeriod` | A person's player or coach role in a Team during a period, with required start and end dates. A Team may have multiple PlayerPeriods; each refers to one Person. |
| `CompetitionReferee` | A competition's assignment of one of its Association's Referees. A Referee has at most one assignment per Competition. Assignments contain competition-wide priority, sport-variant applicability and category eligibility; a Game may reference multiple assignments rather than the reusable referee record directly. |
| `CompetitionSport` | A competition's selection of exactly one SportVariant. A Competition may have multiple CompetitionSports. Its agreed base properties are listed below; additional per-competition rules are still under review. |
| `CompetitionField` | A competition's assignment of one Consumer-owned FieldVenue under exactly one `CompetitionSport`, and therefore exactly one selected SportVariant within that competition. One CompetitionSport can have multiple CompetitionFields; a FieldVenue can have multiple assignments, including multiple concrete playing areas for the same SportVariant. Holds competition-specific priority and category eligibility; games reference this assignment, not the reusable venue directly. |
| `PlacePerformanceAdjustment` | An optional configured adjustment to a Place's calculated performance, scoped to one `CompetitionSport`. It is configuration for calculation, not a game result or a stored Standing. |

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

Children are queried through their `parentId`; do not store a duplicate `childrenIds` collection. Leagues, seasons and referees reference their Association through `associationId`. FieldVenue is Consumer-owned and references `consumerId` directly. JSON contains identifiers, not circular object references.

An archived Association cannot receive new Leagues, Seasons, Referees or Competitions. Existing competitions and their active assignments continue to work and existing data is retained. Archiving does not cascade between parent and child Associations; each has its own status.

### Referee — agreed JSON properties

An association-specific referee role for a Person, reusable across that association's competitions.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `associationId` | string | Yes | No | 1 / 128; no whitespace | Reference to the owning Association. |
| `personId` | string | Yes | No | 1 / 128; no whitespace | Required reference to the Person holding this referee role. |
| `initials` | string or null | Yes | Yes | Non-null: 1 / 3 | Unicode letters and numbers only; no periods/spaces after trimming. Null when absent. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; archiving preserves existing references. |

```json
{
  "id": "referee-123",
  "associationId": "association-padelclub",
  "personId": "person-456",
  "initials": null,
  "isArchived": false
}
```

The referee's name is derived from Person; Referee does not duplicate name fields. A person can be both a player and a referee. Archiving this association role preserves its history without archiving the Person or the person's player participation.

An archived Referee cannot receive a new CompetitionReferee assignment, including in an existing Competition, and an archived assignment cannot be reactivated until the Referee is reactivated. Existing active CompetitionReferee assignments remain active and eligible for new Games in their Competition. To stop using the Referee in an existing Competition, archive its CompetitionReferee separately; existing Game references are retained and the assignment priority lifecycle applies.

Competition assignment, priority and category eligibility belong to CompetitionReferee, not Referee. Contact fields are omitted for now; add them only if a concrete requirement arises. Required fields above describe the complete JSON representation; create/update request shapes and generated/defaulted values remain a separate API-contract decision.

**Confirmed assignment rule:** a CompetitionReferee can only assign a Referee whose `associationId` matches the Association of the Competition's League and Season. Parent/child relationships do not override this rule. The agreed properties and rules are detailed in the CompetitionReferee section below.

Initial length values above follow PHP declarations as requested. All string IDs/references are 1–128 characters without whitespace. Human-readable text is trimmed before validation and lengths count Unicode code points; optional empty text must be represented by null, not an empty string. See [validation limits](Sport-definition#validation-limits-php-reference-and-review-findings) for the agreed text and numeric semantics.

### CompetitionReferee — agreed JSON properties

CompetitionReferee assigns one Association-owned Referee to one Competition. The Referee must belong to the same Association as the Competition's League and Season. The assignment may apply to all or a selected subset of that Competition's SportVariants and categories.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `competitionId` | string | Yes | No | 1 / 128; no whitespace | Owning Competition. |
| `refereeId` | string | Yes | No | 1 / 128; no whitespace | Assigned Referee; must belong to the Competition's Association. |
| `competitionSportIds` | array of strings | Yes | No | 0 / no fixed maximum | Sport selections this assignment may serve. An empty array means all CompetitionSports. Each ID must identify a CompetitionSport in this Competition; IDs must be unique. |
| `priority` | integer | Yes | No | Active: 1 / number of active assigned referees; archived: 0 | Competition-wide priority level; 1 is highest. Multiple active referees may share a level; ties are handled randomly. Active levels must be consecutive starting at 1, with no gaps. |
| `categoryIds` | array of strings | Yes | No | 0 / no fixed maximum | Categories this assignment may serve. An empty array means all Competition categories. Each ID must identify a category in this Competition. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves historical references when archived. |

Within a Competition, each Referee may have at most one CompetitionReferee assignment. Update or reactivate that assignment to change its priority or applicability; do not create a duplicate assignment for the same Referee.

`competitionSportIds` and `categoryIds` are independent filters: the assignment is eligible for every combination of an allowed CompetitionSport and an allowed Category. An empty list means all values in that dimension. The model does not express specific sport-category pairs.

`priority` describes preference across active CompetitionReferee assignments in the Competition, regardless of their `competitionSportIds` and `categoryIds`. If there are `N` active assigned referees, each active priority is between 1 and `N`; duplicate levels are allowed, and the set of used active levels must be gap-free from 1 through its highest level. Assignment to a Game requires eligibility for its CompetitionSport and category.

### FieldVenue — agreed JSON properties

A reusable location belonging directly to one Consumer, not to an Association. This allows multiple Associations under the same Consumer to use the location. The location is not the playing area itself: a room, pitch or court is a `CompetitionField`.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `consumerId` | string | Yes | No | 1 / 128; no whitespace | Owning Consumer; must match the Consumer that owns the Competition's Association. |
| `name` | string | Yes | No | 1 / 60 | Human-readable location name. |
| `shortName` | string or null | Yes | Yes | Non-null: 1 / 3 | Short display label, e.g. P1; null when absent. |
| `description` | string or null | Yes | Yes | Non-null: 1 / 500 | Explanation; null when absent. |
| `coordinates` | object or null | Yes | Yes | Coordinate bounds below | WGS84 position; null when absent. |
| `sportIds` | array of strings | Yes | No | 0 / no fixed maximum | Sports usable at this location. An empty list means all sports. IDs must be unique. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves existing references when archived. |

Human-readable text is trimmed and lengths count Unicode code points; empty/whitespace-only optional strings must instead be null. The short-name character pattern is not restricted to Referee initials; only its text/length constraints are agreed.

When coordinates is non-null, both fields are required, non-null, finite JSON numbers:

| Property | JSON type | Minimum | Maximum |
|---|---|---|---|
| `latitude` | number | -90 | 90 |
| `longitude` | number | -180 | 180 |

No altitude or fixed rounding is required. Explicit field names avoid latitude/longitude ordering ambiguity.

```json
{
  "id": "venue-court-1",
  "consumerId": "consumer-fctoernooi",
  "name": "Sportpark Noord",
  "shortName": "SN",
  "description": null,
  "coordinates": {
    "latitude": 52.5168,
    "longitude": 6.083
  },
  "sportIds": [],
  "isArchived": false
}
```

Its `sportIds` are Sport IDs, not SportVariant IDs; an empty list means the location is available for all sports.

Its CompetitionField assignment references exactly one `competitionSportId`; that CompetitionSport identifies the selected variant and owning competition. The FieldVenue's `consumerId` must match the Consumer that owns the Competition's Association. The selected variant's Sport must be allowed by the FieldVenue's `sportIds`, unless the list is empty. Games use a CompetitionField matching their CompetitionSport and category eligibility; see the CompetitionField properties below.

When changing `sportIds`, reject the change if any active CompetitionField at the FieldVenue would use a Sport no longer allowed; adjust or archive the affected assignment first. Historical and archived assignments remain intact. Reactivating an assignment requires its Sport to be allowed by the then-current `sportIds`.

An archived FieldVenue cannot receive a new CompetitionField assignment, including in an existing Competition, and an archived assignment cannot be reactivated until the FieldVenue is reactivated. Existing active CompetitionFields at that location remain active and eligible for new Games in their Competition. To stop using a field in an existing Competition, archive its CompetitionField separately; existing Game references are retained and the assignment priority lifecycle applies.

FieldVenue represents the location, not the capacity unit. Within a Competition, scheduling capacity and overlap concern the concrete CompetitionField (room, pitch or court), not the shared location as a whole. A shared FieldVenue can also help review use across Competitions, but it does not identify which physical playing area is used; simultaneous Games at the same venue do not necessarily conflict. No venue-level overview is required now; such facilities can be considered later if needed.

### CompetitionField — agreed JSON properties

A CompetitionField identifies one concrete room, pitch or court at a reusable FieldVenue, for exactly one selected SportVariant in a Competition. Within that Competition each CompetitionField represents a distinct physical playing area; the same physical area is not represented by separate CompetitionFields for different SportVariants. No separate reusable Field entity or cross-Competition identification of the same physical field is required. `name` is the normal display name; `shortName` is an optional compact label. A Consumer may require short names through its own input rules, but they are not required by the shared domain contract.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `competitionSportId` | string | Yes | No | 1 / 128; no whitespace | Owning CompetitionSport; determines the Competition, SportVariant and Sport. |
| `fieldVenueId` | string | Yes | No | 1 / 128; no whitespace | Consumer-owned FieldVenue for the location. |
| `name` | string | Yes | No | 1 / 60 | Human-readable name of this concrete playing area, such as Court 1 or Hall A. Must be unique across all CompetitionFields in the Competition. |
| `shortName` | string or null | Yes | Yes | Non-null: 1 / 3 | Optional compact label; null when absent. A Consumer may enforce it in its own application. Non-null values must be unique across all CompetitionFields in the Competition. |
| `priority` | integer | Yes | No | Active: 1 / number of active fields under the CompetitionSport; archived: 0 | Preference level; 1 is highest. Multiple active fields may share a level; ties are handled randomly. Active levels must be consecutive starting at 1, with no gaps. |
| `categoryIds` | array of strings | Yes | No | 0 / no fixed maximum | Categories this assignment may serve. An empty array means all Competition categories. Each ID must identify a category in this Competition; IDs must be unique. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves historical references when archived. |

`CompetitionField.priority` is scoped to its CompetitionSport: duplicate levels are allowed, and the set of used active levels must be gap-free from 1 through its highest level. A FieldVenue may be assigned more than once for the same CompetitionSport, representing multiple concrete playing areas at the same location.

For both CompetitionField and CompetitionReferee, archiving sets `priority` to `0`. Archived assignments do not count toward the active priority range. When a level becomes unused, renumber the remaining active levels to remove gaps while preserving their relative order and ties. On reactivation, assign the lowest active priority: one greater than the current highest active level, or `1` when there are no active assignments.

Assignment validation requires that the CompetitionSport and FieldVenue belong to the same Consumer, and that the SportVariant's Sport is allowed by `FieldVenue.sportIds` unless the list is empty. The concrete field is scoped to exactly one CompetitionSport; it is not directly shared between sport variants. Assignment to a Game requires category eligibility.

The effect of changing CompetitionReferee or CompetitionField eligibility filters on already planned Games remains open for the later planning and Game walkthrough. Planning may be performed for a full round, part of a round or manually.

This Competition-wide uniqueness scope carries forward the legacy API's field-name availability rule.

### League — agreed JSON properties

A named competition series within one Association; a Competition is its edition in a Season. This also supports multi-sport formats such as combined events and traditional Dutch games (oud-Hollandse spelen).

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `associationId` | string | Yes | No | 1 / 128; no whitespace | Owning Association. |
| `name` | string | Yes | No | 3 / 60 | Series name; PHP League length limits. |
| `shortName` | string or null | Yes | Yes | Non-null: 1 / 7 | Short display name; PHP abbreviation length limit, renamed consistently. |
| `sportIds` | array of strings | Yes | No | At least 1 unique ID; no fixed business maximum | Each ID is 1–128 without whitespace and references a catalogue Sport, not SportVariant. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves existing editions and prevents new Competition editions when archived. |

```json
{
  "id": "league-clubavond",
  "associationId": "association-padelclub",
  "name": "Vrijdagavondcompetitie",
  "shortName": "Vrijdag",
  "sportIds": ["sport-padel"],
  "isArchived": false
}
```

Business rules:

- Exactly one owning Association. No `seasonId`: the same League can have editions in multiple Seasons through Competition.
- Trim human-readable text and count Unicode code points; reject empty/whitespace-only strings and use null for an absent shortName.
- League fixes the set of sports, not their variants. Competition selects SportVariants through CompetitionSport, with at least one selected variant for each League sport and no variants from sports outside that set.
- A different set of sports (including adding or removing a sport) means creating another League, not changing the sports of the existing series or one of its Competition editions. Array ordering does not change set membership.
- Do not add a `sportVariantIds` property to League. Variant selection remains competition-specific; additional variant-continuity restrictions have not been agreed.
- Do not store a duplicate competitions collection; Competition references its League.
- Complete JSON requirements are distinct from create/update request shapes, which remain to be designed.

### Season — agreed JSON properties

A calendar period belonging to exactly one Association, reusable across that association's leagues through their Competition editions.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `associationId` | string | Yes | No | 1 / 128; no whitespace | Owning Association. |
| `name` | string | Yes | No | 2 / 60 | Season name; trimmed and counted in Unicode code points. |
| `startDate` | string, YYYY-MM-DD | Yes | No | Valid calendar date; year 0001–9999 | Inclusive first day. |
| `endDate` | string, YYYY-MM-DD | Yes | No | Valid calendar date; year 0001–9999; at least startDate | Inclusive last day. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves existing editions and prevents new Competition editions when archived. |

```json
{
  "id": "season-spring-2027",
  "associationId": "association-padelclub",
  "name": "Voorjaarsseizoen 2027",
  "startDate": "2027-01-01",
  "endDate": "2027-06-30",
  "isArchived": false
}
```

Business rules:

- Start and end are inclusive calendar dates, without time-of-day or timezone. A one-day season is allowed; no separate minimum or maximum duration is imposed.
- A Competition's League and Season must belong to the same Association.
- Every Game start time in a Competition must fall within the Season's inclusive start and end dates. For this check, use the calendar date represented by the Game timestamp in its own explicit timezone offset.
- No duplicate competitions collection; Competition references its Season.
- Names cannot be empty or whitespace-only. The agreed 2–60 limit intentionally expands PHP's 2–9 to support descriptive season names.
- Complete JSON requirements are distinct from create/update request shapes, which remain to be designed.

### Competition — property walkthrough

A Competition is an edition of a League in a Season. Its `startDateTime` is the start time of its first planned Game and is maintained from the schedule.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `leagueId` | string | Yes | No | 1 / 128; no whitespace | League reference. |
| `seasonId` | string | Yes | No | 1 / 128; no whitespace | Season reference. |
| `competitorKind` | string enum | Yes | No | `person` or `team` | All competitor entries in the competition have this kind. |
| `startDateTime` | string or null | Yes | Yes | Valid date-time with timezone when non-null | Start time of the earliest planned Game; null when there is no planning. The API keeps it synchronized with the schedule. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false. |

```json
{
  "id": "competition-clubavond-2027",
  "leagueId": "league-clubavond",
  "seasonId": "season-spring-2027",
  "competitorKind": "person",
  "startDateTime": null,
  "isArchived": false
}
```

- League and Season belong to the same Association. The competition's display name is derived from League and Season, rather than duplicated in the competition record.
- CompetitionSport records belong to the competition; each selects a SportVariant and contains its competition-specific configuration. The selected variants are obtained via those records, not stored a second time as a `sportVariantIds` list on Competition. API responses may later provide a derived or nested representation; transport shape does not decide persistence.
- The League's sports must all be represented by the competition's selected variants, with no variants of other sports. All competitors have the competition's one kind.
- No general 3–40 competitor limit is adopted from PHP. Additional game and sport-rule restrictions remain applicable.
- The API keeps `Competition.startDateTime` equal to the earliest scheduled Game start time, including scheduled Games that are later cancelled. Recalculate it when scheduled Games or their start times change or are removed; when no Game start is scheduled, it is null.
- An archived Competition and its participants, assignments, Games and results remain accessible. While archived, no new participants, assignments or Games may be added and no new schedules generated. Archiving does not automatically delete or cancel existing Games. Reactivation makes the Competition editable again under the applicable rules. Permitted changes to existing Games and results, including corrections, remain to be designed with Game and authorization.
- A `Competition.startDateTime` value must use the same time-zone-aware date-time format as Game start times. Game start times must fall within the Season's inclusive dates, comparing the calendar date represented in each timestamp's explicit offset.
- Complete JSON versus create/update request shapes also remain separate API-contract decisions.

### CompetitionSport — agreed base JSON properties

A CompetitionSport represents the selection of one SportVariant in one Competition. The name stays `CompetitionSport`; the `sportVariantId` property makes its selected format explicit.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `competitionId` | string | Yes | No | 1 / 128; no whitespace | Owning Competition. |
| `sportVariantId` | string | Yes | No | 1 / 128; no whitespace | The one selected catalogue SportVariant. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; archived selections are not used for new game assignments but remain referenced by history. |

```json
{
  "id": "competition-sport-padel",
  "competitionId": "competition-clubavond-2027",
  "sportVariantId": "variant-padel-individual-doubles",
  "isArchived": false
}
```

- Every CompetitionSport refers to exactly one Competition and one SportVariant. No separate `sportId`; that is derived from the SportVariant.
- A Competition may select a given SportVariant at most once. Enforce uniqueness of the (`competitionId`, `sportVariantId`) pair; different variants of the same Sport may still both be selected.
- The SportVariant's Sport must be in the Competition's League `sportIds`. Every League sport must be represented by at least one active CompetitionSport; no other sport may be selected.
- This coverage is required at Competition creation: create the Competition and its initial selections as one atomic operation. API request shapes remain to be designed.
- An active selection cannot be removed or archived if doing so would leave its League sport without an active CompetitionSport. Add a replacement first or replace it atomically, ensuring the resulting Competition still covers every League sport; preserve historical references when archiving the old selection.
- A Competition may select multiple variants of one League sport or variants of different sports in that League.
- These are base selection properties only. Do not duplicate variant IDs on Competition. Field assignments, scheduling policy and other sport-specific competition settings remain separate entities/configuration and are reviewed separately.
- The selected `SportVariant` defines supported standing criterion capabilities and may provide default criterion configuration. Each `CompetitionSport` stores a complete, required effective standing configuration: initialize it from the selected variant's defaults when available; otherwise the consumer must provide the required configuration. Consumers may customize the copied values per CompetitionSport.
- The SportVariant-to-criterion relationship is explicit on `SportVariant`, through its `standingCriteria` list of supported criterion keys. A criterion not listed there is not valid for a CompetitionSport selecting that variant. Not every criterion is available to every variant; capabilities depend on the variant's result, outcome and interaction rules.
- Optional variant defaults provide initial within-Group and across-Groups criterion orders, and may reference only keys in `standingCriteria`. The CompetitionSport stores the effective configuration, which may be customized independently.
- A `SportVariant` may allow final tie-resolution methods such as `drawLots` or `sportsmanshipPoints` and may provide a default. A `CompetitionSport` must store one effective method, initialized from the variant default or supplied by the consumer. One method applies both within and across Groups. If `sportsmanshipPoints` still leaves a tie, resolve it by `drawLots`.
- `StageTransition.comparisonOverride` may only reorder criteria available in the effective CompetitionSport standing configuration; it does not add unsupported criteria or change their calculation, direction or units.
- The exact standing configuration schema and the effect of changes on historical standings remain open; see [Sport definition](Sport-definition#results-game-outcomes-and-standings).
- All four properties are required in complete JSON; none is nullable. Request shapes and generated/defaulted values belong to the later API contract.
- SportVariant rule definitions are immutable after their first use by a CompetitionSport. To change used rules, an administrator creates a new variant with a new ID and archives the old one. Name and description remain editable, including for corrections; existing CompetitionSports continue to reference the old variant. No revision property or rule snapshot is currently required.

### Association hierarchy and reusable resources

- Consumer is an external application/ownership boundary, not a domain entity in this model. `consumerId` is a stable opaque reference; consumer authentication, registration and ID mapping remain outside the sports domain library.
- An association may have a parent and/or child associations. A root has no parent; a leaf has no children.
- **Confirmed constraint:** every parent/child relation must be within the same consumer application scope. Reject cross-consumer hierarchy links, self-parenting and cycles; validate the constraint when creating or changing a relation.
- One consumer can have many associations. The hierarchy does not replace the application's responsibility for enforcing its own user/tenant usage boundaries.
- **Agreed ownership:** each Association has exactly one `consumerId` and at most one `parentId`. A parent and child must have equal `consumerId` values. Validate this invariant on changes to either ownership or parent references, including existing children; access by two consumers is not ownership.
- `Association` → `Referee`: reusable association resource, separate from competition assignments.
- `Consumer` → `Person`: reusable consumer-owned identity record, available to that Consumer's Associations.
- `Consumer` → `FieldVenue`: reusable consumer-owned location; it can be used by competitions belonging to any Association of the same Consumer.
- **Confirmed:** CompetitionReferee and CompetitionField remain domain entities. A Competition assigns its association's reusable referees and Consumer's FieldVenues through these entities; a reusable resource can have separate assignments in multiple competitions.
- **Confirmed:** an empty `categoryIds` on either assignment means the resource is eligible for all categories; it does not mean zero eligibility. A non-empty list identifies categories in that Competition.
- CompetitionReferee priority is a competition-wide preference level: among active assignments 1 is highest, ties are random, duplicate levels are allowed, and used levels must be consecutive starting at 1. Archived assignments have priority 0.
- `CompetitionReferee.competitionSportIds` limits an assignment to selected CompetitionSports; an empty array means all. A Game may reference multiple eligible CompetitionReferees.
- FieldVenue is a location; the specific room, pitch or court is represented by CompetitionField. FieldVenue has `sportIds`; an empty list allows all sports.
- **Confirmed:** FieldVenue is owned directly by a Consumer, not by an Association. Its `consumerId` must match the Consumer that owns the Competition's Association when the venue is assigned to that Competition.
- Parent/child relations do not automatically grant access to or inherit referees, leagues or seasons. A CompetitionReferee's referee must belong to the Competition's own Association. A FieldVenue is shared within its Consumer scope and may be used by a Competition only when the Consumer IDs match.
- Competition assignment and game validation continue to enforce competition ownership, Consumer scope, sport compatibility and category eligibility.

### Competitor — agreed JSON properties

A Competitor is a Person or Team entry in exactly one Competition. The same person or team may have separate entries in different competitions.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable entry identity. |
| `competitionId` | string | Yes | No | 1 / 128; no whitespace | Owning Competition. |
| `kind` | string enum | Yes | No | `person` or `team` | Must match Competition.competitorKind. |
| `isPresent` | boolean | Yes | No | false or true | Presence, default false. |
| `publicInfo` | string or null | Yes | Yes | Non-null: 1 / 200 | Optional public information. |
| `privateInfo` | string or null | Yes | Yes | Non-null: 1 / 200 | Optional private information. |

Each variant additionally requires one participant reference:

| Variant | Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum |
|---|---|---|---|---|---|
| PersonCompetitor | `personId` | string | Yes | No | 1 / 128; no whitespace |
| TeamCompetitor | `teamId` | string | Yes | No | 1 / 128; no whitespace |

```json
{
  "id": "competitor-123",
  "competitionId": "competition-clubavond-2027",
  "kind": "person",
  "personId": "person-456",
  "isPresent": false,
  "publicInfo": null,
  "privateInfo": null
}
```

- A PersonCompetitor has `personId` and no `teamId`; a TeamCompetitor has `teamId` and no `personId`. Name is derived from the referenced participant.
- Trim information text and count Unicode code points; use null rather than empty/whitespace-only text. The 200-character maximum follows PHP.
- `privateInfo` must never be exposed in public API views. The table describes the complete domain representation; public representations omit it, and authorization/serialization rules for private data and create/update requests remain to be designed.
- A competitor can be created before placement. Initial and subsequent placement are represented by the competition structure (Category/Poule/Place), not by a `startLocation` property on Competitor. Do not copy the legacy category/poule/place numbers onto Competitor.

### Team — agreed JSON properties

A reusable team belonging to one Association. It participates in competitions through separate TeamCompetitor entries.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `associationId` | string | Yes | No | 1 / 128; no whitespace | Owning Association. |
| `name` | string | Yes | No | 2 / 30 | Team name; PHP length limits. |
| `shortName` | string or null | Yes | Yes | Non-null: 1 / 3 | Short display name; PHP abbreviation length limit. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves historical references and prevents new participation when archived. |

```json
{
  "id": "team-padel-1",
  "associationId": "association-padelclub",
  "name": "Padelteam Zwolle",
  "shortName": "PZ",
  "isArchived": false
}
```

- Trim human-readable text and count Unicode code points; use null for an absent shortName.
- A Team may participate in multiple competitions through separate TeamCompetitors. Temporary doubles sides made from individual competitors are game sides, not persistent Teams.
- Archiving a Team prevents new competition entries and new PlayerPeriods, but existing TeamCompetitors remain usable in their Competitions and existing PlayerPeriods are not automatically ended. Stopping an existing participation is a separate action.
- `countryCode` is not included for now; revisit if needed for country teams.
- **Team membership:** a Team can have multiple PlayerPeriods, each referring to one Person and recording a required role, start date and end date. Periods preserve team-membership history. Overlap is permitted, including for the same Person and Team; any overlap restrictions are the Consumer's responsibility. Nested-versus-separate response representation remains to be reviewed.
- Required fields above describe the complete JSON representation; create/update request shapes remain to be designed.

### Person — agreed JSON properties

A Consumer-owned person who can participate individually through PersonCompetitor or be linked to a Team through PlayerPeriod. The same Person may be reused across Associations belonging to that Consumer, but is not shared across Consumers.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `consumerId` | string | Yes | No | 1 / 128; no whitespace | Owning Consumer; references to the Person must stay within this Consumer scope. |
| `firstName` | string | Yes | No | 1 / 50 | First name. |
| `nameInsertion` | string or null | Yes | Yes | Non-null: 1 / 10 | Optional name insertion; null when absent. |
| `lastName` | string | Yes | No | 1 / 50 | Last name. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; preserves existing references. |

```json
{
  "id": "person-456",
  "consumerId": "consumer-fctoernooi",
  "firstName": "Sam",
  "nameInsertion": "van",
  "lastName": "Dijk",
  "isArchived": false
}
```

- Trim human-readable text and count Unicode code points; optional empty/whitespace-only text must be null. Name lengths retain PHP maxima, but the minimum for first and last names is intentionally reduced from 2 to 1.
- Derive the full name instead of storing a second `name` property.
- `dateOfBirth` is not part of the target Person entity or its JSON representation, despite being present in the legacy PHP Person.
- A Person may be referenced by Teams, PersonCompetitors and Referees only within the owning Consumer's scope. A PlayerPeriod's Person must have the same `consumerId` as the Association that owns its Team; a PersonCompetitor's Person must match the Consumer of the Competition's Association.
- An archived Person is not used for new participations or roles, including new PersonCompetitors, Referees or PlayerPeriods. Existing participations, PlayerPeriods and Referee roles are retained and are not automatically stopped or archived; an existing active participation or referee assignment can continue until stopped separately. Archiving is not deletion of personal data; deletion remains to be designed separately.
- PlayerPeriods link people to teams; PersonCompetitor represents individual competition entry. Complete JSON versus create/update request shapes remains a separate API-contract decision.

### PlayerPeriod — agreed JSON properties

A period during which a Person has a player or coach role in a Team.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `teamId` | string | Yes | No | 1 / 128; no whitespace | Team reference. |
| `personId` | string | Yes | No | 1 / 128; no whitespace | Person reference. |
| `role` | string enum | Yes | No | `player` or `coach` | Role of the Person in this Team during the period. |
| `startDate` | string, YYYY-MM-DD | Yes | No | Valid calendar date; year 0001–9999 | Inclusive first day. |
| `endDate` | string, YYYY-MM-DD | Yes | No | Valid calendar date; year 0001–9999; at least startDate | Inclusive last day. |
| `position` | string or null | Yes | Yes | 0 / 25; non-null values are 1–25 | Optional free-text position/role for this team-membership period; null when absent. |

```json
{
  "id": "player-period-123",
  "teamId": "team-padel-1",
  "personId": "person-456",
  "role": "player",
  "startDate": "2026-08-01",
  "endDate": "2027-07-31",
  "position": null
}
```

Business rules:

- Each PlayerPeriod links one Team and one Person and has a required role, start date and end date, preserving team-membership history.
- Dates are inclusive; a one-day period is allowed. No timezone or time-of-day is stored.
- PlayerPeriods may overlap, including periods for the same Person and Team. Any restrictions on overlap are enforced by the Consumer, not the shared domain.
- A team change uses a new PlayerPeriod; retain the earlier period. No `isArchived` property; the end date determines when membership ends.
- `position` is free text, not a sport-specific enum; trim it and count Unicode code points. An absent value is null, not an empty string. No shirt-number property is included.
- Complete JSON versus create/update request shapes and nested-versus-separate responses remain separate API-contract decisions.

### Competitor invariant

A competition has exactly one competitor kind: either `TeamCompetitor` entries or `PersonCompetitor` entries, never a mixture. Both variants implement the shared `Competitor` contract; the specific participant reference is the variant-specific part. Within one Competition, a Person or Team may have at most one corresponding Competitor entry.

A TeamCompetitor may reference a Team from a different Association than the Competition, provided both Associations belong to the same Consumer. Cross-Consumer team participation is not allowed.

Individual entry does not require individual play. In dynamic doubles formats (e.g. individual-entry padel king-of-the-court or a ladder-toernooi), PersonCompetitors form temporary game sides. Partners can be reassigned after each GameRound using performance and history without creating TeamCompetitors or changing the competition's competitor kind. Preserve actual side membership and individual result attribution for each historical game; see [dynamic partners and competition formats](Sport-definition#dynamic-partners-and-competition-formats).

The existing php-sports model is useful prior art: it defines a shared `Competitor` interface and a `TeamCompetitor` implementation with competition, start-location, presence and public/private-info behavior. Its current model does not define a `PersonCompetitor`; that is a required extension for ts-sports, not an existing PHP class.

### Competition relationships

- `Association` → `League` and `Association` → `Season`; each league and season belongs to exactly one association.
- A `Competition` combines a league and a season from the same association. Reject league/season combinations from different associations; an identical season label does not make two associations' seasons the same entity.
- `Competition` → `CompetitionReferee` (competition-scoped assignments with sport-variant applicability).
- `Competition` → `CompetitionReferee`, and `Competition` → `CompetitionSport` → `CompetitionField`; the same competition resources may be shared across multiple categories.
- **Confirmed rule for ts-sports:** each `CompetitionField` and `CompetitionReferee` records which categories it is allowed to serve; game assignment must respect that category eligibility.
- `Competition` → one homogeneous collection of `Competitor` entries, all of the same subtype.
- Games may reference multiple `CompetitionReferee` assignments and at most one `CompetitionField`; each reference must belong to the same competition and satisfy applicable SportVariant/category eligibility.

This category-eligibility rule is a ts-sports requirement. The inspected php-sports `CompetitionField` and `CompetitionReferee` classes do not currently model category eligibility.

## Subdomain 2 — structure

**Functional scope:** describe how a Competition's participants are divided into categories and groups, occupy places, and progress through its stages. This domain works within a Competition; it does not own the Competition, its Competitors, SportVariants, or game results.

| Entity | Description |
|---|---|
| `Category` | A competition subdivision (e.g. age group) and owner of its own participant progression. Every Category has its own path through its stages; paths may happen to have the same shape but are not required to share stages or progress in lockstep. Multiple categories may use the same competition fields and referees, subject to each resource's category eligibility. |
| `CompetitionStructure` (conceptual term; not a persisted entity for now) | The overall participant grouping and progression within a Competition. The Competition owns its Categories directly; this term does not add a separate identity or lifecycle. Revisit persistence if the structure later needs its own lifecycle, versioning or generation settings. |
| `Stage` (working term; legacy `RoundNumber`) | An ordered step in one Category's progression. A Stage belongs to exactly one Category and contains that step's groups. |
| `StageTransition` | A directed progression from one Stage to a later Stage in the same Category. A Stage may have transitions to multiple later Stages, and a Stage may receive transitions from multiple earlier Stages, supporting branching and merging paths. A transition contains QualificationRules, optionally scopes to one `CompetitionSport` (null means all sports in the Competition), and may override the default comparison/tie-break order. |
| `StructureCell` (legacy concept; not an agreed entity) | In PHP/ngx this represents the crossing of one Category and one shared round number. With each Category owning its own stages, there is no shared round-number axis to model; do not persist a separate StructureCell unless a concrete requirement emerges. |
| `Round` (legacy term; not used as a distinct concept for now) | Avoid this term in the target model because it is ambiguous with `Stage` and `GameRound`. A legacy branching/grouping arrangement should be represented by Stages, Groups and explicit StageTransitions as appropriate. |
| `GameRound` (concept; representation to be designed) | A batch of games within a competition format, potentially used as the boundary for performance/history-based reassignment. Distinct from a structural stage and not necessarily simultaneous. Its planning behavior is for the later planning/Game discussion. |
| `Group` (legacy `Poule`) | A grouping of Places within one Stage. The general term supports different competition structures, not only traditional poules. |
| `Place` | A participant slot within a group; it is not the Competitor identity itself. A place may be unassigned before participants are placed into the structure, and may reference its assigned `Competitor` through an optional `competitorId`. |
| `QualificationRule` (target term; legacy `QualifyGroup` / `QualifyRule`) | A StageTransition's rule for selecting a Competitor from a fixed source Place, by calculated rank from one or more Groups, or by a source Game outcome (winner/loser), then assigning it to one target Place. |
| `QualificationDecision` (working name; final name open) | The separately persisted current result of applying a QualificationRule, including the selected Competitor and enough tie-resolution information to preserve a lot-determined outcome. Keep only the current decision; historical decisions are not retained in this object. |
| `Game` | The actual game associated with participants/places in the structure. Planning linkage and the canonical Game representation are for the later planning/Game discussion; this is not a second Game entity. |

### Category — agreed JSON properties

A competition subdivision that owns its independent structure path. Its starting participants are placed into `Place` slots in its first Stage through the Place's optional `competitorId`; Category does not store a separate competitor list or start-location field. The same Competitor may be referenced by Places in later Stages as qualification advances.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `competitionId` | string | Yes | No | 1 / 128; no whitespace | Owning Competition. |
| `name` | string | Yes | No | 1 / 15 | Category name; trim text and reject whitespace-only values. Maximum follows the legacy PHP Category limit. |
| `abbreviation` | string or null | Yes | Yes | Non-null: 1 / 2 | Optional short display name; trim text and use null when absent. Maximum follows the legacy PHP Category limit. |
| `sortOrder` | integer | Yes | No | 1 or greater; unique within Competition | Category display order. Replaces legacy `number` with a name that makes its ordering role explicit. |

```json
{
  "id": "category-u18",
  "competitionId": "competition-2026",
  "name": "Under 18",
  "abbreviation": "U18",
  "sortOrder": 1
}
```

Required and nullable describe the complete Category JSON representation; create/update request shapes remain to be designed. Legacy `structureCells` is not a Category property in the target model: each Category owns its stages directly. Values such as whether the Competition has only one Category are derived, not stored.

**Starting placement:** a Competition's Competitors enter the structure by being assigned to Places in a Category's first Stage. A Place's `competitorId` is null until assigned. Subsequent-stage Places may reference the same Competitor as progression is applied; the source Place remains part of the earlier Stage. A Competitor has at most one starting Place in the Competition.

### Stage — agreed JSON properties

An ordered step in exactly one Category's progression. A Stage contains its Groups; qualification/transition rules that advance participants to other Stages are modeled separately. A transition may target any later Stage, not only the immediately following one; intermediate Stages are simply not part of that Competitor's path.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `categoryId` | string | Yes | No | 1 / 128; no whitespace | Owning Category. |
| `sortOrder` | integer | Yes | No | 1 or greater; unique within Category | Stage order within this Category. There is no competition-wide stage number. |
| `name` | string or null | Yes | Yes | Non-null: 1 / 20 | Optional stage label; trim text and use null when absent. Maximum follows the legacy PHP Round limit. |

```json
{
  "id": "stage-u18-pool",
  "categoryId": "category-u18",
  "sortOrder": 1,
  "name": "Voorronde"
}
```

Required and nullable describe the complete Stage JSON representation; create/update request shapes remain to be designed. All first Stages across a Competition can be selected together for planning while remaining separate Stage entities owned by their respective Categories.

### StageTransition — agreed properties; supported criterion keys open

A directed transition from a source Stage to any later target Stage in the same Category; it need not target the immediately following Stage. A source Stage may transition to multiple target Stages, and a target Stage may receive transitions from multiple source Stages. This supports skipped stages, byes, branching and later merging of paths. It contains QualificationRules. There is at most one StageTransition per source Stage, target Stage and `competitionSportId` scope; the all-sports scope (`competitionSportId: null`) cannot overlap a sport-specific transition for the same Stage pair.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `sourceStageId` | string | Yes | No | 1 / 128; no whitespace | Source Stage; must belong to the same Category as the target and precede it. |
| `targetStageId` | string | Yes | No | 1 / 128; no whitespace | Target Stage; must belong to the same Category and follow the source. |
| `competitionSportId` | string or null | Yes | Yes | Non-null: 1 / 128; no whitespace | The CompetitionSport whose comparison defaults apply; null means the transition covers all CompetitionSports in the Competition. |
| `comparisonOverride` | object or null | Yes | Yes | Fields below | Optional transition-specific comparison configuration. Null inherits the relevant CompetitionSport defaults when one sport is selected. For a multi-sport transition (`competitionSportId` is null), an explicit cross-sport candidate order is required. |

`comparisonOverride` has two independent ordering scopes and a final tie-resolution setting:

| Property | JSON type | Required when object is present | Nullable | Definition |
|---|---|---|---|---|
| `withinGroupTieBreakOrder` | array of criterion keys or null | Yes | Yes | Ordered tie-break criteria for ranking Competitors within each source Group. Null inherits the CompetitionSport's within-Group standing defaults. |
| `acrossGroupsCandidateOrder` | array of criterion keys or null | Yes | Yes | Ordered criteria for comparing candidates selected from different source Groups. Null inherits the CompetitionSport's across-Groups comparison defaults; for a multi-sport transition it must be supplied explicitly. |
| `multiSportTieResolutionMethod` | enum value or null | Yes | Yes | Null for a single-sport transition. A multi-sport transition must set this to `drawLots`; every included SportVariant must support `drawLots`. |

Each supplied override must contain exactly the applicable criteria from that scope's effective CompetitionSport configuration, each exactly once; it changes order only and may not add or omit criteria. An empty array is valid only when that scope has no configured criteria; any tie that still needs a unique rank is resolved by the effective tie-resolution method. Keys come from the finite, validated criterion capabilities of the selected SportVariant, not user-defined formulas. Each key's calculation, direction, unit and applicability are defined by the relevant CompetitionSport configuration and are not reconfigured here. `headToHead` is only valid within one Group, where the competitors may have played each other; it is invalid in `acrossGroupsCandidateOrder`. A QualificationRule references its StageTransition, so all rules in the transition use the same comparison configuration.

For a single-sport transition, `withinGroupTieBreakOrder: null` and `acrossGroupsCandidateOrder: null` each inherit the corresponding default from that CompetitionSport. For an all-sports transition, within-Group ranking uses each applicable CompetitionSport's own defaults unless an explicit shared within-Group order is supplied; `acrossGroupsCandidateOrder` must be non-null because there is no one CompetitionSport default to inherit. Every criterion in an all-sports candidate order must have a defined, comparable meaning for all included sports; normalization or cross-sport interpretation must be explicitly defined rather than inferred from raw result units.

Example single-sport override:

```json
{
  "competitionSportId": "competition-sport-football",
  "comparisonOverride": {
    "withinGroupTieBreakOrder": ["headToHead", "goalDifference", "goalsScored"],
    "acrossGroupsCandidateOrder": ["standingPoints", "goalDifference", "goalsScored"]
  }
}
```

In this example, head-to-head is used only to break ties within each Group. Candidates from different Groups are compared by standing points, then goal difference, then goals scored.

### QualificationRule — agreed JSON properties

A declarative rule within one StageTransition. Each rule selects one Competitor and assigns it to one target Place. A fixed source Place supports direct advancement such as a bye; a calculated group-rank selector supports qualifying based on completed standings; a game-outcome selector supports knockout advancement.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `stageTransitionId` | string | Yes | No | 1 / 128; no whitespace | Owning StageTransition. |
| `targetPlaceId` | string | Yes | No | 1 / 128; no whitespace | The Place in the transition's target Stage that receives the selected Competitor. |
| `sourceSelector` | object | Yes | No | One supported selector variant | Defines how the source Competitor is selected; the variant-specific properties are below. |

`sourceSelector` has one of these forms:

| `type` | Additional properties | Definition |
|---|---|---|
| `place` | `sourcePlaceId` (string ID) | Select the Competitor assigned to this fixed Place in the transition's source Stage. If the source Place is empty, no Competitor advances. |
| `groupRank` | `sourceGroupIds` (non-empty list of string IDs), `sourceRank` (positive integer), `candidateOrder` (positive integer) | Once all listed source Groups have final standings, select the Competitor at `sourceRank` from each Group, compare those candidates using the StageTransition's comparison rules, and select the `candidateOrder`-th candidate. |
| `gameOutcome` | `sourceGameId` (string ID), `outcome` (`winner` or `loser`) | Select the sole Competitor on the winning or losing side of a Game in the transition's source Stage. The side is derived from the Game outcome, not specified by the rule. |

All source Places or Groups must belong to the transition's source Stage; `targetPlaceId` must belong to its target Stage. `sourceRank` is a selection criterion, not a stored Place property or stored standing. A tie that prevents the required candidate order is resolved by the effective tie-resolution method for the relevant CompetitionSport.

A `groupRank` rule remains pending while any of its listed source Groups lacks a final standing, even if the remaining Games cannot change the selection. Groups not listed by the rule do not delay qualification.

**Final Group standing:** derive finality from the schedule and Game records; do not persist a separate `isFinal` flag. No Games relevant to the standing may still need to be scheduled. In formats planned per `GameRound`, completing the current round is not enough if another round that counts toward the standing still needs to be scheduled.

| Relevant Game state | Effect on Group standing finality |
|---|---|
| `created` or `inProgress` | The standing remains provisional. |
| `finished` | Counts once the result is valid and all data needed by the configured criteria is available. An allowed `draw` is a valid final outcome. Missing or invalid required results keep the standing provisional. |
| `canceled` | Does not count and does not by itself block finality. If rescheduled to `created`, the Game blocks finality again. |
| `aborted` | The partial result does not count. The standing remains provisional until an explicit decision excludes the Game or a designated replacement Game has a valid final result. |

Final means ready for qualification, not immutable. A result correction permitted by the result-change rule can trigger recalculation.

Use `groupRank` when the Group standing determines who advances, even if the Group contains just one Game. For example, `sourceGroupIds: ["group-semifinal-a"]`, `sourceRank: 1` and `candidateOrder: 1` select the top-ranked Competitor in that Group. A drawn Game may still lead to a unique qualifying rank under the standing and tie-resolution rules. Use `gameOutcome` only when progression explicitly depends on the winner or loser of a particular Game; a draw does not supply either.

The `gameOutcome` source Game belongs to a Group in the transition's source Stage, and its participants come from that Group. The Game identifies the applicable `CompetitionSport` and thus its `SportVariant`. For a sport-specific transition, the Game's `CompetitionSport` must match the transition's. The selector does not repeat `competitionSportId` or specify a source Place, side or Competitor: the outcome identifies the side, and its recorded GamePlace participation identifies the Competitor. The rule cannot select one member of a side containing multiple individual Competitors. A side represented by one `TeamCompetitor` counts as one Competitor.

**Qualification preview:** the UI may show a provisional Competitor for a pending `groupRank` rule using interim standings and the same ranking logic as official qualification, clearly labeled as provisional. For a pending `gameOutcome` rule, the UI may show a placeholder such as "Winner of Game 12". A decisive outcome in that source Game can resolve the rule without waiting for other Games in its Group. A preview is not persisted, creates no `QualificationDecision`, and does not populate `Place.competitorId`.

`QualificationRule` is declarative configuration; applying it produces a separately persisted current qualification decision/result (working name `QualificationDecision`), rather than changing the rule. The decision records the selected Competitor and enough information about tie resolution to preserve a `drawLots` outcome while its inputs remain unchanged. `Place.competitorId` continues to represent the Place's current occupant. Keep only the current decision; when relevant source results change, replace it on recomputation rather than retaining historical decisions. The agreed properties and invalidation rule are detailed below.

For example, to advance the two best second-place Competitors from four Groups, use two rules with the same four `sourceGroupIds` and `sourceRank: 2`; set `candidateOrder` to `1` and `2` and give each rule a different target Place. A `place` selector can send a Competitor directly to a target Place without a game, as in a bye. A `gameOutcome` selector can route winners and losers of source games into separate target Stages within the same Category. A winner/loser selector is not applied while the Game is incomplete, lacks a result, or has no decisive outcome; the rule remains unresolved until Game rules or an explicit manual decision produce a final winner and loser. If the source Game was canceled before it started, the same Game may be rescheduled under the rule below. The selector keeps its `sourceGameId` and remains unresolved until that Game has a decisive outcome or an explicit manual decision supplies the winner and loser for qualification.

Within one Category's path, across all outgoing StageTransitions from the same source Stage, a Competitor may be assigned to at most one target Place. QualificationRules whose selectors resolve to the same Competitor in multiple target Places are invalid; this is checked across sport-specific and all-sports transitions alike. This is a Category-scoped progression invariant, not a global uniqueness rule across every Category in the Competition. Winner/loser routes from a decided Game are mutually exclusive. If result-based selectors overlap at runtime, qualification must report the conflict for explicit resolution rather than assign the Competitor twice.

### QualificationDecision — agreed properties

The current persisted result of applying one QualificationRule. A decision represents a rule application that selected a Competitor; pending or unresolved rules do not yet have a decision. Keep only the current decision per rule and replace it when relevant source results change.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `qualificationRuleId` | string | Yes | No | 1 / 128; no whitespace; unique among current decisions | The QualificationRule that produced this decision. |
| `competitorId` | string | Yes | No | 1 / 128; no whitespace | The Competitor selected by the rule. |
| `tieResolutionMethod` | enum value or null | Yes | Yes | Non-null: a method supported by the applicable rules | The final method that broke a tie, such as `sportsmanshipPoints` or `drawLots`; null when the configured comparison criteria produced a unique selection. |

The target Place is derived from the QualificationRule and is not duplicated here. The tie-resolution method records the final decisive method; for example, if `sportsmanshipPoints` remains tied and `drawLots` selects the Competitor, store `drawLots`. Invalidate and replace the current decision only when an input that can affect the rule's outcome changes, such as relevant source results, source Place assignments, or qualification/comparison settings. If those inputs are unchanged, preserve the current decision, including its lot-determined outcome. When a source Game result change is allowed under the result-change rule below, continue recalculation through affected downstream QualificationDecisions and their target Place assignments in progression order. If a target Place's assigned Competitor changes, reset only downstream Games whose participants consequently change to `created` and clear their recorded results; retain their scheduling and resource assignments.

### Group — agreed JSON properties

A grouping of Places within exactly one Stage. A Group contains Places; Competitors are assigned to Places, not directly to Groups.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `stageId` | string | Yes | No | 1 / 128; no whitespace | Owning Stage. |
| `sortOrder` | integer | Yes | No | 1 or greater; unique within Stage | Display/order position within the Stage. |
| `name` | string or null | Yes | Yes | Non-null: 1 / 10 | Optional group label; trim text and use null when absent. Maximum follows the legacy PHP Poule limit. |

```json
{
  "id": "group-u18-a",
  "stageId": "stage-u18-pool",
  "sortOrder": 1,
  "name": "A"
}
```

Required and nullable describe the complete Group JSON representation; create/update request shapes remain to be designed. `Group` is the target domain term; `Poule` remains a legacy synonym.

### Place — agreed JSON properties

A numbered participant slot within one Group. It may be empty before assignment or refer to a Competition's Competitor. The same Competitor may be referenced by a Place in each later Stage they progress to.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `groupId` | string | Yes | No | 1 / 128; no whitespace | Owning Group. |
| `sortOrder` | integer | Yes | No | 1 or greater; unique within Group | Slot order within the Group. |
| `name` | string or null | Yes | Yes | Non-null: 1 / 10 | Optional slot label; trim text and use null when absent. Maximum follows the legacy PHP Place limit. |
| `competitorId` | string or null | Yes | Yes | Non-null: 1 / 128; no whitespace | Assigned Competitor, or null until the slot is filled. The Competitor must belong to the same Competition as the Place's Category. |

```json
{
  "id": "place-u18-a-1",
  "groupId": "group-u18-a",
  "sortOrder": 1,
  "name": null,
  "competitorId": "competitor-123"
}
```

Required and nullable describe the complete Place JSON representation; create/update request shapes remain to be designed. A Competitor may have at most one starting Place in a Competition. `extraPoints` is not a generic Place property; see `PlacePerformanceAdjustment`. Legacy `qualifiedPlace` is not persisted on Place; qualification rules define transitions between Places.

### PlacePerformanceAdjustment — agreed JSON properties

An optional adjustment applied to a Place's calculated performance for one CompetitionSport. A missing adjustment means zero; it does not alter recorded game results. The legacy `extraPoints` was added to Place performance during calculation, rather than to game scores.

| Property | JSON type | Required in complete JSON | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity. |
| `placeId` | string | Yes | No | 1 / 128; no whitespace | Place whose calculated performance is adjusted. |
| `competitionSportId` | string | Yes | No | 1 / 128; no whitespace | CompetitionSport whose performance calculation receives the adjustment; it must belong to the same Competition as the Place. |
| `points` | number | Yes | No | Any finite signed value | Adjustment in the points unit used by that CompetitionSport's performance calculation. |

```json
{
  "id": "adjustment-place-u18-a-1-padel",
  "placeId": "place-u18-a-1",
  "competitionSportId": "competition-sport-padel",
  "points": -1
}
```

There may be at most one adjustment per `placeId` + `competitionSportId` pair; no record means zero adjustment. Required and nullable describe the complete JSON representation; create/update request shapes remain to be designed.

### StageTransition and QualificationRule — agreed behavior

A `StageTransition` connects a source Stage to any later target Stage in the same Category and contains one or more `QualificationRule`s. It may skip intermediate Stages; the Stage `sortOrder` defines ordering, while transitions define which paths a Competitor actually follows. Each rule assigns one Competitor to one target Place; multiple rules can target distinct Places in the same target Stage. A target Stage may receive transitions from multiple earlier Stages, allowing separate paths to merge (for example, into a placement game). All source and target Stages participating in a path remain within the same Category, and each target Place may be assigned by at most one QualificationRule across all incoming transitions.

`competitionSportId` is optional: when set, it identifies the `CompetitionSport` whose within-Group and across-Groups defaults apply; when null, the StageTransition covers all CompetitionSports in the Competition. `comparisonOverride` can independently replace each ordered list. For example, a single-sport transition can prioritize head-to-head results before goal difference within each Group, while comparing candidates from different Groups by standing points, then goal difference, then goals scored. A multi-sport transition has no single sport default: `acrossGroupsCandidateOrder` must be explicitly configured with criteria that are meaningful and comparable for every included sport, and `multiSportTieResolutionMethod` must be set to `drawLots`. Every included SportVariant must support `drawLots`. Raw results from different sports must not be compared as if they shared units. Multiple transitions from one source Stage can route results into different target Stages, such as a winners' bracket and a losers' bracket; the result-to-Competitor mapping is defined with the Game/GamePlace model.

If configured comparison criteria leave candidates tied when a unique rank is required within a Group or on a single-sport transition, apply the effective `CompetitionSport` tie-resolution method; display order does not break the tie. For an all-sports transition, apply its explicit `multiSportTieResolutionMethod` (`drawLots`) to any remaining tie in the combined candidate order.

**Agreed result-change rule:** a Game result may be changed only if no Game in any later Stage of the same Category is `finished`, `canceled` or `aborted`. Games in `created` or `inProgress` do not count as played for this rule and do not block changes. This applies to every later Stage, not only the immediately following Stage or a Stage connected by the same transition.

**Agreed progression rule:** every Category follows its own path. Its Stages are ordered within that Category; categories do not share a global stage or round-number sequence and need not have the same number of Stages. Two categories may independently have equivalent paths without sharing structural entities.

**Agreed ownership direction:** the Competition owns its Categories, each Category owns its ordered Stages, and each Stage contains its Groups and Places. `CompetitionStructure` is descriptive terminology, not an additional persisted entity for now. Progression between stages is expressed through explicit qualification/transition rules; `StructureCell` is not required as a stored cross-category mapping.

Structure generation (e.g. assigning participants to groups, generating a knockout progression, round-robin or cyclic schedules) is **calculation logic in ts-sports**, separate from the domain data. Qualification and progression logic may consume calculated standings without making standings structure entities.

Planning may be performed for a complete stage, part of a stage, or manually. One planning operation may include the first Stage of every Category in a Competition: these remain distinct Category-owned Stages, and the planning operation works across their combined games. The planning request/batch can identify the selected Stages; it does not require a shared global Stage or `CompetitionStructure` entity. Dynamic formats such as king-of-the-court may generate assignments incrementally using preceding results/history. The planning workflow, GameRound behavior, and division of responsibilities between structure, planning and Game are intentionally deferred to their later discussion.

## Subdomain 3 — game details

| Entity | Description |
|---|---|
| `Game` | The actual match, with its participation, start time, and optional `CompetitionField` and eligible `CompetitionReferee` assignments. Keep one canonical Game; whether schedule/planning data belongs directly to it or is linked separately remains open. |
| `GamePlace` | Participation of a place in a game; identifies its opposing side for head-to-head variants, otherwise represents an independently classified entry. Temporary sides may group individual competitors; membership is preserved per game. |
| `Score` | Recorded game result data, possibly per phase/attempt (sets, periods); the Sport proposal requires typed measurements/statuses and distinguishes recorded results, game outcomes and cross-game standings. |
| `Period` / phases | Halves, sets, extra time, shoot-out |
| `Event` | Goals, cards, substitutions |
| `Statistic` | Statistics per player/team |
| `Lineup` | Lineups/formations |

The Game state enum contains `created`, `inProgress`, `finished`, `canceled` and `aborted`. The first four values come from the legacy PHP and TypeScript enums. `canceled` means the Game was called off before it started; `aborted` means it was stopped after it started without completing. Neither state contributes to standings or supplies a winner or loser by itself. See the [result-change rule](#stagetransition-and-qualificationrule--agreed-behavior) for which states block changes to earlier results.

**Rescheduling after cancellation:** a Game in `canceled` may be explicitly moved back to `created` if the [result-change rule](#stagetransition-and-qualificationrule--agreed-behavior) allows changes. Keep the same Game ID and update its scheduled start time, field or referee assignments as needed. Qualification rules continue to reference that Game; no replacement link is needed. An `aborted` Game must not be reset or overwritten by this operation.

**Shared side outcome:** in a head-to-head Game, all Competitors who played on the same side receive the same outcome for that Game. If a doubles side made up of two individually entered Competitors wins, both receive a win, with no first or second winner. The same applies to a loss or draw. For progression based on Group standings, that outcome is attributed to both Competitors, but qualification uses `groupRank`; `gameOutcome` does not send the two partners directly to separate target Places.

**Ladder planning and final outcome:** in the individual-entry ladder format discussed here, Game results can drive the planning of the next `GameRound` without updating a cumulative Group standing. The number of rounds need not be known in advance. The organizer explicitly designates the last `GameRound` before it starts. Persist that designation as part of the competition format, not the SportVariant. Until a last round is designated, completing the current round does not finalize the ladder. Once designated, do not generate another regular round.

**Ladder partner rotation:** a doubles ladder format can use a least-played-with policy at every new `GameRound`, including the designated last round. Determine court assignments first, then choose the valid pairing on each court with the lowest total number of previous matches played together by the proposed pairs. Count actual games as partners in earlier rounds of this ladder only, not games as opponents or in other ladders. There is no minimum number of rounds before the policy applies. The policy affects planning only, not standings.

In a court-based ladder, the ladder configuration assigns a ladder number to every CompetitionField used by that ladder. Numbers are unique within the ladder and consecutive from `1`, the highest position, to the number of courts. The same CompetitionField may have a different number in another ladder. The ladder number belongs to the field's assignment within the ladder, not to the CompetitionField itself, and does not change `CompetitionField.priority`, which expresses a general scheduling preference.

For the final ladder ranking, the ladder number of the court on which a Game is played determines its position. If a Game is moved to another ladder court before play, the new court's ladder number applies, not the originally scheduled one. The Game played on court number `1` in the designated last `GameRound` is the deciding Game.

Rank Competitors in the last `GameRound` by actual ladder court number first, then by the outcome on that court. For example, the winners on court `1` rank above the losers on court `1`, who rank above the winners on court `2`. Doubles partners share a rank, and in an allowed draw both sides on that court share a rank. Any separate rule for naming one individual overall winner does not change this ranking order or the shared Game outcome.

**Ladder winner and ranking finality:** the ladder winner can be determined as soon as the deciding Game has a valid decisive outcome, without waiting for the other courts. If that Game is `aborted`, the winner remains unresolved until a designated replacement Game has a valid decisive outcome or an explicit decision determines the winner. The winning side can consist of two individual Competitors who share the win. If the format needs one individual overall winner, an explicit SportVariant rule must determine that separately without changing the shared Game outcome. The concrete rule remains open.

The full final ranking remains provisional until every Game in the designated last `GameRound` relevant to that ranking has a valid final result or has been explicitly resolved for ranking purposes. The UI may show the confirmed winner while the full ranking is still provisional. Both are derived, not stored as a separate `isFinal` flag.

If the deciding Game on ladder court `1` ends in an allowed `draw`, both sides share first place. The draw does not prevent the full ranking from becoming final, but there is no separate ladder winner unless the format has a deciding rule established in advance. The winner on court `2` is not promoted, and any separate decision does not change the recorded Game outcome or shared rank.

**Draw as a final outcome:** a head-to-head Game can end in `draw` only if its CompetitionSport's selected [SportVariant](Sport-definition) has `allowsDraw: true`. A final draw does not supply a winner or loser to a `gameOutcome` qualification rule.

## Calculated (logic, not stored)

| Concept | Description |
|---|---|
| `Standing`/ranking | Calculated dynamically from rules + poules + games, with configurable rules. Not stored; calculation logic lives in ts-sports, apart from the data classes. |
| Structure generation | Generates a structure from participant counts and settings; calculation logic lives in ts-sports, apart from the data classes. |
| Next game-round generation | Calculates partners, opponents and court/ladder assignments from configured competition-format policies, finalized performance and participation history. Actual generated game assignments are retained, not recalculated silently. |

## Persistence

Documents are stored per environment (see [Storage](Storage)). Aggregate boundaries (which entities form one document) are a design task — candidate: one aggregate per subdomain around `Competition`.
