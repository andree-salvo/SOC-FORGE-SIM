# SOCForgeSIM — local SOC simulator

Open Alerts to enter the console. Use the shield dropdown to select a workspace. **L1** covers triage and monitoring, **L2** covers deep investigation and containment, and **L3** covers threat hunting, detection engineering and major incidents. L1 includes separate Monitoring and Triage views. Follow rank restores automatic layout selection. The switch changes the view only. Use the clock button to manage shifts. Counts, event details, role and XP reflect saved activity. The desktop design targets 1672 × 941. Smaller screens may require scrolling.

Use Node.js 24. Double-click **Start SOCForgeSIM.cmd** on Windows or run `node backend/server.js` and open http://127.0.0.1:4173. Leave the server running while you work. Ctrl+C stops it. No package installation or external services required. Run `node --test` to verify the engine and database restart.

## First investigation

1. Start in Guided mode. Choose scenario before taking actions to select a family or switch mode. Later, use End shift and New shift. Choose a 30-minute lab or an 8- or 12-hour shift. Pause is disabled in assessments. Guided mode also allows a 30-second step.
2. Open an alert, acknowledge and pivot to SIEM. Search terms are matched together on one record. Preserve records linked to the selected IP. Return to the case, check the IOC and document your reasoning. Save before leaving the case.
3. Check running processes and sessions before applying controls. Quarantine prevents launch. Existing processes need separate attention. Disabled logins leave existing sessions intact. Observe subsequent telemetry.
4. Submit the ticket with verdict, priority and routing. A submitted case is read-only. A disposition alone does not stop simulated activity. Seal the shift for feedback, including unanswered alerts. Print the report to PDF from Reports.
5. Review Career. Assisted and Independent shifts enforce earned rank. Assessments temporarily expose additional actions. A passed assessment only promotes when all gates are satisfied. Guided work earns XP but does not count toward independent alert totals.

## Scope

This is a single-user prototype for a trusted local machine. All browser tabs share one profile and shift. SQLite stores a JSON snapshot in data/soc.sqlite. Use SOC_DB to choose another file. Do not expose the service publicly or store real data. Simulation controls only change generated records. The browser polls every two seconds. The server advances on requests and checkpoints new running shifts in the background.

The 14 scenario families use four simplified behavior models with case-local controls. The asset path is illustrative. The detection editor validates a substring against current observations. Scoring and gates are provisional and implemented in engine.js. Some skill domains have no graded task yet. The career view updates after sealing. Reports summarize completed shifts.

[Design](DESIGN.md) and [requirements](REQUIREMENTS.md) describe the longer-term platform. Multi-user login, shared service dependencies, full campaign graphs, independent scenario certification, complete competency grading, historical comparison charts, full forensic recovery, vulnerability workflows, Sigma, SOAR and enterprise deployment remain future work.

## SOC mentor

Open **SOC mentor** in the bottom right. Select **Choose training mode** before the first action in a Guided shift or after sealing a shift. **Coach** follows the selected alert across consoles. **Show in** navigates without executing an action. **Ask** keeps the last 15 exchanges per case. **Roadmap** summarizes skill samples, recurring gaps and career gates. Reports contain the detailed review after sealing.

The offline classifier matches question vocabulary to curated lessons and inserts current simulator observations. It has no external provider and cannot interpret arbitrary event IDs or run KQL, SPL or Sigma. The SIEM also accepts a subset of structured filters. Rules tests message fragments.

Guided awards 80% of base positive credit, Assisted 70%, explicit Guided hints 60%. Independent and Assessment award full base credit. Asking in Independent marks that case assisted at 70%. Only unassisted independent and assessment cases qualify for independent totals. Duplicate discounts, penalties and promotion gates still apply. Legacy Operations shifts resume as Independent.


## Expansion build

Launch with **Start SOCForgeSIM.cmd**. Stop any older server first. Existing shifts keep their original duration. Use the console clock for the briefing and speed controls. Choose scenario before the first recorded action, or seal the shift and select New shift, to configure a schedule, duration, workload checks and disconnect policy.

- At 60×, one wall minute advances one simulated hour. Deadlines also accelerate. Keep running catches up after a restart. Pause on disconnect uses a ten-second presence threshold. A sleeping or heavily throttled tab may count as disconnected. Briefing figures are a snapshot when opened.
- Open Inbox from the clock to inspect case-linked mail, archive it or report it. Reports add M365 observations. Use Incident room for a scripted review of the selected case. Acknowledge and attach a preserved observation for a team lead escalation. Assistance affects independent credit. You still submit the ticket.
- Press Ctrl+K on the console for SIEM. Try Events | where source == "M365" AND msg contains "SPF" or search host=FIN-WS01. Apply the search before saving. Browse 100 events per page. The evidence locker exports the selected case as simulation-labelled JSON.
- Select Terminal from SIEM or an asset from inventory. Type help for read-only commands. Try Get-WinEvent | grep Control after applying a simulated control. Use arrow keys for per-host history. Reopen the terminal for fresh data.
- Stop the server and run node scripts/backup.js for a verified snapshot. Keep the backups folder private. Recovery instructions are in WINDOWS_SETUP.md.

See [implementation status](IMPLEMENTATION_STATUS.md), [roadmap](ROADMAP.md), [architecture](ARCHITECTURE.md), [tests](TESTING.md), [security](SECURITY.md), [API](API_DOCUMENTATION.md), [save format](DATABASE_SCHEMA.md), [Windows](WINDOWS_SETUP.md), [macOS](MACOS_SETUP.md) and [changes](../CHANGELOG.md).

## Dashboard and monitoring

The landing page now uses a local SVG operations-room illustration, a collapsible sidebar and real case, telemetry, mentor and career data. Open **Operations** for the original rank consoles. Use the dashboard icon to return. **Ctrl+K** or **Cmd+K** opens the command menu. Search case titles, IPs, indicators, users, assets, log text and available tools. Environment expands to identity, firewall, mail and cloud views. Select a department to open its assets or linked cases. The expanded network view offers zoom and scrolling. It groups assets logically and does not assert observed packet routes.

- Critical and high counts include open tickets. Active incidents count all unsubmitted cases. MTTR means mean time to the first acknowledgment. Missing samples display a dash. The posture estimate subtracts the highest open severity weight per host from the inventory count, divides by inventory size, then rounds to a percentage. Critical, High, Medium and Low weigh 1, .75, .5 and .25. This is a simulation indicator.
- KPI comparisons use prior compatible shift records. Without prior records, sparklines use the current shift where possible. The alert chart bins arrival times by current or final severity, using simulated elapsed time across shifts. Historical rows without severity or start time are excluded. Toggle a legend entry or choose a range. Top events rank individual cases by retained matching IP observations. Select a row to inspect those events.
- Select a progress meter for investigation objectives. Ask the local mentor through the advisor. Independent assistance affects credit and assessment coaching remains locked. Select My Progress to review the existing promotion gates. Unmeasured skills display a dash. The final XP scale is the existing level display cap, not a new promotion gate.
- The SIEM supports scrolling within a result page, expandable event records, query highlighting and source filters. The EDR, NDR, identity, firewall and cloud views are filters and investigation shortcuts over the current synthetic telemetry. No external connections or agent installations are involved.

See UI_PLAN.md for the redesign audit and implementation approach. The browser smoke test uses a temporary database. Set SOC_CAPTURE=1 for local screenshots of an accelerated Guided lab.

## Project folders

Run commands from the project root. Double-click **Start SOCForgeSIM.cmd** as usual.

- **backend/** contains the Node server, simulation engine, mentor and workplace logic.
- **frontend/** contains the browser entry page, JavaScript and stylesheets.
- **shared/** contains query and simulated terminal logic.
- **data/** holds the active soc.sqlite save. If an older server still has the original root save open, stop it first. The updated launcher migrates the save after the lock clears. If both paths contain saves, startup stops without overwriting either.
- **backups/** holds dated snapshots. Run node scripts/backup.js with the server stopped.
- **scripts/** contains the backup utility.
- **tests/** contains the Node and Edge tests.
- **docs/** contains documentation and the screenshots subfolder.
