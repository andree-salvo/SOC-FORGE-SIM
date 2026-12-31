# SOCForgeSIM | Product and engineering specification

**L1** covers triage and monitoring, **L2** covers deep investigation and containment, and **L3** covers threat hunting, detection engineering and major incidents. The Junior and L1 milestones below correspond to the Monitoring and Triage views within L1. Existing permission gates remain in effect.

**Decision for the first release** — Build one complete shift where an analyst can prove a suspicious message led to endpoint activity, preserve evidence, interrupt that activity under supervision and see the consequences. Validate this loop before expanding the catalog. A dashboard alone cannot pass the release gate.

[Full product requirements](REQUIREMENTS.md) define the target. This document specifies delivery boundaries and proposed defaults. Numerical settings other than the requested thresholds are hypotheses to test. No implementation or measured performance is implied.

## 1. Requirements and scope

The unit of play is an authenticated analyst's shift in a private synthetic enterprise. Support resume, investigation, intervention, handover, review and longitudinal development. The server owns time, permissions, outcomes and rewards. Every accepted action changes domain state, including ownership, evidence custody or case records for investigative work.

| Capability | Essential MVP | Later releases |
|---|---|---|
| World | Windows workstation, Linux service, directory, mail, DNS and firewall, two concurrent cases, normal traffic, suspicious benign lookalikes | VPN, databases, cloud, enterprise dependencies and cross-site spread |
| Incidents | Phishing through suspicious execution and outbound contact, independent sign-in anomaly, delayed observations | Full scenario catalog in section 6 |
| Workbench | Live queue, bounded log search, message preview, local IOC lookup, timeline, tickets, acknowledgment, disposition, escalation, handover | Fleet topology, advanced hunts, rules, automation and forensic workbench |
| Response | Supervised isolation, IP block, revocation, disable, quarantine and reversal, simulated senior review of escalations | Independent L2 controls, domain policy, patching, recovery orchestration |
| Career | Junior and L1 operations, guided practice, first practical promotion, persistent scores, basic skill bars, history, review and printable report | L2/L3 assessments, advanced analytics, adaptive scheduling and full milestones |

Exclude real targets, external reputation calls, executable samples, packet generation, live agents, uploaded scripts and real credentials for simulated identities. Use generated fixtures, reserved example names and documentation addresses. Render messages and artifacts as inert text. Keep world transitions in memory and database records only. Deny simulator worker internet egress. Authentication for the actual application stays separate.

## 2. System architecture and data flow

Start with a modular monolith, a separate clock worker and one transactional database. Each shift has one logical writer. No cross-shift mutable enterprise state.

    Browser  --> HTTPS command/query API --> authorization --> shift command inbox
       ^                                                        |
       |                                                ordered reducer
       |                                         /          |          \
       |                                  private world   events     audit
       |                                                     |
       |                                      sensor projection + detections
       |                                                     |
       +-- WebSocket <-- committed outbox <-- visible logs, alerts and cases
                                                             |
                                      sealed review --> scoring --> profile

1. Create a shift with pinned content, policy, seed, clock and initial snapshot. Persist random draws or deterministic stream positions. Use separate streams for ambient activity and incidents.
2. Commands carry shift, target, expected target revision, reason and idempotency key. Derive actor from session. Authenticate and check ownership, mode, permission and target scope at submission and execution. Return a receipt, then a committed result or explicit conflict.
3. Lock the shift row, drain due work in simulation time order, append facts, update projections and insert outbox messages in one transaction. Break ties by effective control changes, world transitions, observations, then deadlines and stable sequence. Never backdate client requests.
4. Deliver only allowlisted observations with a contiguous public cursor independent of private event numbers. Reconnect with last cursor, deduplicate and request a fresh snapshot after retention gaps. Drop low-priority display refreshes under pressure, preserve underlying logs.
5. Finalization freezes the shift, records unanswered opportunities and calculates immutable results once. Lock profile during ledger and promotion updates. Retry safely after a crash. A sealed shift cannot resume.

Keep private facts in a separate schema. The browser-facing database role can read scoped projections only. Never serialize answers into HTML, search indexes, client bundles, metrics, error bodies or WebSocket payloads. Enforce ownership on subscriptions and exports. Use secure session cookies, CSRF checks, origin validation, bounded queries and per-user quotas. Audit rejected commands privately.

## 3. Stack and constraints

| Choice | Reason and trade-off |
|---|---|
| React, TypeScript, Vite, Tailwind | Dense linked views with shared typed contracts. A private console has little need for server rendering. Generate API types from OpenAPI. |
| Python, FastAPI, Pydantic, SQLAlchemy, Alembic | Typed commands and testable scenario policies. Isolate CPU-heavy replay from request handlers. Maintain contract tests across languages. |
| PostgreSQL, relational keys plus JSONB | Atomic state and reward commits. Index shift/time, asset, identity, indicator and normalized source. Partition large event tables when measured. Search competes with writes. |
| REST snapshots and commands, WebSockets for deltas | Easy retries and audit. Requires cursor recovery and ordering tests. Start with database outbox polling. |
| Docker Compose, local auth provider or OIDC, pytest and Playwright | Reproducible local deployment and browser tests. Supply a local login path for offline demos. Keep secrets outside fixtures. |
| Deferred Redis, OpenSearch and Sigma integration | Add fan-out or indexed search only after profiling. Rebuild indexes from public projections, expose indexing lag. Validate a documented Sigma subset against normalized fixtures. Reject unsupported constructs. |

Synthetic sensors approximate products. They cannot establish competence on real vendor consoles. Single-writer ordering limits throughput per shift. Scale across shifts first. Pin scenario licenses, schema versions, ATT&CK catalog revision and rule fixtures before content release. Budget for author review, baseline traffic, accessibility and retention. Raw event volume equals events/sec × active seconds × shifts. At 10/s for 30 minutes, one shift produces 18,000 events before indexes. Proposed raw retention is 30 days with evidence snapshots and career summaries retained until profile deletion. Preserve replay inputs for any promised replay period.

## 4. Analyst tiers and modules

Operational privileges accumulate unless explicitly restricted. All tiers can review their own progress.

| Tier | Investigation and responsibility | New actions and deliverables |
|---|---|---|
| Junior | Assigned queue, simple SIEM field filters, basic message headers, IOC context, guided SOP | Acknowledge, bookmark, open ticket, propose verdict and priority, document and submit escalation for review |
| L1 | Full shift queue, compound search, cross-source correlation, mail routing, intelligence confidence, SLA ownership | Final triage, assign severity, route cases, run approved initial playbooks such as message hold, submit handover |
| L2 | EDR process lineage, NDR flows and DNS, scope affected assets and sessions, collect forensic snapshots, assess vulnerable inventory | Isolate, block, disable, revoke, quarantine, remediate, restore, validate services and write incident report |
| L3 | Enterprise hunt, forensic artifact comparison, malware behavior review, campaign intelligence, ATT&CK mapping | Author and tune detections, test Sigma, build SOAR workflows, prioritize fleet remediation, publish root cause and post-incident review |

SIEM joins normalized records to raw representations. EDR and NDR pivot on process, host and flow IDs. Threat intelligence returns dated synthetic sightings and confidence, never a verdict oracle. Mail joins delivery, sender, recipient and attachments. Inventory links asset owners, dependencies, business criticality and patch state. Vulnerability management assigns remediation windows and verifies inventory changes. Identity and firewall views expose effective controls. Cases own decisions and custody. Detection rules produce versioned alerts. SOAR executes only enumerated domain commands with per-step authorization, approval, deduplication, bounded retries and loop limits.

## 5. Database and world model

Logical schema below uses UUID primary keys unless a composite key is given. References use the named parent ID. Use composite shift foreign keys for all world entities. Store UTC wall time and integer simulation milliseconds separately.

| Relations | Required fields and invariants |
|---|---|
| users, profiles, objectives | unique auth subject, display name, timezone, earned rank, cached XP, revision, goal domain and target |
| policies, scenarios, rule_versions, playbook_versions | immutable version, content digest, validated definition, author, release status |
| shifts, snapshots | owner, mode, rank at start, policy and content versions, status, start/end, elapsed, clock anchor, seed, last sequence. Snapshot keyed by shift and sequence with world, scheduler and random state |
| assets, links, services, vulnerabilities | type, OS, owner, zone, criticality, connectivity, health, dependency edges, patch status, maintenance window |
| identities, sessions, files, processes, controls | enabled, token expiry/revocation, host, synthetic digest, quarantine, parent PID plus start time, running state, target, scope, effective time, expiry and reversal reference |
| private.campaigns, stages, opportunities | variant, truth, prerequisite graph, due time, affected entities, outcome, observable window, scoring rubric and expected routing |
| commands, facts, audit, outbox | unique actor/shift/request key with payload digest, result, before/after revision, reason, effective time, shift sequence, public cursor and delivery status |
| observations, alerts, alert_events | source, event/ingest time, normalized fields, raw fixture, confidence, severity, rule version, first seen, owner, SLA and deduplication key |
| cases, case_alerts, decisions, evidence, handovers | many-to-many links, state, priority, verdict, cited records, rationale, collector, capture time, immutable content digest and custody log |
| results, shift_reports, xp_ledger | unique opportunity and rubric version, applicable denominators, durations, decision trace, reward reason, signed delta, unique award key and corrections referencing original |
| skill_samples, skill_rollups, achievements | user, domain, result, quality, weight, assistance, score history, unique user/milestone and supporting result |
| assessments, promotions | candidate, target, attempt, frozen gates, unseen scenario set, pass criteria, evidence, result, old/new rank and effective date |

Treat facts and ledger as append-only. Rebuild projections from snapshots plus facts. A ticket may close while a campaign remains active. Model asset connectivity separately from infection and service health. A session belongs to one identity and may outlive a disabled login. Preserve unknown fields as unknown.

## 6. Event generation and progression

Use a priority queue of due events driven by server monotonic elapsed time with durable checkpoints. Guided mode supports pause and step. Operations continue during disconnect until shift end. Suspend deadlines during verified infrastructure outages. Record active interaction time separately. Sample workday traffic by department, dependency and service availability. Benign tasks include backups, updates, VPN changes and bulk mail. Generate overlapping suspicious patterns with distinguishable corroboration.

Each scenario is a validated graph with entry conditions, weighted branches, dwell windows, observable effects, required entities, alternative paths, terminal states and scoring opportunities. Recheck prerequisites at execution. Record blocked attempts, bounded retries and residual risk. Sensors independently introduce delay, gaps and duplicates. Detections evaluate visible observations only. Never remove all evidence needed for a scored decision.

| Scenario family | Evidence and dependency | Example tactic / technique candidate |
|---|---|---|
| Phishing, business email compromise | Mail delivery, sender discrepancy, mailbox audit and active session | Initial Access / T1566, Persistence / T1078 |
| Brute force, password spraying, credential compromise | Authentication outcomes by account and source, VPN session creation | Credential Access / T1110.001 and T1110.003, Initial Access / T1078 |
| Malware, ransomware | File provenance, process start, unusual file changes on writable assets | Execution / T1204.002, Impact / T1486 |
| Command and control, DNS tunneling | Periodic permitted flows, unusual DNS volume and resolver logs | Command and Control / T1071.001 and T1071.004 |
| Privilege escalation, lateral movement | Synthetic privilege change and remote service use across reachable hosts | Privilege Escalation / T1548, Lateral Movement / T1021 |
| Insider activity, data exfiltration | Atypical authorized access, staging and outbound volume | Collection / T1074, Exfiltration / T1041 when using an existing control channel |
| Persistent campaign | Linked identity, persistence, movement and collection evidence across days | Persistence / T1053.005 for a simulated scheduled task, plus observed stage mappings |

These are content proposals. Validate each mapping against the pinned catalog and actual simulated behavior before release. Emit Windows Event Log, Sysmon, Linux syslog, DNS, firewall, EDR, IDS/IPS, authentication, Microsoft 365 and cloud audit fixtures via independent adapters. Common envelope includes observed and ingested times, source, event type, subject, host, destination, action, outcome and provenance. Keep campaign IDs private.

## 7. Response and containment

| Command | State transition | Residual risk or cost |
|---|---|---|
| Isolate / reconnect | Deny host data paths except simulated management channel, terminate affected flows | Local processes can continue. Dependent services lose availability. |
| Block / remove IP or domain | Re-evaluate matching destinations at policy point, deny matching traffic | Shared services may fail. Domain filtering leaves direct IP routes independent. |
| Disable / enable | Reject new authentications while disabled | Existing tokens require separate action. |
| Revoke | Invalidate current sessions and reject subsequent token use | New login remains possible if enabled. |
| Quarantine / release | Prevent future starts of the selected file | Running instances require a separate stop. |
| Hold mail, stop process, patch, restore | Stop pending delivery, end selected process, update exposure or recover clean state | Previously delivered mail and other compromised assets remain in scope. |

Preview affected services using visible inventory. Record latency, success, failure and rollback as facts. Recompute reachable harmful transitions after every change. Containment requires all applicable harmful paths interrupted for a configured observation window. Track relapse after reversal. Remediation removes persistent causes. Recovery requires healthy dependencies and verification events. Score unnecessary downtime by comparing service availability with a replay without the analyst's disruptive change. Avoid double-counting overlapping outages.

Example MVP test trace at simulated seconds 0, 30, 60 and 120 — delivered attachment, process observed, outbound contact, repeat contact. Isolation at 90 denies the repeat and interrupts a workstation service. Quarantine alone at 90 leaves the existing process active. Stopping that process and preventing relaunch offers another valid solution. Escalation creates a simulated senior task with latency and a separate actor ID. Credit the analyst for routing and evidence only.

## 8. Navigation and interaction

Persistent header shows enterprise, mode, shift clock, connection freshness, rank and SLA count. Use a dark neutral console, readable monospaced evidence, text severity labels and icons alongside color. Provide keyboard navigation, focus restoration, pause live scrolling and a tabular equivalent for graphs.

| Navigation | Main surface | Context panel |
|---|---|---|
| Operations | Alert volume, oldest unowned alert, service impact, sortable queue | Owner, SLA, acknowledge and investigate |
| Investigate | SIEM query, event table, mail preview, intelligence | Raw record, IOC pivot, attach evidence |
| Cases | Timeline merging evidence and decisions, notes and handover | SOP, scoped actions, preview and confirmation |
| Enterprise | Topology by zone, endpoint tree, identity, firewall, flows and exposures | Dependencies, effective policy, change history |
| Engineering | Hunt queries, Sigma editor, fixtures, playbook steps | Match preview, false positives, version diff and rollback |
| Career | Profile, progress, skills, assessments, history and export | Next requirement, practice and mentor review |

Preserve query, time range and selection across pivots. Acknowledge explicitly. Case states are open, investigating, escalated, responding, monitoring, resolved and reopened. Require reason and citations for disposition. Show pending control receipts separately from observed effects. End shift with unresolved case handover before sealing and review.

## 9. Delivery roadmap

| Phase | Deliverable and exit condition |
|---|---|
| 0 — contracts | Approve scope, sensor fixtures, capability matrix, rubric and replay examples. Establish threat model for the application. |
| 1 — world | Seeded engine, durable facts, controls and sensors. Replay reproduces every branch of the section 7 trace. |
| 2 — console | Login, queue, SIEM, case, evidence, guided response and independent shift. Two users cannot access each other's data. |
| 3 — MVP release | Scoring, first promotion, dashboard, review and export. Complete a shift, restart, resume profile and pass denial and accessibility tests. |
| 4 — incident response | Fleet, identity, vulnerability, mail and network depth, all nonpersistent scenario families, L2 assessment and service recovery. |
| 5 — senior operations | Persistent campaigns, hunts, forensic comparisons, Sigma and SOAR, L3 assessment, advanced analytics and adaptive practice. |
| 6 — portfolio | Reproducible demo seeds, architecture diagrams, anonymized reports, test evidence, capacity results and deployment guide. |

## 10. Verification and acceptance

- Unit and property tests cover graph reachability, simultaneous actions, retries, cancellation, session expiry, time boundaries, partial containment, recovery and seeded replay hashes.
- Contract tests compare each source fixture to normalized fields and expected detections. Include benign twins, delayed evidence, alternate valid decisions and a completely silent hunt opportunity.
- Integration tests restart workers mid-commit, deliver duplicate commands, reconnect across gaps and submit concurrent closures. Expect one outcome and one reward. Test migrations and backup restoration.
- Permission tests call APIs directly across every rank, training scope, expired grant and foreign shift. Inspect payloads, cursor gaps, search and exports for hidden truth. Verify simulator actions cause zero external connections.
- Scoring tests cover empty denominators, exact thresholds, repeated variants, assisted practice, rank changes, outage pauses, missed critical cases, reversals and overlapping impact. Replay scored traces after policy updates.
- Browser tests complete Junior through L3 paths as released, include keyboard-only use, narrow layouts, high contrast, stale state and printable reports.
- Proposed load gate on a documented reference host — 20 shifts at 10 observations/s each for 30 minutes, p95 commit-to-display under 2 seconds, p95 indexed search under 1 second for a shift, zero lost committed events. Measure before adding infrastructure.
- Pilot with novice and experienced analysts. Compare completion time, agreement with expert grading, false-positive burden, XP per hour and failure reasons. Revise policies prospectively. Publish sample size and unresolved bias.

## 11. Proposed repository

    apps/web/src/          routes, workbench, accessible charts, generated client
    apps/api/              sessions, commands, queries, subscriptions, export
    apps/worker/           clock, inbox, outbox, review jobs
    packages/world/        entities, scheduler, transitions, controls, replay
    packages/telemetry/    sources, normalization, rules, public projections
    packages/career/       metrics, ledger, competencies, gates, feedback
    content/               private scenarios, policies, fixtures, mappings
    db/                    migrations, roles, seeds
    tests/                 replay, contracts, permissions, browser, load
    infra/                 compose, observability, backup and restore
    docs/                  decisions, SOPs, metric glossary, demo evidence

Only web assets and generated public types ship to the browser. Keep world logic independent of HTTP and storage.

## 12. Career architecture

One sealed opportunity produces a result with provenance, metric contributions, skill samples and a ledger entry. Aggregate within a transaction. Derive numerical level from lifetime net XP, floored at zero. Store professional rank separately. Only a successful assessment with all gates satisfied grants a higher operational role. No automatic demotion. Show a pending promotion even when the level has crossed the next band.

| XP band | Numerical levels | Associated rank | XP per level |
|---|---|---|---|
| 0–4,999 | 1–10 | Junior | 500 |
| 5,000–19,999 | 11–25 | L1 | 1,000 |
| 20,000–49,999 | 26–50 | L2 | 1,200 |
| 50,000 onward | 51–100 | L3 | 2,000 proposed, cap level at 100 |

Compute level as band start level plus floor of excess band XP divided by step. Next-level distance uses the next boundary. At level 100 show capped level and continue lifetime XP. Pin policies at shift start. Corrections create compensating entries with reasons. Separate independent operations, supervised demonstrations and unassisted assessments in every rollup.

## 13. Performance and XP

Score one canonical opportunity per independent decision. Group duplicate alerts for the same underlying decision. Score campaign containment once. A benign case can earn full triage credit. Use the following proposed dimensions, each graded 0, 0.5 or 1 against evidence predicates. Binary correctness allows only 0 or 1.

| Dimension | Weight | Full credit |
|---|---:|---|
| Triage | 20 | Correct verdict and justified severity |
| Investigation | 20 | Relevant indicators, source correlation, scope and supported hypothesis |
| Evidence | 10 | Required artifacts preserved before destructive change |
| Routing and documentation | 15 | Correct escalation decision, cited reasoning, report or handover |
| Timeliness | 10 | All applicable deadlines met |
| Response | 15 | Sustained containment, remediation and recovery where authorized |
| Business continuity | 10 | No avoidable disruption |

Calculate Q as weighted earned points divided by applicable weights. Exclude unavailable responsibilities. Missing required work earns zero. For hunts, rules and automation substitute validated discovery, benign fixture specificity and safe workflow outcomes for equivalent investigation and response predicates. Compute performance as 100 × mean Q across eligible opportunities. Report shift and lifetime sample counts.

Proposed XP = round(base × Q² × independence × novelty) minus penalties. Base by difficulty is 300, 450, 800 or 1,100. Independence is 1 unassisted, 0.6 after hints, 0.35 for walkthroughs. Novelty is 1 for a new substantive variant, 0.25 for a second solution of the same variant and zero thereafter. Fingerprint family, relevant evidence pattern, branch and decision requirements. Ignore changed names, timestamps and addresses. Repeated variants never advance unique counts. Identical command retries have no scoring effect.

Deduct 40 for wrong classification or routing, 25 for missed SLA or lost evidence, 75 for premature closure or unjustified disruptive control and 120 for missed critical activity or preventable spread. Apply only the largest debit per causal error. Cap total debits per opportunity at base. Incorrect verdict or premature closure caps Q at 0.4. Credit 50 once per distinct qualifying shift set with complete handover and at least three novel decisions, 200 once per passed promotion. Require ledger uniqueness and record negative outcomes even when the balance is zero.

Example — a new unassisted Junior case scoring 0.9 with no penalties pays 243 XP. Twenty-five such cases earn 6,075 XP. Replaying the same case cannot satisfy the 25-case gate. Ensure each release includes enough materially distinct variants for its gate plus held-out assessments.

### Metric contract

Use simulation time and first qualifying timestamps. Average durations over completed eligible intervals only. Show unresolved, censored and missed counts beside means. Use ratios of summed numerators and denominators across shifts. Empty samples display “Unassessed”. Exclude infrastructure faults, inaccessible cases and inapplicable controls. Separate automated detection and analyst action.

| Metric | Calculation |
|---|---|
| MTTD | First valid alert or supported hunt finding minus first observable malicious activity, detected threats only |
| MTTA | First explicit acknowledgment minus alert availability, acknowledged alerts only |
| MTTC | First sustained containment minus detection, contained threats with available response authority |
| MTTR | First effective response including accepted escalation minus detection, responded threats only. Report time to verified recovery separately. |
| Triage accuracy | Correct submitted verdicts / adjudicated verdicts. Track unanswered alerts separately. |
| Escalation accuracy | Correct route or justified non-escalation / eligible routing decisions including expired omissions |
| SLA compliance | Obligations met by deadline / obligations completed or due, by priority and role |
| Containment effectiveness | Sustained successful containments / eligible concluded containment tasks, including failures and relapses |
| Investigation quality | Mean fraction of relevant scope, correlation, indicator and hypothesis predicates met |
| Evidence preservation | Required artifacts preserved intact / collectible required artifacts |
| Detection coverage | Distinct observable threats detected / distinct observable threats whose detection windows ended |
| Business impact | Sum of avoidable unavailable service minutes × criticality weight, with separate incident-caused loss |

## 14. Competency model

Each named domain receives its own sample only when its task was available. Evaluate the following evidence independently.

| Domains in order | Corresponding evidence in order |
|---|---|
| Security monitoring, alert triage, SIEM operations, log analysis | Timely recognition, accurate verdict, relevant query retrieval, correct event correlation |
| Network security, endpoint security, phishing analysis, IOC analysis | Flow scope, process ancestry, mail provenance, contextual indicator judgment |
| Incident response, threat containment, threat remediation, malware analysis | Coordinated response, interrupted paths, clean recovery, supported file behavior |
| Digital forensics, cyber threat intelligence, threat hunting, detection engineering | Custody and timeline, source confidence, supported novel finding, held-out rule precision and recall |
| MITRE ATT&CK analysis, vulnerability management, incident documentation | Evidence-backed mapping, prioritized verified remediation, reproducible notes |
| Security automation, root cause analysis | Safe bounded workflow, evidence-supported causal chain |

For each domain grade accuracy 50%, evidence 25% and effectiveness 25%, renormalizing applicable terms. Multiply by independence and a difficulty ceiling of 40, 60, 80 or 100 points. Use the most recent 20 distinct eligible variants, weighted by difficulty 1–4. Multiply weighted mean by min(1, distinct count / 5) and subtract 0.1 × weighted standard deviation for inconsistency. Round and clamp to 0–100. Show provisional status below five samples. Repeats cannot raise the score. Preserve historical samples for trends.

No samples means unassessed. An observed zero is Beginner. Bands are Beginner 0–20, Foundational 21–40, Intermediate 41–60, Advanced 61–80 and Expert 81–100. Junior-only tasks cap at 40. Use demonstrated task predicates for early promotions to avoid requiring unavailable difficulty.

## 15. Promotion and authorization

All gates are conjunctive. Evaluate cumulative unique successful investigations with Q at least 0.75, correct verdict and required documentation. Count only independent work on distinct variants. Use cumulative eligible independent metrics for accuracy and SLA. Require at least one sample for every ratio. For each named demonstration require two successful distinct tasks unless specified. Supervised labs can prove tool use. Hinted tasks cannot establish independent mastery.

| Target | Eligibility before practical | Held-out practical |
|---|---|---|
| L1 | 5,000 XP, 25 alerts, ≥85% triage, SIEM query and log analysis, IOC and phishing analysis, documented correct escalation | Distinguish suspicious mail from a benign twin, cite logs and escalate the right case |
| L2 | 20,000 XP, 100 alerts, ≥90% triage and escalation, proposed ≥90% SLA, multi-source correlation, endpoint and network investigation, supervised containment | Scope a host and identity incident, preserve evidence, contain and verify service health |
| L3 | 50,000 XP, 50 unique successful malicious incidents, containment and remediation, multi-stage investigation, hunt, forensics, validated rule, root cause and ATT&CK mapping | Find an unalerted campaign, reconstruct timeline, contain, restore, test a detection on unseen fixtures and report |

For L3 additionally require ≥95% successful containment across at least 20 distinct eligible assessment scenarios including the final practical. Offer unassisted assessment labs before the final gate. At 20 attempts, 19 successes pass. Include failed attempts. Keep this denominator separate from routine practice.

Proposed practical pass requires Q ≥0.85, all mandatory outcomes and no critical unsafe action. Store rubric version, evidence, result and feedback. Retry with a fresh equivalent variant after targeted practice. No hints or automatic answer feedback during assessment. Recheck gates transactionally before granting rank. Issue new operational rights from the next shift.

Server decision = authenticated owner AND active shift AND permitted capability AND in-scope target AND valid transition. Operations use earned rank. Guided and assessment worlds use explicit temporary grants limited to that world's entities, actions and expiry. Reject client-supplied rank and cross-world IDs. Separate training policies, rules and infrastructure state from operations. Permit future-tier labs at every rank so prerequisites remain reachable.

## 16. Progress dashboard and reports

    Profile     Rank and level      XP to next level       Start eligible assessment
    Career      Junior ───────── L1 ───────── L2 ───────── L3     promotion dates
    Gates       XP bar    unique cases    accuracy    demonstrations    practical
    Activity    active hours    shifts    alerts    resolved    contained    escalated
    Outcomes    missed threats    FP verdicts    score    SLA    service impact
    Skills      domain bars + selected radar axes    evidence count    practice
    Trends      current vs previous period    metric chart    investigation drill-down
    Portfolio   objectives    milestones    permissions now / next    export

Promotion progress is the mean of capped gate completion fractions including practical completion. Show missing samples and exact outstanding gates alongside the percentage. Eligibility always uses section 15. Calculate active hours from non-overlapping active intervals excluding pause and idle. Derive counts from unique linked results, verified recovery, accepted escalations and adjudicated misses. Distinguish submitted false-positive verdicts from confirmed benign outcomes.

Filter by case, incident, shift, day, week, month, lifetime, rank at event, category, mode and skill. Compare equal preceding periods in profile timezone. Show percentage-point changes for rates and signed duration changes for time. Indicate whether lower is better. Use gaps for unassessed radar axes and historical series. Show sample counts, revisions and links to supporting cases. Offer printable HTML with browser PDF export and later CSV. Label every export **Simulation-based SOC training experience. This is not professional employment experience.** Include date range, mode, demonstrated work, score definitions and limitations. Exclude private scenarios and credentials.

## 17. Achievements

Evaluate versioned predicates after sealing. Store first qualifying result and date. Enforce one award per user and milestone. Never substitute badges for gates. Mark supervised achievements explicitly.

- Firsts require verified successful investigation, true positive, phishing case, accepted escalation, justified compromised-host isolation, contained malware, mitigated ransomware, supported hunt, validated rule or intact forensic reconstruction respectively.
- Count milestones use 100 unique successful alerts and 50 verified resolved incidents. Senior promotion requires a committed L3 promotion.
- Perfect triage requires at least five independent decisions, 100% accuracy and no unanswered assigned alerts. Zero missed critical alerts requires at least one eligible critical threat and all detected and routed on time.
- Evidence, response, hunting and detection specialist awards require the corresponding domain at 81+ and five distinct advanced successful demonstrations. No repeat XP for badges.

## 18. Adaptive scheduling and mentor feedback

Start with proposed difficulty bands of 1/2/3/4 concurrent incidents, 2/5/10/15 observations per second and normal-priority acknowledgment windows of 600/420/300/180 simulated seconds. Exercise concurrency in Junior guided labs with a second case. Increase ambiguity, branch depth, source gaps, service dependencies and benign lookalikes as mastery grows. Keep priority-specific clocks visible. Never silently shorten an active SLA.

Within authorized content, increase one factor after five independent cases averaging ≥0.85 with no critical misses. Reduce one after five below 0.60. Freeze difficulty during assessments. Practice selection weights weak assessed domains, rotates unassessed domains and suppresses recently repeated variants. Let the analyst override the recommendation. Keep assessment seeds outside practice pools.

During guided sessions, offer on-demand hints progressing from relevant SOP to suggested evidence pivot to explanation. Record hint depth. Operational guidance is limited to procedures and public state. Defer truth-based feedback until all linked activity is sealed. A closed ticket in an active campaign receives a receipt only.

After sealing, compare observed decisions with supported alternative paths. For each finding show time, cited record, action, resulting state, missed opportunity, recommended alternative, relevant mapping, skill change and XP calculation. Include shift-level priorities, business consequences, performance score, remaining gates and a recommended exercise. Use deterministic evidence templates first. Suppress unsupported causal claims.

Example review for the section 7 trace — “You preserved the file record before quarantine. The process had already started at 00:30. A second outbound event at 02:00 showed continued activity. Review process ancestry and contain the live connection or stop the process, then check for recurrence. Practice endpoint containment next.”

### Decisions to validate before expanding

Test whether independent analysts can distinguish benign twins using public evidence, whether 25/100/50 unique cases are available without cosmetic duplication, and whether scoring rewards safe alternate solutions. Test progression against low-volume learners and experienced analysts. Rebalance thresholds, hint discounts, penalty caps and availability costs using replayed pilot results. Treat inaccessible promotion paths, leaked ground truth and controls without world effects as release blockers.
