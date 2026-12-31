# Local API

GET / serves the simulator. GET /state advances the clock and returns p, projected w, gates, catalog, ranks, controls, skills, assets, inventory, mail and responders. Health checks should avoid /state because it records attendance. POST /heartbeat keeps a dialog session present and returns 204. No static access to saves or backups is provided.

POST /state requires the page Origin and application/json. Send op and shift (current w.id). Include id for case operations and a unique actionId UUID for retry protection. Successful actions return the same shape as GET. Errors return HTTP 400 with error text. Unknown routes return 404. Payloads are limited to 12,000 decoded characters.

| Operation | Fields and conditions |
|---|---|
| profile | value is display name, goal is learning objective |
| start | value is Guided, Assisted, Independent or Assessment. Optional Guided topic index, duration 1800/28800/43200, speed 1/5/15/60, interval 60/300/900, schedule Morning/Afternoon/Overnight/Weekend, offline continue/pause. Requires sealed or untouched Guided shift |
| pause, advance, speed, end | Toggle pause outside assessment, Guided 30-second step, set numeric speed or seal with handover in value |
| ack, lookup, hint, ask | Case actions. ask takes value up to 500 characters. Hints are Guided only |
| search, saveQuery | value is a query. range in seconds is 0, 60, 300, 900 or 3600. search must match a case event |
| save, pin, rule | Notes, matching event ID or detection text in value |
| control, resolve | Authorized control key or routing value with verdict and priority |
| archiveMail, reportMail | Boolean archive value or report a linked mail case once |
| coordinate | to is lead, responder or analyst. value is 1–500 characters. Optional record must be a pinned event ID on the same case |

The server remembers up to 128 recent action IDs in the current world. Reusing one returns current state without repeating the action. Legacy clients omitting IDs have no retry guarantee. No automatic retries for writes.
