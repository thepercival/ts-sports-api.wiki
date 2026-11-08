# Sport definition — proposal

**Status: agreed domain direction; detailed rule schemas and API contract remain to be designed, not implemented.** This page expands the first entity in the [Domain model](Domain-model). The existing libraries are supporting references, not constraints.

## 1. What is a Sport?

A `Sport` is a named, reusable definition of a sporting activity or game, such as football, chess, padel or cycling. It describes what the activity is and owns its supported `SportVariant` definitions. It is not a competition, a scheduled game, a participant or a ranking.

All sport-dependent functionality starts from a selected variant: participant validation, scheduling, result recording, winner determination and standings calculation. The sport name alone is insufficient to select these rules.

**Agreed: do not give Sport a fixed interaction mode, `team` flag or scoring algorithm.** Those properties belong to its variants. Speed skating, for example, supports both performance comparison and field contests.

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

## 3. Proposed entities and rule definitions

### Sport

| Property | Definition |
|---|---|
| `id` | Immutable identity of this sport definition. |
| `associationId` (scope proposal) | Organizational owner under the association-owned catalogue option, not an application tenant identifier; shared catalogue ownership remains to be decided. |
| `code` | Stable machine-readable key, unique within its association; not a hard-coded enum of known sports. |
| `name` | Human-readable name. |
| `description` | What the activity means, including terminology that could otherwise be ambiguous. |
| `status` | `active` or `archived`; archiving prevents new selection without destroying history. |
| `defaultVariantId` | Optional convenience default pointing to an active variant of this sport. It does not restrict the other supported variants. |

Sports and sport variants are configured by an authorized catalogue administrator, who can add definitions when requested. Competition configuration selects existing active variants; it does not create or redefine catalogue rules. Catalogue administration is a distinct capability, not automatically granted to every competition consumer.

The current association-owned catalogue fields above are still a scope proposal. Whether administrators maintain one shared read-only catalogue for consumers or association-owned catalogues remains to be decided; a shared catalogue would require explicitly updating the catalogue ownership/API rules. An application may use multiple associations and manages its own usage boundaries; association ownership must not be interpreted as a one-application tenant restriction. No additional write permission is implied.

### SportVariant

A `SportVariant` is a reusable, named ruleset for playing a sport in a particular format. It belongs to exactly one `Sport`. A sport has one or more variants before it can be selected for competition use.

| Property | Definition |
|---|---|
| `id`, `sportId` | Immutable variant identity and owning sport. |
| `code`, `name`, `description` | Stable key unique within the sport, display name and precise description of this format. |
| `revision`, `status` | Rules revision and `draft`, `active` or `archived` lifecycle. |
| `interactionMode` | One of the three modes defined above. |
| `participation` | Entry kind, game-side composition and, where relevant, team roster rules. |
| `resultDefinition` | What results are recorded, with units, precision and phases/attempts. |
| `outcomeRules` | How a game's results determine its winner, positions, ties and exceptional outcomes. |
| `defaultStandingRules` | Optional defaults for comparing/aggregating results across games. |

`participation`, `resultDefinition`, `outcomeRules` and `defaultStandingRules` are rule/value definitions, not necessarily separately persisted entities. They must select supported, validated ts-sports calculation strategies; administrators cannot supply executable code or arbitrary formulas.

### Participation definition: entries, sides and players are different

- **Entry**: a `Competitor` in the competition, referring to a `Person` or `Team`.
- **Side**: an opposing unit in a head-to-head game, containing one or more entries. Its membership belongs to that game; it is not automatically a persistent `Team`.
- **Player/roster member**: a person playing for a team entry. Roster size is not the number of competitor places.

Proposed participation fields:

| Field | Meaning |
|---|---|
| `competitorKind` | `person` or `team`, consistent with the competition's homogeneous competitor collection. |
| `entriesPerSide` | Required bounds for each of the two sides in `headToHead`; absent in the other modes. |
| `entriesPerGame` | Required bounds for `performanceComparison` and `fieldContest`; absent in `headToHead`, where the side counts determine the total. |
| `playersPerTeamInPlay` | Optional bounds for active players per team entry; distinct from the registered roster and absent for person entries. |
| `rosterSize` | Optional registered team size bounds, where a roster is supported. |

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
Association
  ├─ Sport
  │    └─ SportVariant (versioned reusable definition)
  └─ Competition (one competitor kind)
       └─ CompetitionSport (selected variant revision + effective rules)
            ├─ CompetitionField
            └─ Game
                 ├─ GamePlace (entry participation; side when head-to-head)
                 └─ recorded results
```

- `CompetitionSport` selects exactly one variant revision belonging to its selected sport, and keeps the effective participation/result/outcome/standing rules for this competition.
- A competition selects one or more active sport variants, represented by one or more `CompetitionSport` configurations. These may be variants of the same sport or different sports; no new Sport or SportVariant is created by that selection.
- Variant defaults are copied into an explicit effective configuration. Competition overrides are allowed only within constraints declared by the variant; a different interaction mode or competitor kind requires another variant, not an arbitrary override.
- Existing competitions must not change when an administrator edits a reusable definition. Use immutable activated revisions plus a retained effective configuration. Keep the variant identity and revision for provenance.
- Each game selects exactly one `CompetitionSport`; scheduling, entry validation and result processing use that selection consistently.
- Head-to-head games validate two sides and their entry counts; performance-comparison and field-contest games validate their own entry counts and per-entry results. A place cannot appear twice in the same game.
- Scheduling policies such as round-robin, knockout, games-per-entry, heats and cyclic partner rotation are separate from interaction mode. "All in one game" is a scheduling choice, not sufficient to identify a race versus independent performance.
- Scheduling must also respect the existing category eligibility rules for fields and referees.
- A multi-sport competition may select several variants, but all must accept its one competitor kind. Cross-sport standings require an explicit comparable points/ranking rule; raw goals, times and finish positions cannot be added together.

### Dynamic partners and competition formats

**Confirmed requirement:** a competition may have individual PersonCompetitors who play in temporary doubles sides. After each `GameRound`, those sides can be dissolved and new partners/opponents assigned using performance and participation history. The competitor identities and their individual standings remain unchanged.

| Concept | Responsibility |
|---|---|
| SportVariant | Defines legal game composition and results, e.g. padel with two PersonCompetitors per side. |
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
- **Ladder tournament (ladder-toernooi):** a configured ladder policy changes positions and determines subsequent games. In the individual-entry doubles format discussed here, it also reassigns partners after each game round. Ladder formats may alternatively use singles or fixed pairs; "ladder" does not intrinsically require changing teams.

For per-game-round planning, before generating the next game round, all results required by its policy must be finalized, or the policy must explicitly define how unresolved games are handled. Specify performance inputs (last round or cumulative), history scope, tie-breakers, court/ladder movement, byes/absences and whether avoiding repeated partners/opponents is a hard constraint or preference. If constraints cannot be satisfied, report that explicitly rather than silently violating them.

Preserve each played game's side membership and result attribution. Reassignment creates new game sides; it must never modify historical games, create TeamCompetitors for temporary pairs, or regenerate already assigned games silently. Record the applied policy/configuration and input boundary so assignments can be explained; randomized selection needs a retained seed if reproducibility is required.

## 6. Administration and invariants

Confirmed responsibilities:

- **Catalogue administrator:** creates and maintains Sport and SportVariant definitions on request.
- **Competition configurator:** selects one or more existing active variants and configures the competition format and permitted overrides.

Detailed lifecycle workflow (schema still to be designed):

1. Create an association-owned Sport with an unambiguous name and description.
2. Add a draft variant, choosing interaction mode and participation composition.
3. Define result measurements, game outcome rules and optional standing defaults.
4. Validate the complete definition before activation; only active revisions can be selected for new competition configurations.
5. Create a CompetitionSport with its selected revision and validated effective rules.
6. Make rule changes as new revisions; archive definitions instead of deleting anything referenced by competitions.

Validation must reject incompatible combinations with explicit errors: team roster rules on person entries, opposing-side settings on performance-comparison/field-contest formats, undefined time units, unsupported calculation strategies, and a variant whose competitor kind conflicts with its competition. Under the current association-owned catalogue proposal, referenced sports/variants must belong to the same association as the competition.

A competition rules change requires an explicit validated operation, not automatic default propagation. Once games/results exist, it must either be rejected or follow a deliberate migration/revalidation workflow; it must never silently reinterpret history.

## 7. Supporting prior art and intentional differences

Inspected local source corresponds to:

- [ngx-sport Sport](https://github.com/thepercival/ngx-sport/blob/master/src/sport.ts), [SportVariant](https://github.com/thepercival/ngx-sport/blob/master/src/sport/variant.ts), [CompetitionSport](https://github.com/thepercival/ngx-sport/blob/master/src/competition/sport.ts) and [GameMode](https://github.com/thepercival/ngx-sport/blob/master/src/planning/gameMode.ts).
- [php-sports Sport](https://github.com/thepercival/php-sports/blob/master/domain/Sport.php) and [php-sports-helpers GameMode](https://github.com/thepercival/php-sports-helpers/blob/master/domain/GameMode.php).

Both inspected libraries use `single`, `against` and `allInOneGame` modes and put a team flag and mode defaults on Sport. The PHP Sport also contains sport-specific scoring defaults. CompetitionSport already demonstrates the useful separation between reusable sport data and competition configuration.

This proposal retains that separation but deliberately moves participation and rules to variants and distinguishes interaction from scheduling. There is **no automatic one-to-one migration**: `against` suggests `headToHead`, but `single`/`allInOneGame` require examining the actual rules to choose between `performanceComparison` and `fieldContest`.

### Internet sources supporting the distinctions

- [FIDE Laws of Chess, Article 1.1](https://handbook.fide.com/chapter/E012023): chess is played between two opponents, supporting the head-to-head example.
- [Time trial overview](https://en.wikipedia.org/wiki/Time_trial): independently timed individual or team efforts versus mass-start formats.
- [Long-track speed skating overview](https://en.wikipedia.org/wiki/Long_track_speed_skating): timed performances over a set distance; sharing a heat does not by itself define a two-sided match.
- [Racing overview](https://en.wikipedia.org/wiki/Racing): racing encompasses several arrangements, so the word "race" alone does not identify a contest mode.

These sources support the examples, not an authoritative three-mode domain standard. The interaction modes are this project's design choice.

## 8. Discussion points before implementation

- Confirm shared versus association-owned catalogue scope and the corresponding administration/API authorization boundary.
- Confirm catalogue naming, especially sjoelen/table shuffleboard, field/ice hockey, and Formula 1 versus motorsport.
- Decide which initial variants and calculation strategies are required first. Catalogue examples are not a claim that every governing-body ruleset is already supported.
- Specify the initial king-of-the-court and ladder policies, including performance/history inputs and partner reassignment constraints. Individual-entry dynamic doubles is a confirmed requirement.
- Define the supported extent of competition overrides and the rules-change policy before publishing an API contract.

Other domain entities still need their own complete definitions. This proposal covers Sport, SportVariant and their directly dependent rule/configuration concepts first; it does not claim to finish the entire domain model.
