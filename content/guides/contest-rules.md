# Contest scoring, grouping and winner rules

The glossary is published as `qaragon://guides/domain-language` and maintained in `docs/domain-language.md`. This guide explains the rules and distinguishes them from current implementation support. API schemas describe field shapes; they do not replace these business meanings.

## Establish the mechanic before assessing configuration

For each setting, establish its intended effect, its scope, the Contest type's support and the behavior a test must demonstrate. An ignored field is evidence of a support gap; it does not establish that the setting is unsuitable for that mechanic. Conversely, a shared create field being accepted does not prove a type implements its effect.

Grading, score adjustment, ranking, tie-breaking, winner selection and reward fulfillment are separate decisions. Preserve their meanings when deciding which controls to expose. A hosted Game may define its own team outcome above a primitive's native result.

## Pre-enrollment admission

Pre-enrollment uses the shared admission rules for every Contest type. Before recording registration, check Space access and membership, creator blocks, mandatory experience qualification and the tenant-enabled configured eligibility rules. The enrollment window and the requirement for the Contest to use enrollment also apply. Registration does not require an existing enrollment; actual participation still does unless the experience supplies an enrollment exemption.

Core accepts a schedule change for a Contest with pre-enrollment when the request arrives at least five minutes before the saved enrollment deadline and the proposed schedule is valid. Moving the start preserves the enrollment opening time and the configured gap between enrollment close and play start. Changing only the end leaves the window in place. Code Swap forms rooms at the saved enrollment deadline.

The `member_can_enroll` advisory uses the same access and eligibility decision as the enrollment endpoint. A rejected registration creates no enrollment and cannot enter a downstream enrolled roster, such as Code Swap room formation. Enrollment remains separate from accepted participation: registering does not bypass the existing first-submission admission check or establish durable entry.

Enrollment and submissions resolve their Participation Space through `contests.HostingService`. An explicit `space_id` requires an accepted, participation-enabled hosting in the requesting tenant’s Space and Venue; omission selects the Contest’s home Space. Eligibility and access are evaluated through the resolved Participation Space without changing the Contest’s own Space.

One enrollment is stored per identity and Contest, with its Participation Space and identity tenant. Retrying in the same Space returns that record; a different Space requires withdrawal first. Code Swap preparation retains that Space and tenant on Participation. The Contest owner may read its full roster across accepted hostings; a hosting tenant cannot read other tenants’ enrollments. Room reads resolve the caller’s hosting before accessing Contest-owned mechanics. Reminder recipients are evaluated in their own tenants and routed only to their respective tenant webhooks. Withdrawal removes only the caller’s tenant-scoped registration and remains possible after revocation.

Core’s shared `HostingService` also resolves the Participation Space from a saved enrollment. Shared `ParticipationService` owns preparing Participation from recorded enrollments and Contest-owner-authorized Participation reads/result updates across tenants. Contest types reuse these operations while retaining their own mechanics and visibility rules.

## Submission zones

Creators and tenants can set `zone_advantage` when creating a Quiz, Moment, Prediction, Word Chain or Word Reveal. Omitting it or setting it to zero leaves the earned score unchanged. Other types retain their own scoring rules.

Zones compare authoritative submission timestamps at microsecond precision within the same Contest group. A participant's personal start time and queue-processing duration do not determine their zone. With one group, the comparison includes the whole Contest. With several groups, each group's turnout and submission times determine only that group's zone boundaries.

Adding, removing or changing submissions in group B must leave group A's zone assignment and deductions unchanged. This applies to both system and open grouping. Global leaderboard positions may still change as results from other groups enter the leaderboard.

Zone Advantage controls the strength of the deduction configuration. It does not configure ranking tie-breakers. Setting it to zero disables zone deductions while leaving the applicable ranking rule intact.

The configuration uses green/blue/orange/red bands of 30%/20%/20%/30%. Deductions are generated from Zone Advantage and the number of scorable items (questions, selected Prediction items or board answers): `ceil(zone_index × zone_advantage × 100 / item_count)`, with indices 0–3. Non-green deductions are capped at 32%; if orange exceeds 25%, red uses the orange deduction. Small-group rounding and equal submission timestamps use the existing boundary algorithm. The group-scope correction preserves that algorithm.

The deduction is a proportion of the earned percentage score:

```text
zone deduction = raw percentage score × zone deduction percentage / 100
adjusted percentage score = raw percentage score − zone deduction
```

Raw earned points remain available in the result. Zone Advantage can allow someone with fewer correct answers to outrank a later submitter; it does not guarantee a fixed number of wrong answers will still win.

For example, these two entries belong to a larger group:

| Participant | Raw score | Zone deduction rate | Adjusted score |
| --- | --- | --- | --- |
| Alice | 80% | 0% | 80% |
| Bob | 90% | 20% | 72% |

Alice ranks above Bob on adjusted score. No tie-break is needed for these entries. Another group's earlier submissions must not move Alice or Bob into different zones.

## Contest content snapshots

Core saves a fixed copy of the playable content on each Quiz, Moment, Prediction, Word Chain and Word Reveal Contest. A creator can edit, reuse or delete the original without changing existing Contests.

## Quiz and Moment question sheets

Shared question search, topics, difficulty counts, community sheets and Daily Quiz selection use only public questions in the current tenant. Owners retain access to their private questions in their library. A community sheet saves a copy for its creator. Later changes to the question bank leave that copy intact.

Only the owner can host a Contest using a question sheet, even when the sheet is public. The snapshot preserves question order, media references, options, solutions and point values. Cancellation and completion leave the library unchanged.

A Moment sheet requires an image or video on every question. The creator can preview answers before play. Shared sheet previews hide the key from other members. The Contest view hides answers from players until Core records closure, including any time spent waiting for accepted submissions to finish.

Grade each question once. If a submission contains more than one answer for a question number, use the last answer for both the score and the graded sheet. Ignore answers for question numbers outside the sheet. An unanswered question earns zero points.

## Prediction grading in Core

In the approved Core design, Prediction slips are private to the creator. Only the owner can host with a slip. Hosting requires an explicit creator identity even when the owner also owns the tenant. Creators may save incomplete slips. Hosting requires at least one event and at least one selected question per event. Participants play from the saved Contest snapshot.

Creators can close submissions before or at the earliest selected event start. The limit covers both provider and custom events. Apply it when creating a Contest and when rescheduling against the saved Contest events.

Provider events supply their approved outcomes to each Contest using them. During migration, automatic approval stays off. A verified Qaragon operator approves shared provider results manually. Changing an approved outcome before grading clears its approval. The corrected outcome needs fresh approval. Each hosted custom event needs an explicit end after its start, including template events. Only the Contest creator can enter and confirm its outcome, once the Contest has closed and that event has ended. Final grading waits for closure and all required outcomes. Editing or deleting the slip leaves the saved choices and result entry intact.

On a closed or completed Prediction Contest, the creator can read each custom event’s saved result and confirmation status on the Contest slip. Participants receive the answer key after completion. Provider review stays separate from creator confirmation.

After submissions close, Core schedules one lookup per shared fixture for ten minutes after the fixture ends. Unfinished fixtures and failed lookups get ten retries at ten-minute intervals. Exhausted retries leave an unapproved `no_result` for operator review. A provider response cannot replace a result already entered.

Provider-only Contests refresh provisional standings every ten minutes after submissions close until settlement or cancellation. A failed lookup leaves the last successful scoreboard in place. A refresh uses the same saved selections and evaluator as final grading. It can update the scoreboard and notify subscribers, but cannot approve an outcome or award rewards.

Use the last choice for each event and item in the Contest snapshot, including its Double Up selection. Apply approved outcomes to the original event and item identities. Look up the selected option by index in the saved options. Use its saved point value and display text. A normal correct choice earns its points and a normal wrong choice earns zero.

Double Up applies only when the creator allows it for the item and the participant chooses it. For a 3-point choice the player earns 6 points if correct or loses 6 if wrong. Unanswered and unresolved items contribute zero. Both live and final grades add the signed points shown on the participant’s graded slip.

Use the slip’s maximum for everyone. Sum the highest option value on each selected item, doubling it wherever the creator allows Double Up. A player’s decision to use Double Up changes only their earned points. Keep the signed total and floor its percentage at zero before applying zone deductions, ranking and participation points. A player who finishes with −6 points retains that score and earns 0% plus the two base participation points.

## Ranking and winning places

Quiz, Moment, Prediction, Word Chain and Word Reveal share the same four steps.

1. Grade the submitted answers using the game’s rules. Retain the raw points and earned percentage.
2. Apply the saved submission-zone deduction, if configured, within each recorded Contest group.
3. Rank by adjusted percentage descending, then server acceptance time in microseconds ascending, then Contest submission number ascending. Save both the distinct group rank and the Contest global rank, including for grouped word games. Use full precision to rank and round final percentages to at most three decimal places.
4. Settle the main reward for each participant whose group rank is within `winners_per_group`, including a participant with a zero score. Positional rewards use the same saved group rank.

For example, three groups with two winning places each can have six main winners. A group with one participant awards one place. Live Prediction uses the same adjustment and ranking as final results. Only final settlement records rewards and participation points.

## Participation points

Each actual participant earns 2 base points at settlement. Enrollment alone earns nothing. A scored participation earns up to 8 additional points from the raw performance percentage and the participant’s submission zone.

```text
participation points = 2 + 8 × (raw percentage / 100) × zone multiplier
```

The multiplier is 1 with zones disabled or in Green, 0.75 in Blue, 0.5 in Orange and 0.25 in Red. Round the final points to three decimal places. For example, a 90% score in Red with a 20% deduction ranks at 72% and earns 3.8 points. Participation points contribute to cumulative standings. Contest winners and positional rewards still follow the Contest’s own rules.

Creative uses the judging method’s unrounded percentage. Vote and Code Swap have no individual percentage and award 2 points per participant. Previously completed Contests retain their recorded results.

## Bonus rewards

A Contest offers exactly one main reward (`awarded_to: contest_winners`). Its winners follow the game’s existing rules and winners per group. An additional positional reward (`awarded_to: group_positions`) goes to every Participation whose final saved group rank appears in its list. MC/Quiz/Moment, Prediction, Guess and Creative assign positions. Code Swap and Vote support the main reward.

A blank bonus name becomes **Bonus Reward**. Core records all earned rewards at completion and exposes them on the Participation. Winner history and tournament advancement use the Contest winner outcome. The completion job reevaluates each Contest winner’s eligibility in their own tenant and Participation Space.

## Grouping, teams and Code Swap rooms

`no_of_groups` sets the number of groups in a Contest. A count of one means one group. `system` delegates assignment to Qaragon; `open` lets participants choose their group. In ordinary system-grouped Contests, assignment chooses the least-loaded group on the first Participation recorded through shared submission processing. The assignment remains fixed through settlement; there is no closing-time regrouping. Tournament roster preassignments take precedence when present.

MC/Quiz/Moment, Prediction, Guess and Creative support either grouping policy. Groups, members and scores use the same Contest access and result-availability rules as one group; there is no separate group visibility permission. Empty groups remain visible for participant choice. A first open-group submission must select an existing group before acceptance; the shared Processor persists that association. Later attempts retain the recorded assignment. Code Swap and Vote use one Contest group.

A Team Set lets a participant represent a named team independently of their Contest group. Current Contest team results count individual winners by represented team and show each team's share of all winners. Individual winners without a represented team remain in that denominator. Team representation does not change individual grading, winning places or rewards.

Code Swap uses a different cooperative mechanic: members exchange codes within a room, and the room qualifies when its members have completed their check-ins. The first qualifying rooms win as whole rooms. `room_size` and the number of winning rooms determine the shared `winners_per_group` value. For example, two winning rooms of three people configure six winning participants when both rooms are full. Code Swap uses one competitive Contest group; its rooms are not generic Contest groups.

## Supported configuration

| Type or variant | Zone Advantage | Competitive grouping | Native winner rule |
| --- | --- | --- | --- |
| Quiz, Moment, Prediction, Word Chain and Word Reveal | Optional; omitted or zero disables deductions. | One group, system or open. | Distinct group places ordered by adjusted score, accepted time and submission number. Every place within the configured winner count wins. |
| Other Guess final boards | Unavailable. | One group, system or open. | Positive scores at the winning cutoff qualify, including ties; time does not break score ties. |
| Creative | Unavailable. | One group, system or open. | Judging scores ranked within each recorded group; ties share ranks. Existing judging-method qualification/quorum still applies. |
| CheckIn / Code Swap | Unavailable. | One Contest group; cooperative rooms remain separate. | First qualifying rooms win as whole rooms; `winners_per_group` must be a positive whole multiple of room size. |
| Vote | Unavailable. | One group. | Option winners selected by `top_n` or `least_n`; shared participant winner-count edits cannot change this immutable option strategy. |

Create and permitted updates delegate configuration validation to the owning module. Updates retain the existing lifecycle/timing restrictions. Creative computes judging scores once over the existing judgment set, then derives global and group ranks without changing the rating model or comparison set. Grouping does not alter Team Sets, rewards or primitive tie policies.

## Maintenance and verification

The canonical sources are Core's `docs/domain-language.md` and this guide. The infra task `mcp:guides` copies them unchanged into the MCP bundle; `mcp:contract` runs that task when preparing the developer catalog. MCP publishes both resources. Its tenant-integration prompt directs agents to the relevant glossary sections and includes the Contest rules. The developer plugin reads them from MCP rather than maintaining another set of rules.

When changing grading, zones, grouping or winner selection, update the relevant rule and add a behavior test. Core regression tests cover group independence, single-group boundaries, disabled deductions and final ranking/winner selection. Content tests cover raw grades and delivery. MCP tests verify that both documents can be read and are included in integration prompts.
