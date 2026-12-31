# Architecture audit

The running code differs from the target designs in DESIGN.md, REQUIREMENTS.md and EXPANSION.md. Use the latter as the expansion backlog. No bundler, npm dependency, external identity, AI subscription or schema service is required. Node 24 provides HTTP, SQLite and randomness. Start SOCForgeSIM.cmd is the only platform-specific entry point. The Node entry point uses the project directory by default.

index.html loads app.js (state, tier consoles, SIEM and controls), trainer.js (coach and debrief), then ui.js (reports, navigation and event dispatch). style.css supplies the four layouts. Preferences live in localStorage. Drafts in memory are transient. Browser polling reads the same state as action responses. server.js restricts files and owns one in-memory profile and world backed by SQLite. engine.js schedules observations, validates actions, seals reports, awards XP and projects visible data. mentor.js classifies questions locally. Active answers use the public projection. Post-shift review uses resolved outcomes.

## Baseline risks and decisions

- The single JSON row is convenient for consistent saves. Full serialization, repeated history in responses and synchronous writes become costly as history grows. Measure before splitting. Avoid multiple servers per save.
- Request-driven time and a fixed 1800-second cutoff occur in both server and engine. Centralize expiry before adding schedules. Prevent unbounded repeated case events and preserve evidence independently.
- Static topology and case-local controls cannot model shared enterprise dependencies. Use stable identifiers before adding remediation across shifts.
- Client dialogs suppress polling. Never infer analyst absence from a missing state poll alone. A stale action must fail against the wrong shift.
- Keep the existing rank checks and hidden field projection. Never spread new private state into the browser. Extend through pure simulation functions and local rendering. Use isolated fixtures for every integration test.
