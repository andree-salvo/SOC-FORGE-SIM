# SocForgeSIM — Enterprise SOC Simulation & AI Training Platform Expansion

## 1. Project Overview

I want to expand my existing project, SocForgeSIM, into a comprehensive, immersive, real-time Security Operations Center (SOC) simulation and cybersecurity training platform.

The objective is to replicate the daily responsibilities, operational workflows, technical tools, organizational structure, and working environment of a real enterprise Security Operations Center.

The simulator should allow me to develop practical cybersecurity experience through realistic security investigations, incident response, threat hunting, detection engineering, security automation, and enterprise cyber defense.

SocForgeSIM is exclusively for my personal use and professional development.

All infrastructure, employees, security events, attack scenarios, network traffic, vulnerabilities, and response actions must operate entirely within a controlled, simulated environment. No simulated attack or response action should affect my actual computer, external networks, or real organizations.

## 2. Existing Codebase Requirements

Before implementing any changes, thoroughly review the existing SocForgeSIM project, including:

- Frontend and backend architecture.
- Existing UI components and navigation.
- Database schema and storage mechanisms.
- Simulation engine.
- Security modules.
- AI SOC Mentor integration.
- Career progression and ranking system.
- XP and competency tracking.
- Incident management workflows.
- Existing API endpoints.
- Dependencies and configuration files.
- Windows and macOS compatibility.

Identify which requested features already exist, which require improvements, and which need to be implemented.

Do not unnecessarily rebuild, remove, duplicate, or replace existing functionality.

Preserve existing saved data, user progression, investigations, settings, and AI Mentor history.

Create a development roadmap and implement the following requirements in manageable, testable phases.

## 3. Realistic SOC Workplace Environment

Transform SocForgeSIM into a persistent virtual cybersecurity workplace.

### SOC Shift System

Implement a realistic shift-based operational system that includes:

- Clock-in and clock-out functionality.
- Morning, afternoon, overnight, and weekend shifts.
- Configurable 8-hour and 12-hour simulated shifts.
- Adjustable simulation speed.
- Pause and resume functionality.
- Randomized security workloads.
- Incoming security alerts throughout shifts.
- Outstanding incidents from previous shifts.
- Shift handover documentation.
- Assigned investigation objectives.
- Scheduled maintenance windows.
- Emergency incident assignments.
- End-of-shift performance reviews.
- Historical shift records.

The simulator should continue generating realistic activity while a simulation session is running.

Allow me to configure whether the simulation pauses when I exit or continues operating on the host server.

### Daily SOC Briefing

Upon starting a shift, generate a personalized briefing containing:

- Current enterprise security posture.
- Overnight security activity.
- Critical and high-priority alerts.
- Unresolved incidents.
- Newly discovered vulnerabilities.
- Threat intelligence updates.
- Assigned investigation objectives.
- Upcoming maintenance activities.
- Recommended training objectives.
- SOC Manager instructions.

Briefings must reflect the actual simulation state rather than displaying randomly generated information unrelated to the environment.

## 4. AI SOC Coworkers and Organizational Hierarchy

Create an AI-powered cybersecurity department that operates alongside the user.

Implement simulated employees representing:

- Chief Information Security Officer (CISO).
- SOC Manager.
- SOC Team Lead.
- L3 Senior SOC Analysts.
- L2 Incident Response Analysts.
- L1 SOC Analysts.
- Junior SOC Analysts.
- Threat Intelligence Analysts.
- Detection Engineers.
- Digital Forensics Analysts.
- Vulnerability Management Analysts.
- Network Administrators.
- System Administrators.
- Cloud Security Engineers.
- GRC Analysts.
- IT Help Desk personnel.

Each AI employee should have:

- Name and professional profile.
- Assigned department.
- Technical specialization.
- Experience level.
- Work schedule.
- Availability status.
- Assigned workload.
- Individual responsibilities.
- Role-based permissions.
- Conversation history.
- Realistic communication behavior.

AI coworkers should be capable of receiving escalations, reviewing evidence, providing technical assistance, requesting information, assigning tasks, and performing authorized simulated responsibilities.

Their actions must be validated by the simulation engine.

AI coworkers should not automatically complete my assigned investigations unless I explicitly request assistance and the current training mode permits it.

### Internal Communication Platform

Create an internal communication system inspired by Microsoft Teams and Slack.

Include:

- Direct messages.
- Department channels.
- SOC operations channels.
- Incident response channels.
- Threat intelligence channels.
- Emergency communication channels.
- Incident war rooms.
- Notifications.
- Employee availability indicators.
- Evidence and incident ticket attachments.
- Searchable conversation history.

Allow me to communicate with AI coworkers, request assistance, escalate incidents, coordinate containment activities, and receive operational updates.

## 5. Corporate Email System

Implement a realistic simulated enterprise email platform.

Generate emails such as:

- Employee-reported phishing messages.
- Suspicious attachment reports.
- Security advisories.
- Vulnerability notifications.
- Management requests.
- Maintenance announcements.
- Incident escalation notifications.
- Threat intelligence reports.
- Policy updates.
- Business communications.
- IT support requests.
- Legitimate and suspicious external emails.

Include inbox, sent messages, drafts, archived messages, attachments, search, filtering, and reporting functionality.

Allow investigations of:

- Email headers.
- Sender information.
- Reply-to addresses.
- SPF, DKIM, and DMARC results.
- Embedded URLs.
- Attachment metadata.
- Simulated file hashes.
- Email delivery history.
- Affected recipients.
- Phishing campaign scope.

All emails and attachments must be synthetic and safe to inspect.

## 6. Enterprise Security Tool Ecosystem

Expand the existing security modules into a fully integrated enterprise cybersecurity tool ecosystem.

The tools should be inspired by industry-standard security platforms while maintaining SocForgeSIM's own branding and interface.

### SIEM — Security Information and Event Management

Inspired by Splunk and Microsoft Sentinel.

Implement:

- Real-time security log ingestion.
- Searchable event logs.
- Event correlation.
- Alert generation.
- Detection rules.
- Query editor.
- KQL and SPL query support.
- Time-range filtering.
- Saved searches.
- Custom dashboards.
- Alert severity classifications.
- Investigation timelines.
- Event enrichment.
- Log source management.
- Detection coverage monitoring.
- Alert suppression and tuning.
- False-positive management.

Support realistic synthetic telemetry from Windows, Linux, Active Directory, firewalls, DNS, DHCP, VPN, email, cloud services, authentication systems, and endpoint security tools.

### EDR — Endpoint Detection and Response

Inspired by CrowdStrike Falcon and Microsoft Defender for Endpoint.

Implement:

- Endpoint inventory.
- Process tree visualization.
- Parent-child process relationships.
- Command-line activity.
- File execution history.
- Endpoint network connections.
- Registry activity.
- User sessions.
- File hash analysis.
- Endpoint security alerts.
- Simulated endpoint isolation.
- File quarantine.
- Process termination.
- Endpoint investigation timelines.
- Endpoint recovery.
- Security agent health monitoring.

### NDR — Network Detection and Response

Inspired by Zeek and Darktrace.

Implement:

- Network traffic monitoring.
- Network flow analysis.
- Protocol analysis.
- DNS activity.
- Suspicious outbound connections.
- Internal network communication.
- Network anomaly detection.
- Beaconing detection.
- Lateral movement indicators.
- Data transfer monitoring.
- Network investigation timelines.

### SOAR — Security Orchestration, Automation, and Response

Implement:

- Automated response playbooks.
- Visual playbook builder.
- Conditional workflows.
- Approval requirements.
- Automated IOC enrichment.
- Automated ticket creation.
- Simulated containment workflows.
- Playbook execution history.
- Error handling.
- Workflow testing.
- Rollback functionality where supported.

All automated actions must remain subject to role-based permissions and simulator validation.

### Threat Intelligence Platform

Inspired by VirusTotal and MISP.

Implement:

- IOC lookup.
- IP address reputation.
- Domain reputation.
- URL analysis.
- File hash reputation.
- Threat actor profiles.
- Malware family profiles.
- Threat campaigns.
- Intelligence confidence levels.
- Threat intelligence feeds.
- MITRE ATT&CK mapping.
- IOC watchlists.
- Intelligence report creation.
- Indicator expiration.
- Intelligence correlation with active incidents.

Use synthetic threat intelligence by default.

### Vulnerability Management

Inspired by Tenable and Qualys.

Implement:

- Simulated vulnerability scanning.
- Asset vulnerability inventories.
- CVE identification.
- CVSS scoring.
- Exploitability assessment.
- Vulnerability prioritization.
- Asset criticality.
- Risk-based remediation.
- Patch recommendations.
- Remediation deadlines.
- Vulnerability exceptions.
- Rescanning.
- Historical vulnerability trends.

### Identity and Access Management

Inspired by Active Directory and Microsoft Entra ID.

Implement:

- User accounts.
- Security groups.
- Organizational units.
- Service accounts.
- Privileged accounts.
- Authentication history.
- Failed login monitoring.
- MFA activity.
- Account lockouts.
- Password reset workflows.
- Account disabling and enabling.
- Session revocation.
- Permission auditing.
- Privilege escalation detection.
- Conditional access policies.

### Firewall Management

Implement:

- Firewall rule management.
- Inbound and outbound traffic policies.
- Simulated IP and domain blocking.
- Network segmentation.
- Firewall event logs.
- Rule testing.
- Temporary blocking rules.
- Rule expiration.
- Change approval workflows.
- Configuration history.
- Business impact assessment.

### Email Security

Implement:

- Phishing detection.
- Spam filtering.
- Email quarantine.
- Attachment analysis.
- URL reputation.
- Sender blocking.
- Email authentication analysis.
- Campaign investigation.
- Simulated message removal from affected mailboxes.

### Digital Forensics

Implement:

- Evidence collection.
- Simulated memory analysis.
- Simulated disk analysis.
- File system artifacts.
- Browser activity.
- Registry artifacts.
- Process execution history.
- Timeline reconstruction.
- Evidence hashing.
- Chain of custody.
- Evidence integrity validation.
- Forensic investigation reports.

### Data Loss Prevention

Implement:

- Sensitive data classifications.
- Unauthorized file transfers.
- Suspicious uploads.
- Email data leakage.
- Simulated removable media activity.
- Data exfiltration alerts.
- DLP policy violations.
- Insider threat investigations.

### Cloud Security

Implement simulated cloud environments representing AWS, Azure, and Google Cloud.

Include:

- Cloud asset inventory.
- Cloud authentication logs.
- IAM permissions.
- Misconfiguration detection.
- Suspicious API activity.
- Public storage exposure.
- Privileged account activity.
- Cloud security alerts.
- Cloud incident investigations.
- Simulated cloud containment actions.

### Network Packet Analysis

Inspired by Wireshark.

Implement:

- Synthetic packet captures.
- Packet inspection.
- Protocol filtering.
- Source and destination analysis.
- TCP and UDP traffic.
- DNS queries.
- HTTP and HTTPS metadata.
- Connection reconstruction.
- Packet investigation bookmarks.
- Safe synthetic PCAP exports.

All modules must share a consistent simulation state. Actions performed in one module should produce appropriate consequences and telemetry in other modules.

## 7. Persistent Dynamic Enterprise Environment

Create a fictional enterprise organization that I am responsible for defending.

Include configurable departments such as:

- Executive Leadership.
- Finance.
- Human Resources.
- Information Technology.
- Cybersecurity.
- Engineering.
- Operations.
- Legal.
- Marketing.
- Customer Support.

Generate a configurable number of simulated employees and assets.

### Enterprise Asset Inventory

Include:

- Windows workstations.
- macOS workstations.
- Linux systems.
- Windows servers.
- Linux servers.
- Domain controllers.
- Database servers.
- Web servers.
- File servers.
- Email servers.
- Cloud resources.
- Firewalls.
- Routers.
- Switches.
- VPN gateways.
- Service accounts.
- Mobile devices.

Every asset should contain:

- Unique asset identifier.
- Hostname.
- Simulated IP address.
- Operating system.
- Department.
- Assigned employee.
- Asset owner.
- Installed software.
- Vulnerabilities.
- Patch status.
- Network segment.
- Business criticality.
- Security status.
- Historical activity.
- Active incidents.
- Security control coverage.

### Interactive Network Topology

Create an interactive enterprise network map that visualizes:

- Network segments.
- Department networks.
- Internal and external connections.
- Cloud infrastructure.
- Firewalls.
- Critical servers.
- Workstations.
- Compromised assets.
- Suspicious network activity.
- Isolated endpoints.
- Potential lateral movement.
- Active incident scope.

Allow assets to be selected directly from the topology for investigation.

Only display compromise information that has been discovered through authorized investigations or security detections. Hidden attacker activity must not be automatically revealed to the analyst.

## 8. Dynamic Cyberattack Simulation Engine

Improve the simulation engine so incidents evolve dynamically rather than following static, predetermined investigations.

Support scenarios including:

- Brute-force authentication.
- Password spraying.
- Credential compromise.
- Phishing campaigns.
- Business email compromise.
- Suspicious PowerShell activity.
- Malware infections.
- Ransomware outbreaks.
- Insider threats.
- Data exfiltration.
- Privilege escalation.
- Active Directory compromise.
- Lateral movement.
- Command-and-control activity.
- Web application compromise.
- Cloud infrastructure compromise.
- Supply chain compromise.
- Advanced persistent threats.
- Multi-stage coordinated attacks.

Each scenario should include:

- Initial conditions.
- Hidden incident ground truth.
- Simulated attacker objectives.
- Affected assets.
- Relevant security telemetry.
- Observable indicators.
- MITRE ATT&CK mappings.
- Attack progression states.
- Detection opportunities.
- Containment opportunities.
- Business impact.
- Investigation completion criteria.
- Multiple valid response strategies.

Simulated threats should react to analyst decisions.

For example:

- Delayed investigations may increase incident scope.
- Effective containment may stop simulated lateral movement.
- Incomplete remediation may allow an incident to recur.
- Unnecessary containment may disrupt business operations.
- Missed evidence may result in an incomplete investigation.
- Successful detection improvements may identify future threats earlier.

Use safe state-machine-based simulation and synthetic event generation. Do not execute actual malware, exploits, credential attacks, or unrestricted system commands.

### False Positive and Benign Activity Engine

Generate realistic legitimate enterprise activity, including:

- Authorized administrative scripts.
- Software installations.
- Scheduled tasks.
- Employee authentication.
- Backup operations.
- Security scans.
- Maintenance activities.
- Legitimate large file transfers.
- VPN connections.
- Approved remote administration.
- Routine cloud activity.

Not every alert should represent a genuine security incident.

Require analysts to distinguish between true positives, false positives, suspicious activity, and insufficient evidence.

### Difficulty System

Support:

- Beginner.
- Intermediate.
- Advanced.
- Expert.
- Adaptive difficulty.

Difficulty should influence investigation complexity, available evidence, alert volume, attack progression, time pressure, and AI assistance.

## 9. Incident Management and SLA System

Implement a professional incident management platform inspired by enterprise ITSM and security incident response systems.

Support:

- Unique incident identifiers.
- Incident creation.
- Alert-to-incident conversion.
- Incident assignment.
- Severity classification.
- Priority classification.
- Investigation status.
- Incident ownership.
- Escalation workflows.
- Related alerts.
- Affected assets.
- Evidence attachments.
- Investigation notes.
- Response actions.
- Incident timelines.
- SLA deadlines.
- Resolution summaries.
- Closure approvals.
- Incident reopening.

Implement incident lifecycle stages:

1. New.
2. Acknowledged.
3. Triage.
4. Investigation.
5. Escalated.
6. Containment.
7. Eradication.
8. Recovery.
9. Monitoring.
10. Resolved.
11. Closed.

Allow appropriate workflow variations rather than requiring every incident to follow an identical sequence.

Track:

- Mean Time to Detect (MTTD).
- Mean Time to Acknowledge (MTTA).
- Mean Time to Respond (MTTR).
- Mean Time to Contain (MTTC).
- Mean Time to Resolve.
- SLA compliance.
- Escalation accuracy.
- Incident classification accuracy.
- Investigation completeness.
- Incident recurrence.

## 10. Incident War Room

Create dedicated incident war rooms for critical and high-severity incidents.

Include:

- Real-time communication.
- Assigned incident responders.
- Incident commander.
- Shared investigation timeline.
- Affected asset overview.
- Evidence sharing.
- Assigned response tasks.
- Containment status.
- Business impact assessment.
- Executive updates.
- Incident action history.
- Recovery objectives.

AI coworkers should participate according to their assigned roles and available evidence.

## 11. AI SOC Mentor and Adaptive Training

Expand the existing AI SOC Mentor into a fully integrated, context-aware training system.

The mentor should act as an experienced Senior SOC Analyst and provide realistic technical mentorship.

Support training for Junior SOC where applicable, L1, L2, and L3.

### L1 Training

Focus on:

- Security monitoring.
- Alert triage.
- Log analysis.
- Event correlation.
- IOC identification.
- Phishing investigations.
- Threat intelligence enrichment.
- True-positive and false-positive classification.
- Severity assessment.
- Incident documentation.
- Escalation procedures.

### L2 Training

Focus on:

- Advanced incident investigations.
- Endpoint analysis.
- Network traffic analysis.
- Incident scoping.
- Evidence preservation.
- Endpoint isolation.
- Account containment.
- Threat mitigation.
- Eradication.
- Remediation.
- Recovery validation.
- Timeline reconstruction.

### L3 Training

Focus on:

- Advanced threat hunting.
- Digital forensics.
- Safe malware artifact analysis.
- Detection engineering.
- Sigma, KQL, and SPL development.
- MITRE ATT&CK mapping.
- Root cause analysis.
- Detection coverage.
- Security automation.
- SOAR development.
- Complex incident response.

### Training Modes

Implement:

**Guided Mode**

Detailed step-by-step guidance, interface highlighting, technical explanations, and immediate feedback.

**Assisted Mode**

Limited guidance, optional hints, and feedback when significant mistakes occur.

**Independent Mode**

Independent investigations with assistance available only when requested and comprehensive post-incident feedback.

**Assessment Mode**

No hints, direct answers, or mentor assistance. Evaluate independent technical competency and promotion eligibility.

### Context-Aware AI Guidance

The AI Mentor must understand:

- Current SOC rank.
- Active investigation.
- Available security alerts.
- Accessible evidence.
- Current incident status.
- Previously completed actions.
- Current training objectives.
- Available tools.
- Role-based permissions.
- Remaining SLA time.
- Historical performance.
- Technical strengths and weaknesses.

The AI must not fabricate evidence, reveal hidden ground truth, or automatically perform the analyst's responsibilities.

### Interactive Training Steps

Each training step should provide:

- Investigation objective.
- Recommended action.
- Relevant security tool.
- Navigation instructions.
- Evidence to review.
- Technical explanation.
- Optional hints.
- Completion criteria.

Validate completed objectives through actual simulator activity.

Support multiple valid investigation approaches.

### Personalized Learning

Track:

- Technical strengths.
- Technical weaknesses.
- Recurring mistakes.
- Investigation habits.
- Hint usage.
- Independent performance.
- Training completion.
- Recommended learning objectives.
- Promotion readiness.

Gradually reduce guidance as competency improves.

## 12. Interactive Simulated Terminal

Create a simulated command-line environment supporting:

- Windows Command Prompt.
- Windows PowerShell.
- Linux Bash.
- Network troubleshooting commands.

Support safe simulated commands such as:

- ipconfig
- ifconfig
- ip addr
- ping
- tracert
- traceroute
- netstat
- nslookup
- dig
- whoami
- hostname
- tasklist
- Get-Process
- Get-WinEvent
- Get-NetTCPConnection
- Get-Service
- Get-FileHash
- ps
- ss
- grep
- cat
- journalctl
- systemctl

Command output must reflect the selected simulated asset and its current state.

Include:

- Command history.
- Autocomplete.
- Command documentation.
- Multiple terminal sessions.
- Asset selection.
- Output filtering.
- Copyable results.
- AI Mentor guidance.
- Command validation.

Do not execute these commands directly against my actual operating system. Implement an isolated command interpreter that returns synthetic results.

## 13. Investigation Notebook and Evidence Locker

Create a persistent investigation notebook that allows me to document:

- Investigation objectives.
- Initial hypotheses.
- Evidence discovered.
- Indicators of compromise.
- Relevant security events.
- Analyst observations.
- Investigation timelines.
- Technical findings.
- Response recommendations.
- Final conclusions.

Allow evidence to be bookmarked directly from SIEM, EDR, NDR, email security, threat intelligence, and other modules.

### Digital Evidence Locker

Include:

- Evidence identifiers.
- Collection timestamps.
- Evidence sources.
- Simulated file hashes.
- Evidence integrity.
- Chain of custody.
- Analyst annotations.
- Related incidents.
- Evidence export.

Evidence records should be protected from unauthorized modification.

## 14. MITRE ATT&CK Navigator

Implement an interactive MITRE ATT&CK matrix.

Include:

- Tactics.
- Techniques.
- Sub-techniques.
- Technique descriptions.
- Related security events.
- Associated incidents.
- Detection coverage.
- Investigation history.
- Detection gaps.
- Relevant training scenarios.

Allow analysts to map observed adversary behavior to relevant techniques.

Distinguish between suspected techniques, confirmed techniques, and techniques that are not yet supported by available evidence.

## 15. Detection Engineering Studio

Create a dedicated detection engineering workspace.

Support:

- Sigma rule development.
- KQL query development.
- SPL query development.
- Detection rule editing.
- Rule syntax validation.
- Rule testing against synthetic logs.
- Historical event testing.
- False-positive analysis.
- Detection tuning.
- Rule version history.
- Rule deployment.
- Rule rollback.
- Detection coverage analysis.

Implement an appropriate query parser or clearly documented supported subset of each query language.

Detection rules should influence future alert generation within the simulator.

## 16. Threat Hunting Sandbox

Create a proactive threat hunting environment.

Include:

- Hypothesis-driven investigations.
- Searchable historical telemetry.
- Hidden simulated threats.
- IOC-based hunting.
- Behavioral hunting.
- Anomaly analysis.
- MITRE ATT&CK-based hunting.
- Custom queries.
- Investigation bookmarks.
- Threat hunting reports.
- Detection recommendations.

Threat hunting should not require an existing security alert.

Reward analysts for discovering previously undetected simulated threats through valid investigative evidence.

## 17. Attack Replay and Post-Incident Review

Implement an attack replay system that becomes available after an investigation or assessment has been completed.

Include:

- Complete incident timeline.
- Simulated attack progression.
- Detection opportunities.
- Analyst actions.
- Missed evidence.
- Containment decisions.
- Remediation effectiveness.
- Alternative investigation approaches.
- Business impact.
- Root cause.
- MITRE ATT&CK techniques.
- Lessons learned.

Provide timeline controls for:

- Play.
- Pause.
- Rewind.
- Fast-forward.
- Event-by-event navigation.
- Playback speed.

Clearly distinguish what was observable during the investigation from information revealed only after completion.

## 18. Patch Management and Disaster Recovery

### Patch Management

Implement:

- Missing patch identification.
- Patch prioritization.
- Patch deployment scheduling.
- Maintenance windows.
- Change approvals.
- Patch installation results.
- Failed patch scenarios.
- Compatibility issues.
- Rollback.
- Post-patch validation.
- Vulnerability rescanning.

### Disaster Recovery

Implement:

- Simulated system backups.
- Backup integrity verification.
- Recovery points.
- System restoration.
- Recovery Time Objectives (RTO).
- Recovery Point Objectives (RPO).
- Business continuity.
- Service availability monitoring.
- Recovery validation.
- Post-recovery security monitoring.

Recovery actions should have realistic simulated consequences and require appropriate authorization.

## 19. Enterprise Business Impact System

Make analyst decisions influence organizational operations.

Track:

- Compromised assets.
- Service availability.
- Employee productivity.
- Department downtime.
- Data exposure.
- Business disruption.
- Recovery costs.
- Incident severity.
- Organizational risk.
- Security control effectiveness.

For example, isolating a critical production server may contain a threat but also disrupt business operations.

Require analysts to consider asset criticality, evidence, incident severity, and operational impact before performing response actions.

Avoid rewarding unnecessary containment simply because it stops simulated activity.

## 20. GRC and Compliance Module

Implement a Governance, Risk, and Compliance workspace.

Support simulated activities involving:

- NIST Cybersecurity Framework.
- NIST SP 800-53.
- ISO/IEC 27001.
- CIS Controls.
- SOC 2.
- HIPAA where relevant to the selected fictional organization.

Include:

- Risk assessments.
- Risk registers.
- Security control inventories.
- Control effectiveness.
- Compliance gap assessments.
- Policy management.
- Audit evidence.
- Risk treatment plans.
- Remediation tracking.
- Security exceptions.
- Third-party risk assessments.
- Incident-related compliance reporting.

Security incidents should influence relevant organizational risks and control assessments.

Clearly label all compliance results as simulation-based rather than actual certifications or audit determinations.

## 21. Enterprise Security Posture Dashboard

Create a centralized executive security dashboard.

Display:

- Overall security posture score.
- Enterprise risk level.
- Total monitored assets.
- Compromised assets.
- Suspicious assets.
- Isolated endpoints.
- Active security incidents.
- Open vulnerabilities.
- Critical vulnerabilities.
- Detection coverage.
- Security control effectiveness.
- SLA compliance.
- Incident response metrics.
- Department risk levels.
- Business impact.
- Threat trends.
- Security posture history.

Include interactive charts, filters, historical comparisons, and drill-down functionality.

All metrics must be calculated from actual simulation data rather than decorative or hardcoded values.

## 22. Career Progression and Ranking System

Preserve and expand the existing career progression system.

Support the following ranks:

- Junior SOC Analyst, if already supported.
- L1 SOC Analyst.
- L2 Incident Response Analyst.
- L3 Senior SOC Analyst / Threat Hunter.

Maintain the existing rank thresholds and progression rules unless changes are necessary and approved.

Implement:

- Persistent XP.
- Analyst levels.
- Rank progression.
- Technical competency scores.
- Achievements.
- Training completion.
- Investigation accuracy.
- Incident response effectiveness.
- Independent assessment results.
- Promotion readiness.
- Historical performance.

### Competency Categories

Track proficiency across:

- Security monitoring.
- Alert triage.
- SIEM analysis.
- Log correlation.
- Endpoint security.
- Network security.
- Threat intelligence.
- Incident response.
- Digital forensics.
- Threat hunting.
- Detection engineering.
- Security automation.
- Vulnerability management.
- Identity security.
- Cloud security.
- Incident documentation.
- Risk management.

Use a transparent competency scoring system.

Promotions should require demonstrated technical competency and practical assessments rather than XP alone.

Prevent repetitive low-difficulty tasks from being exploited to gain unlimited XP.

Distinguish guided performance from independent performance.

## 23. Analyst Performance Dashboard

Create a dedicated personal career dashboard.

Display:

- Current SOC rank.
- Current analyst level.
- Total XP.
- XP required for the next level.
- Promotion readiness.
- Technical competency scores.
- Completed investigations.
- Successful incident resolutions.
- Investigation accuracy.
- False-positive classification accuracy.
- SLA compliance.
- Average response time.
- Containment effectiveness.
- Training completion.
- Independent assessment scores.
- AI Mentor feedback.
- Recent achievements.
- Performance trends.
- Recommended areas of improvement.

Include interactive charts, competency comparisons, historical performance, and personalized learning recommendations.

## 24. Security Knowledge Base

Implement an integrated cybersecurity knowledge base.

Include:

- SOC standard operating procedures.
- Incident response playbooks.
- Investigation checklists.
- Security terminology.
- Windows Event IDs.
- Linux log references.
- Network protocols.
- Common attack indicators.
- SIEM query examples.
- EDR investigation procedures.
- MITRE ATT&CK references.
- CVE and CVSS explanations.
- Evidence handling procedures.
- Escalation guidelines.
- Containment and remediation procedures.

Allow searching, filtering, bookmarking, and linking knowledge articles to active investigations.

The AI Mentor should reference relevant knowledge base content when providing guidance.

## 25. Custom Scenario Builder

Create a scenario development workspace that allows me to design custom cybersecurity investigations.

Support configuration of:

- Scenario name.
- Scenario description.
- Difficulty.
- Recommended SOC rank.
- Enterprise environment.
- Affected employees.
- Affected assets.
- Initial security events.
- Synthetic logs.
- Indicators of compromise.
- Simulated attack progression.
- MITRE ATT&CK techniques.
- Investigation objectives.
- Available evidence.
- Hidden ground truth.
- Containment conditions.
- Business impact.
- Completion criteria.
- Scoring requirements.

Include scenario validation, preview, testing, saving, importing, exporting, and replaying.

Allow AI-assisted generation of safe synthetic scenarios using structured schemas and validated simulation events.

## 26. Technical Interview Preparation

Implement an AI-powered cybersecurity interview preparation module.

Support interviews for:

- SOC Analyst L1.
- SOC Analyst L2.
- SOC Analyst L3.
- Cyber Defense Analyst.
- Incident Response Analyst.
- Threat Intelligence Analyst.
- Threat Hunter.
- Vulnerability Management Analyst.
- Detection Engineer.
- Cybersecurity Analyst.

Include:

- Technical questions.
- Scenario-based questions.
- Behavioral questions.
- Log interpretation exercises.
- Incident response exercises.
- Query-writing exercises.
- Practical investigations.
- Timed assessments.
- Personalized feedback.
- Suggested improvements.
- Historical interview scores.

Allow the AI interviewer to generate questions based on my demonstrated strengths, weaknesses, and previous simulation performance.

## 27. Certification Training

Create optional learning paths aligned with relevant certification objectives, including:

- CompTIA Security+.
- CompTIA CySA+.
- Blue Team Level 1 (BTL1).
- Microsoft SC-200.
- CompTIA Network+.
- CompTIA PenTest+ where relevant to defensive understanding.
- GIAC Certified Incident Handler (GCIH).
- GIAC Certified Intrusion Analyst (GCIA).

Include:

- Learning objectives.
- Practice questions.
- Practical scenarios.
- Knowledge assessments.
- Competency tracking.
- Recommended study areas.
- AI Mentor explanations.

Use original training content and publicly documented certification objectives. Do not reproduce proprietary exam questions or claim that simulation completion grants official certifications.

## 28. Portfolio Report Generator

Implement a professional report generation system that allows me to export completed simulation work for my cybersecurity portfolio.

Support:

- Incident investigation reports.
- Incident response reports.
- Threat hunting reports.
- Digital forensics reports.
- Vulnerability assessment reports.
- Detection engineering reports.
- Risk assessment reports.
- Executive incident summaries.
- After-action reviews.
- SOC shift reports.
- Technical competency summaries.

Include export formats such as:

- PDF.
- Markdown.
- JSON.
- CSV.
- HTML.

Reports should include relevant evidence, investigation timelines, findings, response actions, technical explanations, and lessons learned.

All exported reports must clearly state that the activities were performed within SocForgeSIM's simulated training environment.

Do not misrepresent simulated experience as professional employment or actual enterprise incident response experience.

## 29. Sandbox Snapshots, Backups, and Recovery

Implement:

- Automatic saving.
- Manual saving.
- Simulation snapshots.
- Restore points.
- Database backups.
- Backup verification.
- Scenario resets.
- Incident replay.
- Profile export.
- Profile import.
- Save recovery.
- Configurable autosave intervals.

Allow me to restore the simulation to a previous state without corrupting career progression or duplicating XP rewards.

Keep scenario replay progression separate from permanent career progression where appropriate.

Require confirmation before destructive resets or saved-data deletion.

## 30. Windows and macOS Cross-Device Compatibility

SocForgeSIM is exclusively for my personal use.

My main Windows PC will act as my primary simulator host, but I also want to transfer the project folder to my MacBook and launch the simulator there.

Implement two operating modes.

### Local Simulation Mode

- Run the simulator independently on the current device.
- Support Windows and macOS.
- Use a local backend, database, and simulation engine.
- Maintain an independent local profile.
- Support local backups and recovery.

### Remote Host Mode

- Connect to my main Windows PC.
- Use the existing host backend and simulation engine.
- Access the same saved career progression.
- Synchronize active investigations.
- Synchronize AI Mentor conversations.
- Synchronize training progress.
- Synchronize incident and enterprise state.
- Support local network connectivity.
- Support Tailscale connectivity.
- Remember configured host addresses.
- Monitor connection status.
- Automatically reconnect when appropriate.

Implement a professional connection selection screen.

Provide Windows and macOS startup scripts, dependency installation instructions, environment configuration, and troubleshooting documentation.

Prevent duplicate simulation engines, conflicting database writes, duplicate incident processing, and duplicate XP rewards.

The remote client should communicate through authorized backend APIs rather than connecting directly to the host database.

Do not require public hosting, public port forwarding, multi-user registration, or cloud infrastructure.

## 31. User Interface and User Experience

Maintain a professional enterprise SOC aesthetic.

Preserve the existing SocForgeSIM branding and visual identity.

Implement:

- Consistent dark-mode interface.
- Optional light mode.
- Collapsible navigation sidebar.
- Global search.
- Notification center.
- AI Mentor sidebar.
- Internal communication panel.
- Corporate email inbox.
- Analyst profile.
- Real-time incident indicators.
- Interactive dashboards.
- Resizable investigation panels.
- Searchable tables.
- Advanced filters.
- Keyboard shortcuts.
- Context menus.
- Breadcrumb navigation.
- Loading indicators.
- Empty states.
- Error states.
- Responsive layouts.
- Accessible color contrast.
- Configurable dashboard widgets.

The interface should resemble professional enterprise cybersecurity software rather than a traditional video game.

Prioritize functionality, usability, investigation efficiency, and realistic SOC workflows.

Avoid creating decorative modules that do not connect to the underlying simulation.

## 32. Real-Time Simulation Architecture

Use the existing project architecture wherever possible.

Ensure that all modules communicate through a centralized simulation state and validated backend services.

Implement or improve:

- Event-driven simulation architecture.
- Centralized event processing.
- Persistent state management.
- Real-time WebSocket updates or an equivalent mechanism.
- Background task processing.
- Simulation clock.
- Event scheduling.
- Deterministic scenario execution where appropriate.
- Seeded randomization.
- Cross-module event correlation.
- Transactional database operations.
- Idempotent response actions.
- Reliable session recovery.
- Structured audit logging.
- API validation.
- Error handling.

The simulation engine should be the authoritative source of truth.

AI-generated content must not directly modify simulation state without passing through validated backend services.

## 33. AI Integration and Security

Use AI services for:

- SOC mentorship.
- AI coworker communication.
- Personalized training.
- Incident debriefing.
- Scenario generation.
- Technical explanations.
- Interview preparation.
- Learning recommendations.
- Report assistance.

Implement:

- Secure server-side API integration.
- Environment-based API key management.
- Configurable AI model selection.
- Token usage monitoring.
- API cost tracking.
- Rate limiting.
- Conversation context management.
- Structured AI responses.
- Response validation.
- Retry handling.
- AI service availability monitoring.
- Graceful fallback when AI services are unavailable.

Treat all simulated logs, emails, attachments, and external content as untrusted data.

Prevent prompt injection from simulated evidence.

Do not provide active-investigation AI components with unrestricted access to hidden scenario ground truth.

The AI must not:

- Fabricate investigation evidence.
- Bypass analyst permissions.
- Modify XP directly.
- Approve its own assessments.
- Reveal hidden answers during assessment mode.
- Execute unrestricted commands.
- Access unrelated files on my computer.
- Perform actual external network attacks.
- Modify real firewall rules or operating system accounts.

The simulator should remain functional when the AI service is unavailable, with appropriate non-AI fallback workflows.

## 34. Security and Safety Requirements

SocForgeSIM must remain a controlled educational simulation.

Implement:

- Role-based access controls.
- Secure session management.
- Input validation.
- Output sanitization.
- API authorization.
- Secure configuration storage.
- Restricted network access.
- Safe file handling.
- Audit logs.
- Database integrity validation.
- Protection against duplicate actions.
- Secure backup handling.
- Explicit confirmation for destructive operations.

Use reserved documentation IP address ranges, fictional domains, synthetic identities, and nonfunctional simulated malicious artifacts where appropriate.

Never execute actual malware or exploit code.

Never perform unauthorized network scanning.

Never send simulated phishing messages to real recipients.

Never perform real endpoint isolation, account disabling, firewall changes, or network containment.

All security response actions must modify only the simulated enterprise environment.

## 35. Performance and Optimization

Optimize SocForgeSIM for personal use on my Windows PC and MacBook.

Implement:

- Efficient telemetry generation.
- Paginated security logs.
- Indexed database queries.
- Virtualized large tables.
- Lazy loading.
- Background processing.
- Configurable event retention.
- Database maintenance.
- Memory usage optimization.
- CPU usage optimization.
- Configurable enterprise size.
- Configurable alert volume.
- Configurable simulation speed.
- AI request caching where appropriate.

Avoid generating unlimited logs or allowing background processes to consume excessive system resources.

## 36. Testing and Quality Assurance

Implement comprehensive testing for:

- Simulation state transitions.
- Security event generation.
- Alert correlation.
- Incident progression.
- Response action validation.
- Role-based permissions.
- Career progression.
- XP calculation.
- Competency scoring.
- AI training restrictions.
- Scenario completion.
- Database persistence.
- Backup and recovery.
- Cross-device synchronization.
- Windows compatibility.
- macOS compatibility.
- Network disconnections.
- Concurrent actions.
- Duplicate event prevention.
- API failures.
- AI service failures.
- UI functionality.
- Performance under large simulated workloads.

Include unit tests, integration tests, end-to-end tests, and regression tests.

Do not consider a feature complete solely because its interface has been created.

Verify that the feature operates correctly and integrates with the rest of the simulator.

## 37. Development Roadmap

Implement this expansion in structured phases.

### Phase 1 — Architecture and Existing Project Audit

- Review the existing codebase.
- Identify implemented and missing features.
- Document architecture and dependencies.
- Identify technical debt.
- Create backups.
- Define database migrations.
- Establish testing requirements.
- Create the implementation roadmap.

### Phase 2 — Core Simulation Infrastructure

- Centralized simulation state.
- Simulation clock.
- Event generation.
- Dynamic attack engine.
- False-positive engine.
- Persistent enterprise infrastructure.
- Asset inventory.
- Cross-module communication.

### Phase 3 — Enterprise SOC Operations

- SOC shift system.
- Daily briefings.
- Incident management.
- SLA tracking.
- Corporate email.
- AI coworkers.
- Internal communication.
- Incident war rooms.

### Phase 4 — Security Tool Expansion

- SIEM improvements.
- EDR improvements.
- NDR.
- Threat intelligence.
- Identity management.
- Firewall management.
- Email security.
- SOAR.
- Vulnerability management.
- DLP.
- Cloud security.
- Network packet analysis.

### Phase 5 — Advanced Investigation Capabilities

- Interactive terminal.
- Investigation notebook.
- Digital evidence locker.
- Digital forensics.
- MITRE ATT&CK Navigator.
- Detection engineering studio.
- Threat hunting sandbox.
- Attack replay.

### Phase 6 — AI Training and Career Development

- Context-aware AI Mentor.
- Adaptive training.
- Guided investigations.
- Independent assessments.
- Competency tracking.
- Career progression.
- Promotion requirements.
- Analyst performance dashboard.
- Personalized learning roadmap.

### Phase 7 — Enterprise Risk and Recovery

- Security posture dashboard.
- Business impact system.
- Patch management.
- Disaster recovery.
- GRC and compliance.
- Security knowledge base.

### Phase 8 — Professional Development Tools

- Custom scenario builder.
- Technical interview preparation.
- Certification learning paths.
- Portfolio report generator.
- Professional simulation reports.

### Phase 9 — Cross-Platform Connectivity

- Windows compatibility.
- macOS compatibility.
- Local simulation mode.
- Remote host mode.
- Tailscale support.
- Shared progression.
- Connection management.
- Backup and recovery.

### Phase 10 — Optimization and Final Validation

- Performance optimization.
- Security validation.
- Integration testing.
- Regression testing.
- UI consistency.
- Documentation.
- Final acceptance testing.

Adjust the phase order where necessary based on existing functionality and technical dependencies.

## 38. Implementation Instructions for Codex

Before making major architectural changes:

1. Thoroughly inspect the existing project.
2. Identify existing functionality that satisfies these requirements.
3. Create a feature inventory with implemented, partially implemented, and missing features.
4. Identify architectural limitations and technical dependencies.
5. Produce a proposed implementation roadmap.
6. Document required database migrations.
7. Identify security and performance considerations.
8. Preserve existing data and create appropriate backups.
9. Establish acceptance criteria for every major feature.

Maintain the following project documentation:

- README.md
- ARCHITECTURE.md
- ROADMAP.md
- IMPLEMENTATION_STATUS.md
- CHANGELOG.md
- DATABASE_SCHEMA.md
- API_DOCUMENTATION.md
- SECURITY.md
- TESTING.md
- WINDOWS_SETUP.md
- MACOS_SETUP.md

For every development phase:

- Review the relevant existing code.
- Implement the required backend functionality.
- Implement the corresponding frontend components.
- Integrate the feature with the simulation engine.
- Add appropriate tests.
- Validate existing functionality.
- Document architectural decisions.
- Update implementation status.
- Record known limitations.
- Provide a summary of completed work.

Do not use placeholder functionality, hardcoded performance metrics, decorative dashboards, or nonfunctional buttons as substitutes for working features.

If a feature cannot be fully implemented, clearly document what is missing and why.

Do not silently remove or overwrite existing functionality.

Request approval before destructive database migrations, major framework replacements, paid service integrations, or irreversible architectural changes.

## 39. Final Project Vision

The ultimate objective is to transform SocForgeSIM into a persistent, immersive, AI-powered virtual cybersecurity workplace where I can:

- Clock into a realistic SOC shift.
- Receive a daily security briefing.
- Monitor enterprise security activity.
- Investigate dynamically generated security incidents.
- Analyze realistic synthetic security telemetry.
- Collaborate with AI SOC coworkers.
- Communicate through internal messaging and email.
- Perform realistic incident response.
- Contain and remediate simulated threats.
- Conduct proactive threat hunting.
- Develop and test detection rules.
- Perform digital forensics.
- Manage enterprise vulnerabilities.
- Assess organizational cybersecurity risk.
- Learn through an intelligent AI SOC Mentor.
- Complete independent technical assessments.
- Earn promotions through demonstrated competency.
- Track professional development.
- Prepare for cybersecurity job interviews.
- Generate professional cybersecurity portfolio reports.
- Access my simulator from both Windows and macOS.

SocForgeSIM should not simply be a collection of cybersecurity labs.

It should function as a fully interconnected, persistent enterprise SOC simulation and professional cybersecurity training platform that replicates the responsibilities, decisions, workflows, and challenges of working as an actual SOC Analyst.

Begin by auditing my existing SocForgeSIM codebase and creating the implementation roadmap. Then proceed with development in structured phases, preserving existing functionality and validating every major implementation.