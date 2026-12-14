# Prediction

## Build a private slip

Send the creator’s verified identity in `X-Acting-As`. Search provider fixtures
with `GET /v2/events/search` or browse `GET /v2/event-highlights`. List the
creator’s slips with `GET /v2/prediction-slips` and open one by ID. The editor
chooses which slip to work on. A creator can save multiple slips.

Create with `POST /v2/prediction-slips`. Replace the event list with
`PUT /v2/prediction-slips/{id}`. Each entry in `events` supplies either a
provider `es_event_id` or an embedded `custom_event`. Supply selected questions
in `items`. A creator can write custom questions or use a template from
`GET /v2/event-templates`. For a custom event, reference the selected
questions by order. Include the event start and an explicit later end time.

## Host and play

Only the owner can host with a slip. Before hosting, select at least one
event and one question in each event. Close submissions by the earliest
event start. The Contest preserves the selected questions, points and Double
Up settings. Owners may reuse, edit or delete the original slip.

Read playable questions from `GET /v2/contest-puzzles/{id}` with the Contest
ID. Submit through `POST /v2/submissions`. Never load a private slip for a
participant.

## Resolve outcomes

Once the Contest has closed and the custom event has ended, the Contest creator
enters the result with `PATCH /v2/contests/{id}/events/{eventID}/result` and
confirms with `POST /v2/contests/{id}/events/{eventID}/approve`. Use the event
ID from that Contest. Each hosted copy has its own outcome.

Read `GET /v2/contest-puzzles/{id}` as the Contest creator after closure.
Each custom event includes `result_approved` and, if saved, `result`. A saved
result with `result_approved: false` still needs confirmation. Other viewers
receive neither field. Participants see the answer key after completion.

A Qaragon operator reviews shared provider outcomes through `/v2/admin/events`
operations. Final grading waits for closure and all required outcomes.
See `qaragon://guides/contest-rules` for scoring and live standings.
