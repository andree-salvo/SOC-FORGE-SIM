# Feature inventory at audit

| Scope | Implemented baseline | Partial or absent |
|---|---|---|
| Runtime | Local HTTP, SQLite snapshot, polling, four consoles | No independent background scheduler, remote service or versioned migrations |
| Simulation | 14 families, four behavior patterns, randomized benign cases and telemetry | Static assets, limited escalation, no seeded replay or durable enterprise dependencies |
| Operations | Timed queue, acknowledgment SLA, evidence, notes, escalation choice, handover and reports | No durable assignment workflow, mail client, coworkers, messaging or war rooms |
| Tools | Event search, IOC lookup, simulated controls and condition matching | No full query languages, packet capture, automation, persistent firewall, DLP, vulnerability or cloud workspaces |
| Investigation | Pins, notes and report review | No terminal, custody ledger, interactive mapping, hunting sandbox or replay |
| Training | Local lesson classifier, case chat, hints, assessment restrictions, XP, badges, skills, promotion gates | Partial competency coverage, no model integration or adaptive curriculum |
| Risk and professional development | Disruption counter and printable reports | No dependency-based risk, recovery, compliance, scenario editor, interview or certification workflows |
| Portability | Windows launcher, Node entry point | Mac unverified, no remote synchronization |

Phase 1 completed with 12 baseline tests passing and a verified SQLite backup plus source archive. See ROADMAP.md for remaining acceptance gates.

## Delivered increments and remaining work

- **Phase 2, partial.** Added persisted random cursor, accelerated simulation, single expiry path, background checkpoints, 2,500-event retention, deterministic inventory addresses, exclusive SQLite ownership and recent-action suppression. Static departments and addresses persist by convention. Asset controls still belong to individual cases. The engine caps each shift at 20 cases and limits concurrent open cases by difficulty. It does not simulate a full enterprise day at scale. No public seed editor or replay.
- **Phase 3, partial.** Clock-in supports four schedules, three lengths, speed, workload interval, disconnect policy, SQL maintenance events, SLA briefing and prior handover. Prior incidents are read-only references. Schedules affect maintenance timing but do not model staffing or a calendar. Mail covers generated phishing cases with authentication records, reporting, search and archive. Three scripted responders handle case-room messages and evidence. Full mail composition, role schedules, channels, emergency dispatch and cross-shift incident ownership require a durable incident and employee model.
- **Phase 4, partial.** SIEM supports literal terms, equality, contains, AND, relative ranges, pagination and eight saved filters. No full KQL/SPL execution or new packet, DLP, SOAR, patch or cloud policy engines.
- **Phase 5, partial.** Read-only asset terminal supports documented aliases, 20 in-memory commands per host and literal grep. Evidence has collection metadata and JSON export. No full shell, forensic disk image, independent integrity verifier, annotation ledger or interactive ATT&CK mapping.
- **Phase 6, partial.** Newly sealed reports include case chats and room history. Mentor remains local and rule-based. No paid service or external model added.
- **Phases 7–10 remain open.** Backup verification, Windows tests and simulation-labelled exports support later work. Risk dependencies, certification and interview curricula, custom scenarios, profile import, replay isolation, remote connections, native macOS testing and full load validation remain outstanding.

Next dependency is an enterprise store with durable asset and incident identifiers, separate from shift scoring. Carrying an old alert directly into a fresh shift would reuse local IDs and risk duplicate credit. Keep the original case closed for grading and model follow-up work separately.

## UI rollout scope

The dashboard, command search, responsive shell, role-console theme, shift dialogs, SIEM, monitoring views, reports, career and existing Mentor workflows share the design layer. The reference image guides proportions and colors. Room art, emblem and portrait are original inline vectors. Fonts use locally available families with system fallbacks. The classic role workbenches retain their original fixed-canvas zoom behavior. The new workspaces reflow independently.

Vulnerability management, GRC, a scenario editor, SOAR orchestration, managed threat actor profiles, a standalone knowledge base and an enterprise employee directory still lack underlying services. Navigation does not present them as implemented tools. Endpoint and network panels cannot reconstruct unobserved process ancestry or packet protocols. The local advisor remains the existing offline lesson engine. Remote connectivity remains outside this visual change. Native Mac and Safari verification are pending.
