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
| `Sport` | A shared administrator-managed activity definition. Agreed base JSON properties: `id`, `name`, nullable `description`, `isArchived`. No association ownership or fixed interaction mode or team flag; scoring configuration placement remains open. See the [Sport definition](Sport-definition). |
| `SportVariant` | An administrator-managed reusable format of one sport, including interaction mode and participation composition. Placement of result, outcome and standing rules and their schema remain to be designed. |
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
- Defaults and competition-specific standing settings are useful, but whether they belong on Sport, SportVariant, CompetitionSport or Round remains open, as do their schema, effective-rule selection and the effect of changes on historical standings; see [Sport definition](Sport-definition#results-game-outcomes-and-standings).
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
| `Category` | A competition subdivision (e.g. age group), with its own participant progression. Multiple categories may use the same competition fields and referees, subject to each resource's category eligibility. |
| `CompetitionStructure` (working name) | The participant grouping and progression within a Competition. The domain name and whether this is a persisted entity remain open. |
| `Stage` (working term; legacy `RoundNumber`) | An ordered step in one Category's progression. Categories need not have the same number of stages or progress in lockstep. The final entity name and representation remain open. |
| `StructureCell` (legacy concept; not an agreed entity) | In PHP/ngx this represents the crossing of one Category and one shared round number. With independent category progressions, it may instead be a derived relationship and need not be persisted as a separate entity. |
| `Round` (legacy term) | A branching grouping/qualification structure within a stage. Whether this merits a separate concept from Stage or should have a clearer name remains open. |
| `GameRound` (concept; representation to be designed) | A batch of games within a competition format, potentially used as the boundary for performance/history-based reassignment. Distinct from a structural stage and not necessarily simultaneous. Its planning behavior is for the later planning/Game discussion. |
| `Poule` / `Group` | A group of participants within the structure; whether to retain the legacy name or use a more general term remains open. |
| `Place` | A participant slot within a group or other structure unit; it is not the Competitor identity itself. |
| `QualifyGroup` / `QualifyRule` | Rules for moving or assigning participants from one part of the structure to another, often based on results or standings. The exact model and calculation boundary remain open. |
| `Game` | The actual game associated with participants/places in the structure. Planning linkage and the canonical Game representation are for the later planning/Game discussion; this is not a second Game entity. |

**Agreed progression rule:** Categories may follow the same progression or different progressions. They are not required to share a global round-number sequence or move through the same number of stages; supporting independent paths does not mean they must differ.

Structure generation (e.g. assigning participants to groups, generating a knockout progression, round-robin or cyclic schedules) is **calculation logic in ts-sports**, separate from the domain data. Qualification and progression logic may consume calculated standings without making standings structure entities.

Planning may be performed for a complete stage, part of a stage, or manually. Dynamic formats such as king-of-the-court may generate assignments incrementally using preceding results/history. The planning workflow, GameRound behavior, and division of responsibilities between structure, planning and Game are intentionally deferred to their later discussion.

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

## Calculated (logic, not stored)

| Concept | Description |
|---|---|
| `Standing`/ranking | Calculated dynamically from rules + poules + games, with configurable rules. Not stored; calculation logic lives in ts-sports, apart from the data classes. |
| Structure generation | Generates a structure from participant counts and settings; calculation logic lives in ts-sports, apart from the data classes. |
| Next game-round generation | Calculates partners, opponents and court/ladder assignments from configured competition-format policies, finalized performance and participation history. Actual generated game assignments are retained, not recalculated silently. |

## Persistence

Documents are stored per environment (see [Storage](Storage)). Aggregate boundaries (which entities form one document) are a design task — candidate: one aggregate per subdomain around `Competition`.
