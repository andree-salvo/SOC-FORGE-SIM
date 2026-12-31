# SOCForgeSIM

**Enterprise Security Operations Center Simulator | Blue Team Training Platform**

![Node.js 24](https://img.shields.io/badge/Node.js-24-339933) ![JavaScript](https://img.shields.io/badge/JavaScript-ES-F7DF1E) ![SQLite](https://img.shields.io/badge/Database-SQLite-003B57) ![Status](https://img.shields.io/badge/Status-Operational-22c55e)

## Overview

I developed SOCForgeSIM to bridge the gap between cybersecurity theory and practical security operations. It is an interactive, single-user training environment that simulates enterprise security monitoring, alert triage, incident investigation, and defensive response workflows.

<img width="1919" height="992" alt="SOCForgeSIM - Dashboard 1" src="https://github.com/user-attachments/assets/879e1617-8fbe-4089-bcd2-7ad601e40fed" />

## Key features

- Dynamic synthetic security telemetry across 14 scenario families using four simplified behavior models.
- SIEM searches, source filters, saved queries, IOC lookups, and evidence collection.
- EDR and NDR monitoring views over synthetic telemetry.
- Incident acknowledgment, severity classification, escalation, simulated containment and shift handover.
- Configurable shift schedules, durations, simulation speed and disconnect policy.
- Synthetic phishing inbox, scripted incident-room responders and read-only simulated terminal.
- Persistent XP, competency tracking, promotion gates and printable shift reports.
- Responsive dashboard with alert trends, logical network topology and investigation progress.

## Analyst roles

| Role | Training focus |
|---|---|
| L1 Monitoring / Triage | Alert acknowledgment, SIEM, phishing and IOC analysis, classification and escalation |
| L2 Incident Response | Deeper investigation, evidence preservation and simulated containment |
| L3 Senior Analyst | Threat hunting and detection engineering exercises within the current prototype's limits |

## AI SOC Trainer

The local SOC mentor provides contextual lessons, investigation objectives, hints, procedural explanations and post-shift feedback. It uses a rule-based offline classifier, not an external LLM. Assessment mode restricts assistance; guided and assisted work are distinguished from independent performance.

Training modes: Guided, Assisted, Independent and Assessment.

## Architecture

The application uses HTML, CSS and JavaScript, a native Node.js 24 HTTP backend, and SQLite persistence. The simulation engine owns state transitions, permissions and scoring. Browser polling retrieves public state projections; private scenario answers remain server-side.

```mermaid
flowchart LR
    A[Browser dashboard] -->|HTTP commands| B[Node.js server]
    B --> C[Simulation engine]
    C --> D[(SQLite snapshot)]
    C --> E[Public state projection]
    E -->|Polling| A
    C --> F[Local mentor and scoring]
```

## Getting started

Requires Node.js 24 and the complete application source. From the project root:

```sh
node --test
node backend/server.js
```

Open http://127.0.0.1:4173. On Windows, the included `Start SOCForgeSIM.cmd` launcher is an alternative. No npm installation is required. Native macOS execution remains unverified.

## Responsive design

<details>
<summary>Additional dashboard screenshots</summary>

### Laptop
![Laptop dashboard](docs/screenshots/dashboard-1366.webp)

### Compact layout
![Compact dashboard](docs/screenshots/dashboard-1024.webp)

### Mobile
<img src="docs/screenshots/dashboard-390.webp" width="300" alt="Mobile dashboard">

</details>

## Testing and current limitations

Project documentation records 21 passing Windows expansion tests and Windows Edge browser smoke testing across four viewport sizes. These results are documented historical runs, not newly executed tests. Full KQL/SPL, SOAR, advanced forensic tooling, remote connectivity and native macOS validation remain outstanding. The current build is a local prototype, not a production SOC platform.

## Documentation

- [API DOCUMENTATION](docs/API_DOCUMENTATION.md)
- [ARCHITECTURE](docs/ARCHITECTURE.md)
- [DATABASE SCHEMA](docs/DATABASE_SCHEMA.md)
- [DESIGN](docs/DESIGN.md)
- [EXPANSION](docs/EXPANSION.md)
- [IMPLEMENTATION STATUS](docs/IMPLEMENTATION_STATUS.md)
- [MACOS SETUP](docs/MACOS_SETUP.md)
- [REQUIREMENTS](docs/REQUIREMENTS.md)
- [ROADMAP](docs/ROADMAP.md)
- [SECURITY](docs/SECURITY.md)
- [TESTING](docs/TESTING.md)
- [UI PLAN](docs/UI_PLAN.md)
- [USER GUIDE](docs/USER_GUIDE.md)
- [WINDOWS SETUP](docs/WINDOWS_SETUP.md)

- [Changelog](CHANGELOG.md)

## Disclaimer

SOCForgeSIM is a personal educational cybersecurity simulation. All security events, identities, assets and response actions are synthetic. It does not perform real attacks, scan external networks or change actual endpoint or firewall settings. Simulated training is not professional employment experience. Keep the application on a trusted local machine; do not expose it publicly.
