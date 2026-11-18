# Sport definition — proposal

**Status: agreed domain direction; detailed rule schemas and API contract remain to be designed, not implemented.** This page expands the first entity in the [Domain model](Domain-model). The existing libraries are supporting references, not constraints.

## 1. What is a Sport?

A `Sport` is a named, reusable definition of a sporting activity or game, such as football, chess, padel or cycling. It describes what the activity is and owns its supported `SportVariant` definitions. It is not a competition, a scheduled game, a participant or a ranking.

All sport-dependent functionality starts from a selected variant: participant validation, scheduling, result recording, winner determination and standings calculation. The sport name alone is insufficient to select these rules.

**Agreed:** Sport does not have a fixed interaction mode or `team` flag; participation differs between variants. Speed skating, for example, supports both performance comparison and field contests. Standing criterion capabilities and optional defaults belong to `SportVariant`; each `CompetitionSport` stores a complete effective standing configuration, initialized from the variant defaults or supplied by the consumer when defaults are absent. Result and outcome rule placement and the detailed standing schema remain open.

## 2. Two broad families, three precise interaction modes

The agreed two-family distinction is:

- **Direct contest**: competitors oppose one another within the same game.
- **Performance comparison**: competitors produce performances that are compared, without a direct opposing side.

Head-to-head and field contests are both direct contests: one designated opposing side versus a field of opposing entries. Define the following `interactionMode` on each variant:

| Mode | Definition | Game shape | Examples |
|---|---|---|---|
| `headToHead` | Exactly two opposing sides; each side may contain one or more competitors. | Two sides, with a result for each side. | Football, chess, padel, hockey. |
| `performanceComparison` | Entries are evaluated by their own performances against a common standard. Other entries are comparison peers, not designated opposing sides. | One or more person or team entries; each entry has its own result. Attempts may be scheduled separately or together. | Dutch shuffleboard (sjoelen), conventional long-track timed distances, cycling time trials. |
| `fieldContest` | Entries compete against a common field of opponents in the same contest, not against one designated opposing side. | Multiple person or team entries in one game, with an ordered classification or shared positions. | Formula 1 races, cycling road races, short-track races and team relay races. |

The family is a descriptive grouping, not a second configurable flag: `headToHead` and `fieldContest` are direct contests; `performanceComparison` is performance comparison. One enum with three values is sufficient; separate class hierarchies are not required unless behavior later justifies them.

**Sharing a session is not the same as teamwork.** Several independent entries can use the same session without forming a team. Likewise, head-to-head entries can each represent a whole team.

The mode describes the unit of competition and outcome rules, not physical proximity or the observed number of starters. A field-contest race remains a field contest when only two starters actually participate. Two long-track skaters sharing a heat may still have their times compared with the whole event, rather than deciding a two-sided match. Four padel players form two opposing sides, not four mutually opposing entries.

## 3. Agreed properties and rule definitions

The property walkthrough supersedes earlier property proposals on this page. The agreed fields below are JSON-friendly; scoring/rule schemas and team-roster details remain to be reviewed.

### Sport

| Property | JSON type | Required | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable identity; remains unchanged when renamed. |
| `name` | string | Yes | No | 3 / 30 | Human-readable name; not whitespace-only. Limits from PHP Sport. |
| `description` | string or null | Yes | Yes | Non-null: 1 / 500 | Clarifies the activity; null when absent. Agreed new limit, not a PHP constraint. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; true prevents new selection without breaking existing competition references. |

The agreed base properties do not include `code`, `associationId`, `defaultVariantId`, interaction mode or team size. Scoring-related properties and their placement remain open. A SportVariant references its Sport through `sportId`; do not store circular object references or duplicate the variants collection on Sport.

```json
{
  "id": "sport-padel",
  "name": "Padel",
  "description": null,
  "isArchived": false
}
```

Sports and sport variants are configured by an authorized catalogue administrator, who can add definitions when requested. Competition configuration selects existing active variants; it does not create or redefine catalogue rules. Catalogue administration is a distinct capability, not automatically granted to every competition consumer.

The catalogue is shared and administrator-managed, rather than duplicated per association. Associations select catalogue variants for their competitions; catalogue records do not belong to an association. Catalogue write authorization is distinct from consumer access to competition resources.

### SportVariant

A `SportVariant` is a reusable, named ruleset for playing a sport in a particular format. It belongs to exactly one `Sport`. A sport has one or more variants before it can be selected for competition use.

| Property | JSON type | Required | Nullable | Minimum / maximum | Definition |
|---|---|---|---|---|---|
| `id` | string | Yes | No | 1 / 128; no whitespace | Immutable variant identity. |
| `sportId` | string | Yes | No | 1 / 128; no whitespace | Reference to exactly one Sport, not a nested Sport object. |
| `name` | string | Yes | No | 3 / 60 | Human-readable format name; agreed new limit. |
| `description` | string or null | Yes | Yes | Non-null: 1 / 500 | Explains this format; null when absent. Agreed new limit. |
| `isArchived` | boolean | Yes | No | false or true | Defaults to false; prevents new selection when true while preserving existing use. |
| `interactionMode` | string enum | Yes | No | Exactly one of the three defined values | `headToHead`, `performanceComparison` or `fieldContest`. |
| `participation` | object | Yes | No | Mode-specific fields below | Competitor kind and legal game composition. |
| `allowsDraw` | boolean | Only for `headToHead`; otherwise absent | No | `true` or `false` | Whether `draw` is allowed as a final Game outcome for this variant. |
| `standingCriteria` | array of criterion keys | Yes | No | Keys must be supported by ts-sports | Explicit allowlist of standing criteria supported by this variant. Keys have fixed calculation semantics and supported scopes in ts-sports; each SportVariant opts into only the keys it supports. A CompetitionSport may configure only keys in this list. The set may differ between SportVariants, including variants of the same Sport. The supported key/scope registry may be extended as ts-sports adds calculation support. |
| `defaultWithinGroupTieBreakOrder` | array of criterion keys or null | Yes | Yes | Keys must be in `standingCriteria` and valid within a Group | Optional default tie-break order used to initialize a CompetitionSport's within-Group standing configuration. |
| `defaultAcrossGroupsCandidateOrder` | array of criterion keys or null | Yes | Yes | Keys must be in `standingCriteria` and valid across Groups | Optional default candidate comparison order used to initialize a CompetitionSport's across-Groups standing configuration. |
| `tieResolutionMethods` | array of enum values | Yes | No | Supported methods; exact enum extensible | Final methods the variant supports to resolve a tie after all configured standing criteria are equal. Examples: `drawLots`, `sportsmanshipPoints`. |
| `defaultTieResolutionMethod` | enum value or null | Yes | Yes | Must be in `tieResolutionMethods` | Optional default method copied to a CompetitionSport; if absent, the consumer must choose a supported method. |

The `standingCriteria` list is the explicit relationship between a SportVariant and its possible standing criteria; it is not a global list implicitly available to every variant. Each key references a calculation capability with fixed semantics and supported scopes in ts-sports, not consumer-supplied executable code. A key may be valid only in a particular comparison scope or interaction mode; validation uses the key's supported scopes. Optional variant default orders may refer only to keys in `standingCriteria` that support the relevant scope.

The selected `SportVariant` defines supported criterion capabilities and optional defaults. Each `CompetitionSport` must store a complete effective standing configuration using only criteria allowed by its variant: initialize it from the variant defaults when present, otherwise require the consumer to supply it; consumers may customize the copied values per CompetitionSport. Each CompetitionSport must also select one final tie-resolution method from `tieResolutionMethods`, initialized from `defaultTieResolutionMethod` or supplied by the consumer. This single method applies both within and across Groups. If `sportsmanshipPoints` leaves candidates tied, `drawLots` is the fallback; a variant offering `sportsmanshipPoints` must support `drawLots` as well. A `StageTransition` may override the order of configured criteria independently within Groups and across Groups, but does not redefine their calculation or units. Head-to-head is only meaningful within a Group, while cross-Group candidates require comparable criteria. A multi-sport transition requires an explicit cross-sport candidate order whose criteria have a defined comparable meaning for every included sport; its `multiSportTieResolutionMethod` must be `drawLots`, supported by every included SportVariant. See the [Domain model](Domain-model). Earlier suggested `resultDefinition`, `outcomeRules` and `defaultStandingRules` remain conceptual responsibilities, not finalized JSON fields. A variant's rule definition is immutable after its first use by a CompetitionSport; rule changes require a new variant with a new ID, and the old variant is archived. Name and description may still be corrected. Existing CompetitionSports continue to reference the old variant; no revision property or rule snapshot is currently required for its existing defined rules.

`participation`, `resultDefinition`, `outcomeRules` and `defaultStandingRules` are rule/value definitions, not necessarily separately persisted entities. They must select supported, validated ts-sports calculation strategies; administrators cannot supply executable code or arbitrary formulas.

`allowsDraw` is a Game outcome rule of the selected `SportVariant`. The `CompetitionSport` uses that value without storing or overriding it separately. If `allowsDraw` is `true`, `draw` is a valid final outcome when the Game's outcome rules produce it. If `false`, an equal score is not a valid final outcome by itself; apply the variant's deciding rules. This does not change standing tie-breaks or qualification by `drawLots`.

### Participation definition: entries, sides and players are different

- **Entry**: a `Competitor` in the competition, referring to a `Person` or `Team`.
- **Side**: an opposing unit in a head-to-head game, containing one or more entries. Its membership belongs to that game; it is not automatically a persistent `Team`.
- **Player/roster member**: a person playing for a team entry. Roster size is not the number of competitor places.

Agreed participation fields:

| Field | JSON type | Required | Nullable | Minimum / maximum |
|---|---|---|---|---|
| `competitorKind` | string enum | All modes | No | Exactly `person` or `team`, consistent with the competition's homogeneous competitor collection. |
| `competitorsPerSide` | integer | Head-to-head only; absent otherwise | No | Minimum 1; exact count on each of two sides. No generic sport-rule maximum. |
| `minCompetitorsPerGame` | integer | Performance comparison / field contest only; absent otherwise | No | Minimum 1; maximum must not exceed non-null `maxCompetitorsPerGame`. |
| `maxCompetitorsPerGame` | integer or null | Performance comparison / field contest only; absent otherwise | Yes | When non-null: at least `minCompetitorsPerGame`. No generic sport-rule maximum; null means no sport-rule maximum. |

**These bounds are sport-rule limits only, not scheduling targets or venue capacities.** Competition configuration chooses actual group/heat sizes within those bounds and available capacity. Do not invent a sport-rule maximum when the sport has none.

Competitors are competition entries, not necessarily individual players. Football has one TeamCompetitor per side; individual-entry padel doubles has two PersonCompetitors per side. Team player counts and registered roster limits are separate concerns; their exact JSON fields remain to be reviewed.

```json
{
  "id": "variant-padel-individual-doubles",
  "sportId": "sport-padel",
  "name": "Doubles - individual entry",
  "description": null,
  "isArchived": false,
  "interactionMode": "headToHead",
  "allowsDraw": false,
  "participation": {
    "competitorKind": "person",
    "competitorsPerSide": 2
  }
}
```

For a performance-comparison variant without a sport-rule maximum, the participation object could be:

```json
{
  "competitorKind": "person",
  "minCompetitorsPerGame": 1,
  "maxCompetitorsPerGame": null
}
```

JSON conventions: use string identifiers and references, plain objects/arrays and explicit null for absent nullable values. JSON has no undefined. Class methods and validation are code, not JSON properties; serialization must avoid circular references.

Properties in the Sport/SportVariant tables are required in their complete JSON representations unless marked mode-specific. `allowsDraw` and mode-specific participation fields are required only in their applicable modes and are otherwise absent, not null. Create/update request shapes and generated/defaulted values remain a separate API-contract decision.

### Validation limits: PHP reference and review findings

Per the property walkthrough, reuse corresponding PHP limits where they exist, not arbitrary new numbers. Sources: [PHP Sport](https://github.com/thepercival/php-sports/blob/db1065e7f7a134b37da99cf7b70d8705d2841048/domain/Sport.php#L19), [Association](https://github.com/thepercival/php-sports/blob/db1065e7f7a134b37da99cf7b70d8705d2841048/domain/Association.php#L33), [CompetitionReferee](https://github.com/thepercival/php-sports/blob/db1065e7f7a134b37da99cf7b70d8705d2841048/domain/Competition/CompetitionReferee.php#L23), and [Against variant](https://github.com/thepercival/php-sports-helpers/blob/310bda4f7bf68f4bfa81b2b97656473df27fb9bc/domain/Sport/Variant/Against.php#L18).

- Sport name: 3–30; Association name: 2–40, description maximum 50; Referee initials: 1–3 when non-null. The initials limit comes from the old competition-assignment class because a reusable PHP Referee does not exist. Referee names are derived from Person; Person's separate name-field limits apply.
- PHP provides no corresponding Sport description, named variant name/description, string-ID length limits or generic count maximum. The walkthrough agreed new limits: all string IDs/references 1–128 without whitespace; SportVariant name 3–60; Sport/SportVariant descriptions null or 1–500. No UUID format is required. Sport's unit-name constants are not variant-name limits.
- **Agreed text semantics:** trim surrounding whitespace from human-readable text before validation and count Unicode code points, not PHP `strlen` bytes or JavaScript UTF-16 code units. Empty/whitespace-only optional text is invalid as a supplied string; use null. IDs/references must contain no whitespace and are not silently trimmed or rewritten. Apply these semantics consistently to Sport, SportVariant, Association and Referee. Existing PHP numeric text limits remain unchanged, but their Unicode behavior intentionally differs.
- **Agreed Referee characters:** names are taken from Person and may contain Unicode text (including accented letters and apostrophes), without the old ASCII-only name regex. Non-null `initials` contains only Unicode letters and numbers, no periods or spaces, within its existing 1–3 code-point limit. Validate after the agreed trimming step. The PHP regex/error-text mismatch is not migrated.
- Association's 50-length description and Referee's 3-length initials may be restrictive. They are retained as requested; any increase needs an explicit decision.
- PHP allows unequal home/away counts; the agreed single `competitorsPerSide` expresses equal sides. Unequal-side support is not silently migrated.
- **Agreed numeric safety:** every supplied competitor count must be an integer from 1 through 9,007,199,254,740,991 (`Number.MAX_SAFE_INTEGER`). Derived count totals must also be safe integers; for head-to-head this includes `2 * competitorsPerSide`, so its largest technically valid per-side value is 4,503,599,627,370,495. Reject unsafe counts/totals explicitly. This is a technical representation constraint, not a sport-rule maximum, scheduling target or extra JSON property. Null still means no sport-rule maximum for `maxCompetitorsPerGame`.

Examples:

- Football: two sides, **one TeamCompetitor per side**, normally eleven active players per team. Not eleven team competitors per side.
- Padel singles: two sides, one PersonCompetitor per side.
- Padel doubles with fixed pairs: two sides, one TeamCompetitor per side, two active players per pair.
- Padel doubles with rotating partners: two sides, two PersonCompetitors per side. The game groups the people into sides; individual standings require an explicit rule for attributing the side result to each person.
- Cycling road race: multiple PersonCompetitors, each with an individual classification, even when the riders belong to cycling teams. Team affiliation does not turn the race entry into a TeamCompetitor.

Fixed-pair and rotating-partner padel are separate variants. A competition cannot mix person and team entries under the existing competitor invariant.

The rotating-person variant defines two people per side and how a side result is attributed to each person. It does **not** prescribe which partners or opponents are selected: that belongs to the competition format.

### Results, game outcomes and standings

These are three separate responsibilities:

1. **Result recording** stores the facts: goals, points, elapsed time, finish position, sets, attempts and result status.
2. **Outcome rules** interpret those facts for one game: winner/loser/draw or an ordered classification. This is not only a standings concern.
3. **Standing rules** aggregate games: league points, best attempt, cumulative time, race points, tie-breakers and qualification ordering. Calculated standings remain logic, not stored entities.

Agreed direction, with exact properties, configuration placement and lifecycle still to be designed:

- Use one generic result structure across SportVariants, with different configured values and rules rather than sport-specific properties. For example, goals, sets won and elapsed time are different meanings or types of result value, not separate football, padel or skating fields. Result status and a directly recorded outcome such as a chess draw need a generic representation too; they are not fictitious measurements.
- A numeric comparison rule can specify higher-is-better (e.g. goals or sjoelen points) or lower-is-better (e.g. elapsed time). A directly recorded outcome such as a chess draw does not need a numeric direction. Direction belongs to the applicable result rule, not necessarily every recorded value; complex cases such as padel sets or race classifications also need a supported calculation rule. The property names and configuration placement remain open.
- Applicable result rules define the meaning, unit where relevant, and permitted precision of numeric values. Store time exactly in a chosen base unit, such as milliseconds; formatted time is derived. Other values can be integers or exact decimals as the rule requires. Comparison and rounding must be predictable, and input must not be silently rounded. Supported units, precisions, JSON representation and configuration placement remain open.
- Game outcomes use supported generic calculation strategies and settings, rather than sport-specific result fields. Examples include comparing values, combining parts such as sets, accepting a directly recorded outcome, and classifying race participants. These describe responsibilities, not a finalized strategy list. Reject unsupported combinations explicitly; standings may use the game outcome or the result values required by their own rules.
- A head-to-head game records a result for each side, which may contain one or more Competitors. A time trial or race records a result for each participating Competitor. With individual competitors and rotating partners, the game result belongs to the side and a separate standing rule determines attribution to its individual members. The JSON representation of these references remains open.
- All Competitors on a head-to-head side receive the same win, loss or draw for that Game. For example, both members of a winning doubles side receive a win. Individual standings can still differ based on other Games.
- **Implementation requirement for darts:** support comparing the number of legs each side won when the opposing side started. Use this as a configurable sport criterion in the Game outcome rules when it decides a single Game, or in the standing rules when it breaks a standing tie. The result model must capture the starting side and winning side for each relevant leg; the aggregate leg score alone is insufficient. Missing leg details must not be interpreted as zero breaks. This criterion is separate from the final qualification tie-resolution method `drawLots`.
- Standing calculations use supported generic rules across one or more Games. Examples include summing points awarded for outcomes, summing scores or selecting a best performance, summing times, and awarding points for race classification. Ties in a standing are distinct from a draw in a single Game and need their own rules. Configuration placement and whether a competition can have multiple concurrent standings remain open.
- A standing compares its primary criterion, followed when needed by an ordered list of applicable tie-breakers, such as goal difference, goals scored or head-to-head results. Competitors still equal after those criteria share a sport-ranking position; display order does not break the tie. If qualification requires a unique rank within a Group or on a single-sport transition, apply the effective CompetitionSport tie-resolution method, such as `sportsmanshipPoints`, then `drawLots` if still tied. A multi-sport transition uses its explicit `drawLots` method for a remaining tie in the combined candidate order. A `StageTransition` may override the within-Group tie-break order and the across-Groups candidate order independently. Head-to-head results can only compare Competitors who played within the same Group; across-Groups comparison requires criteria applicable to all candidates.
- An interim standing may use completed, valid results and must indicate when relevant Games remain unprocessed. Missing or incomplete results are not treated as zero or draws. Group standing finality is derived from the schedule, valid results and the resolution of aborted Games. Group-rank qualification waits for final standings in every listed source Group; see the [QualificationRule finality rule](Domain-model#qualificationrule--agreed-json-properties).
- Distinguish an absent result from a valid result and an exceptional outcome, such as did not start, did not finish or disqualification. An absent result is neither zero nor a draw; an exceptional outcome is not an ordinary numerical score, although recorded performance can be retained. Game lifecycle status is separate from the result status of each participant or side: in one race, some participants may finish while others withdraw. Applicable rules determine allowed exceptional outcomes and their effects on game outcomes and standings; the schema and configuration placement remain open.
- The applicable rules define a minimum result and may allow additional detail. If a selected standing or tie-break rule requires extra detail, that data must be present for that calculation; missing values are not silently treated as zero. Related details and totals must be consistent.
- `Game` records the actual result and status. Games in `canceled` or `aborted` are excluded from standing calculations. Game outcome interpretation and standing calculation use applicable rules; a standing is not stored as a second source of truth on each Game. Defaults are useful, and different competitions may need different standing rules, such as football 3/1/0 or 2/1/0. Not all sports use win/draw points.
- **Open:** where result and outcome rules are configured; the precise schema for SportVariant criterion capabilities/defaults and tie-resolution methods, required CompetitionSport standing configuration and StageTransition order overrides; and how changes affect historical standings. Existing SportVariant rule immutability remains in force for rules defined on it.

The result definition must specify measurement type, unit and precision; never store ambiguous "points" or "time" without their meaning. Prefer exact integer units where suitable, such as elapsed milliseconds. Support multiple measurements when necessary, rather than forcing every result into one scalar.

Examples:

- Football goals decide the game; a separate rule might award 3/1/0 league points.
- Chess records a win, draw or loss; standings may award 1/0.5/0. A measured numeric score is not required to describe the game outcome.
- Padel uses hierarchical points, games and sets. Winner determination needs those rules, not just "highest points wins".
- Sjoelen compares points, often by a configured sum or best attempt.
- A time trial compares elapsed time, normally lower is better.
- Formula 1 has a race classification, which must account for completed distance/laps, penalties and statuses. Championship points are a separate mapping from classification.
- Cycling stages can use stage classification, whereas a general classification aggregates adjusted elapsed times. One does not replace the other.

Define ties, permitted draws, incomplete results, disqualification, withdrawal/non-finish and penalties explicitly for the applicable variant. A missing result is not zero; a non-finisher is not automatically assigned an ordinary elapsed time. Result statuses and any manual adjudication must have validated, auditable meaning.

## 4. Catalogue examples

These are starter definitions, not exhaustive governing-body rules. Numbers and rule profiles must be chosen for the intended format, age group and organisation.

| Sport | Example variant | Interaction mode | Entry and game composition | Recorded result / game outcome | Separate standing rule example |
|---|---|---|---|---|---|
| Football | Standard eleven-a-side | `headToHead` | Team; one entry per side, normally 11 active players per team. | Goals per side, optionally by period; win/draw/loss. | League points, then configured tie-breakers. |
| Chess | Individual game | `headToHead` | Person; 1 vs 1. | Win/draw/loss, with optional clock information. | 1/0.5/0 points and configured tie-breakers. |
| Shuffleboard / sjoelen | Dutch shuffleboard, individual attempts | `performanceComparison` | Person; one or more entries in a session, each with its own attempts. | Points per attempt; configured sum/best result, higher is better. | Aggregate or best performance across sessions. |
| Speed skating | Long-track distance / time trial | `performanceComparison` | Person; individual results, often two skaters scheduled in a heat. | Elapsed time over a defined distance; lower is better. | Best time or a separately defined multi-distance scoring system. |
| Speed skating | Short-track mass-start race | `fieldContest` | Person; multiple entries in a race. | Finish classification, elapsed time and race statuses/penalties. | Qualification positions or points across races. |
| Speed skating | Short-track team relay | `fieldContest` | Team; multiple team entries, each with its own relay roster. | Team finish classification and race statuses/penalties. | Team qualification positions or points across races. |
| Formula 1 | Grand Prix race | `fieldContest` | Person (driver); multiple entries, with constructor/team affiliation. | Official ordered classification using laps/distance, timing, penalties and status. | Points by race position; constructor aggregation is an additional rule. |
| Formula 1 | Qualifying session | `performanceComparison` | Person (driver); multiple entries, each with timed laps. | Valid lap times and phase progression; lower is better. | Session classification determines starting order, not necessarily championship points. |
| Cycling | Individual time trial | `performanceComparison` | Person; independently timed entries over a defined course. | Adjusted elapsed time; lower is better. | Time ordering or contribution to stage-race general classification. |
| Cycling | Road race / mass-start stage | `fieldContest` | Person; multiple riders, with optional team affiliation. | Finish order and elapsed time, including bunch timing and penalties where applicable. | Race points or cumulative adjusted time across stages. |
| Cycling | Team time trial | `performanceComparison` | Team; each team produces a result with a defined rider roster. | Team time, including which rider's finish determines it. | Team time ordering; individual attribution requires explicit rules. |
| Padel | Singles (1 vs 1) | `headToHead` | Person; one entry per side. | Points/games/sets; winner by the chosen match rules. | Match wins/points and configured tie-breakers. |
| Padel | Doubles, fixed pairs (2 vs 2 players) | `headToHead` | Team; one pair entry per side, two active players per pair. | Points/games/sets; result belongs to each pair. | Pair standings. |
| Padel | Doubles, rotating partners | `headToHead` | Person; two entries per side, partners assigned per game. | Side points/games/sets; explicit attribution to each person. | Individual standings under the chosen attribution rule. |
| Hockey | Field hockey, standard teams | `headToHead` | Team; one entry per side, normally 11 active players per team. | Goals by period; configured draw or tie-resolution rules. | League points and configured tie-breakers. |

**Terminology assumptions:** "shuffleboard" here means Dutch sjoelen, not table shuffleboard, which can itself be head-to-head. "Hockey" means field hockey; ice hockey needs its own definition/rules. Padel singles is included as a requested format, without claiming it is the standard official doubles format. Formula 1 is shown as the requested catalogue name; whether it should instead be a motorsport variant is a naming decision for discussion.

## 5. CompetitionSport and game relationships

```text
Shared admin-managed catalogue
  Sport
    └─ SportVariant (reusable definition)

Association
  └─ Competition (one competitor kind)
       └─ CompetitionSport (selected variant)
            ├─ CompetitionField
            └─ Game
                 ├─ GamePlace (entry participation; side when head-to-head)
                 └─ recorded results
```

- `CompetitionSport` selects exactly one variant belonging to its selected sport. A Competition may select each SportVariant at most once (unique `competitionId` + `sportVariantId`); different variants of one Sport may both be selected. Its agreed base JSON properties are `id`, `competitionId`, `sportVariantId` and `isArchived`; no effective-rule snapshot or revision/version metadata is currently required because used variant rules are immutable.
- League defines the set of Sports through `sportIds`. A competition selects one or more non-archived sport variants through `CompetitionSport`, covering every League sport without introducing another sport. These may be variants of the same sport or different League sports; no new Sport or SportVariant is created by that selection. A different set of sports requires a new League; League does not store variant IDs. Existing CompetitionSports may continue referencing an archived variant.
- An archived Sport cannot be added to a new League and its variants cannot be newly selected for a CompetitionSport. Existing CompetitionSports remain usable. A League that includes the archived Sport remains intact, but cannot create a new Competition while its required Sport cannot be selected. Archiving the Sport does not change the `isArchived` status of its variants; after the Sport is reactivated, each variant's own status applies.
- At creation, a Competition and its initial CompetitionSport selections must be created atomically, covering every League sport. Before removing or archiving the last active selection for a sport, add another active selection first or replace it atomically, preserving sport coverage and historical references.
- Any competition-specific rules beyond variant selection, and whether/how overrides work, remain to be designed. A different interaction mode or competitor kind requires another variant, not an arbitrary override.
- Once a SportVariant is referenced by any CompetitionSport, its rule definition cannot be edited or overwritten. A changed rule set is a new SportVariant identity; name and description corrections are still allowed. Archiving prevents new selection but does not invalidate existing references. Direct database changes must also respect the rule immutability invariant.
- Each game selects exactly one `CompetitionSport`; scheduling, entry validation and result processing use that selection consistently.
- Head-to-head games validate two sides and their entry counts; performance-comparison and field-contest games validate their own entry counts and per-entry results. A place cannot appear twice in the same game.
- Scheduling policies such as round-robin, knockout, games-per-entry, heats and cyclic partner rotation are separate from interaction mode. "All in one game" is a scheduling choice, not sufficient to identify a race versus independent performance.
- Scheduling must also respect the existing category eligibility rules for fields and referees.
- A multi-sport competition may select several variants, but all must accept its one competitor kind. Cross-sport standings require an explicit comparable points/ranking rule; raw goals, times and finish positions cannot be added together.

### Dynamic partners and competition formats

**Confirmed requirement:** a competition may have individual PersonCompetitors who play in temporary doubles sides. After each `GameRound`, those sides can be dissolved and new partners/opponents assigned using performance and participation history. The competitor identities and their individual standings remain unchanged.

| Concept | Responsibility |
|---|---|
| SportVariant | Defines legal game composition, e.g. padel with two PersonCompetitors per side. Placement of result rules remains open. |
| Competition format | Defines how games follow one another: court movement, ladder movement, partner/opponent selection and any repeated-partner constraints. |
| `GameRound` | A numbered batch of games within the relevant poule/structure scope, used as a reassignment boundary. Not the existing structural `Round`, which is a qualification/bracket stage. Games need not all start simultaneously. |
| Game side | Records the actual people grouped together in one game, not a persistent team entry. |
| Generation logic | Uses configured policies, completed results, standings and partner/opponent history to produce the next game round in ts-sports. Generated assignments are retained as game data. |

**Scheduling boundary is a competition-format setting, not a SportVariant property:**

| Scheduling policy | When assignments are determined |
|---|---|
| At the start of a structural `Round` | Generate the round's schedule up front, including its game rounds and side assignments. This applies to formats whose scheduling inputs are already known, such as a predefined round-robin or partner rotation. |
| Per `GameRound` | Generate the next game round using the required results/history from preceding game rounds. This is required for the individual-entry king-of-the-court format described here. |

For an upfront bracket schedule, unresolved qualifying competitors may remain represented by structural places; recording the schedule does not imply that their identities are already known. For per-game-round planning, the number of game rounds, time slots or available courts may be configured up front, but actual partner/opponent/court assignments are determined incrementally. Ladder formats use the boundary required by their configured rules; the format name alone does not select it.

Examples:

- **Padel king-of-the-court with individual entry:** players play doubles; a configured policy moves players between courts based on results and splits/recombines pairs for the next game round, using performance and history. This is one supported competition-format use of the rotating-person doubles variant, not a new interaction mode. Other king-of-the-court rules may keep pairs together; the name alone does not determine the policy.
- **Ladder tournament (ladder-toernooi):** a configured ladder policy changes positions and determines subsequent games. In court-based ladders, the ladder configuration numbers its courts consecutively from `1` (highest). The same court may have a different number in another ladder. In the individual-entry doubles format discussed here, the policy also reassigns partners after each game round. Ladder formats may alternatively use singles or fixed pairs; "ladder" does not intrinsically require changing teams.

In the individual-entry ladder format with a deciding final Game, preceding results can feed next-round planning without counting toward a cumulative Group standing. The organizer can designate the last `GameRound` during the competition, before that round starts; this designation belongs to the competition format, not the SportVariant. No subsequent regular round is generated. In a court-based ladder, the ladder number of the court actually played on determines the ranking position, so the Game played on court number `1` in the last round is decisive for the winner. The winner can be confirmed before the full ranking is final; that ranking requires valid final results or explicit resolutions for all relevant Games in the last round. See [ladder planning and final outcome](Domain-model#subdomain-3--game-details). Both members of the winning side share the win. If one individual overall winner is required, the SportVariant must define an explicit selection rule, separate from the shared Game outcome.

The final ranking of a court-based ladder orders Competitors first by the ladder number of the court actually played on, then by the outcome on that court. Doubles partners share their rank; in an allowed draw, both sides on the court share a rank. A draw on court `1` in the last round gives both sides first place and does not prevent the ranking from becoming final. It produces no separate ladder winner without a deciding rule established in advance, and does not promote the winner of court `2`.

A doubles ladder format can use least-played-with partner rotation for every new `GameRound`, including the last. After court assignment, choose the valid pairing on each court that minimizes prior games played as partners in that ladder. The policy belongs to the competition format and does not affect standings.

For per-game-round planning, before generating the next game round, all results required by its policy must be finalized, or the policy must explicitly define how unresolved games are handled. Specify performance inputs (last round or cumulative), history scope, tie-breakers, court/ladder movement, byes/absences and whether avoiding repeated partners/opponents is a hard constraint or preference. If constraints cannot be satisfied, report that explicitly rather than silently violating them.

Preserve each played game's side membership and result attribution. Reassignment creates new game sides; it must never modify historical games, create TeamCompetitors for temporary pairs, or regenerate already assigned games silently. Record the applied policy/configuration and input boundary so assignments can be explained; randomized selection needs a retained seed if reproducibility is required.

## 6. Administration and invariants

Confirmed responsibilities:

- **Catalogue administrator:** creates and maintains Sport and SportVariant definitions on request.
- **Competition configurator:** selects one or more existing active variants and configures the competition format and permitted overrides.

Detailed lifecycle workflow (schema still to be designed):

1. Create a shared catalogue Sport with an unambiguous name and optional description.
2. Add a variant, choosing interaction mode and participation composition.
3. Define result measurements, game outcome rules, the SportVariant's explicit `standingCriteria` allowlist, and optional default within-Group and across-Groups orders.
4. Validate the complete definition before making it selectable; archived sports/variants cannot be selected for new competition configurations.
5. Create a CompetitionSport selecting its variant; initialize its required standing configuration from variant defaults, or require the consumer to supply the configuration when defaults are absent. The consumer may customize the configuration per CompetitionSport.
6. Preserve historical rules by prohibiting rule edits to variants already referenced by CompetitionSports; create a new variant ID for rule changes and archive the old definition instead of deleting it. Name and description may still be corrected.

Validation must reject incompatible combinations with explicit errors: team roster rules on person entries, opposing-side settings on performance-comparison/field-contest formats, invalid competitor counts/bounds, undefined time units, unsupported calculation strategies, and a variant whose competitor kind conflicts with its competition. Catalogue references are shared, not restricted by association ownership.

A competition rules change requires an explicit validated operation, not automatic default propagation. Once games/results exist, it must either be rejected or follow a deliberate migration/revalidation workflow; it must never silently reinterpret history.

## 7. Supporting prior art and intentional differences

Inspected local source corresponds to:

- [ngx-sport Sport](https://github.com/thepercival/ngx-sport/blob/master/src/sport.ts), [SportVariant](https://github.com/thepercival/ngx-sport/blob/master/src/sport/variant.ts), [CompetitionSport](https://github.com/thepercival/ngx-sport/blob/master/src/competition/sport.ts) and [GameMode](https://github.com/thepercival/ngx-sport/blob/master/src/planning/gameMode.ts).
- [php-sports Sport](https://github.com/thepercival/php-sports/blob/master/domain/Sport.php) and [php-sports-helpers GameMode](https://github.com/thepercival/php-sports-helpers/blob/master/domain/GameMode.php).

Both inspected libraries use `single`, `against` and `allInOneGame` modes and put a team flag and mode defaults on Sport. The PHP Sport also contains sport-specific scoring defaults. CompetitionSport already demonstrates the useful separation between reusable sport data and competition configuration.

In ngx-sport, `CompetitionSport` carries default ranking points and a points-calculation mode. Its round-specific `AgainstQualifyConfig` is initialized from those defaults for a first round or copied from a previous configuration; a separate round-specific `ScoreConfig` configures score direction, maximum and optional sub-scores. Ranking calculations use game scores and the applicable configuration. These are legacy implementations, not the new schema: typed measurements, result statuses and a general race-classification model still need to be designed.

This model moves participation to variants and distinguishes interaction from scheduling; scoring and standing rule placement remains open. There is **no automatic one-to-one migration**: `against` suggests `headToHead`, but `single`/`allInOneGame` require examining the actual rules to choose between `performanceComparison` and `fieldContest`.

### Internet sources supporting the distinctions

- [FIDE Laws of Chess, Article 1.1](https://handbook.fide.com/chapter/E012023): chess is played between two opponents, supporting the head-to-head example.
- [Time trial overview](https://en.wikipedia.org/wiki/Time_trial): independently timed individual or team efforts versus mass-start formats.
- [Long-track speed skating overview](https://en.wikipedia.org/wiki/Long_track_speed_skating): timed performances over a set distance; sharing a heat does not by itself define a two-sided match.
- [Racing overview](https://en.wikipedia.org/wiki/Racing): racing encompasses several arrangements, so the word "race" alone does not identify a contest mode.

These sources support the examples, not an authoritative three-mode domain standard. The interaction modes are this project's design choice.

## 8. Discussion points before implementation

- Define detailed authorization for shared catalogue administration and consumer selection.
- Confirm catalogue naming, especially sjoelen/table shuffleboard, field/ice hockey, and Formula 1 versus motorsport.
- Decide which initial variants and calculation strategies are required first. Catalogue examples are not a claim that every governing-body ruleset is already supported.
- Specify the initial king-of-the-court and ladder policies, including performance/history inputs and partner reassignment constraints. Individual-entry dynamic doubles is a confirmed requirement.
- Define the supported extent of competition overrides and the rules-change policy before publishing an API contract.

Other domain entities still need their own complete definitions. This proposal covers Sport, SportVariant and their directly dependent rule/configuration concepts first; it does not claim to finish the entire domain model.
