Act as a Senior Security Operations Center Architect, Blue Team Engineer, Detection Engineer, Incident Response Specialist, and Full-Stack Software Engineer.

I want to design and develop a fully interactive, real-time Security Operations Center (SOC) Simulator focused exclusively on defensive cybersecurity and blue team operations.

The objective is to replicate an enterprise SOC environment where users perform realistic day-to-day responsibilities across Junior SOC, Level 1, Level 2, and Level 3 SOC analyst roles.

This should not be a static dashboard, multiple-choice quiz, or traditional cybersecurity training lab. It should be a functional simulation where security events occur dynamically, threats progress over time, and analyst decisions directly affect the state of the simulated enterprise environment.

## Analyst Roles

**Junior SOC Analyst**
- Introduction to security operations
- Understanding security alerts and event logs
- Basic SIEM navigation
- Basic IOC identification
- Security alert acknowledgment
- Basic phishing identification
- Following standard operating procedures (SOPs)
- Following guided incident response playbooks
- Basic ticket creation and documentation
- Escalating suspicious activity to senior analysts
- Guided investigations with optional hints and explanations

**Level 1 — SOC Analyst**
- Real-time security monitoring
- SIEM alert triage
- Log analysis and correlation
- IOC investigation
- Phishing analysis
- True positive and false positive classification
- Incident severity assessment
- Ticket management
- Initial response and escalation
- Shift handover documentation

**Level 2 — Incident Response Analyst**
- Advanced security investigations
- Endpoint and network analysis
- Incident scoping
- Endpoint isolation
- Malicious IP and domain blocking
- Account disabling and session revocation
- Malware quarantine
- Incident containment and remediation
- Evidence collection
- Incident timeline reconstruction
- Recovery and incident reporting

**Level 3 — Senior SOC Analyst / Threat Hunter**
- Proactive threat hunting
- Digital forensics
- Advanced malware investigation
- Cyber threat intelligence
- Detection engineering
- Sigma rule development
- SIEM rule tuning
- MITRE ATT&CK mapping
- Root cause analysis
- SOAR playbook development
- Advanced incident response
- Post-incident analysis

## Core System Requirements

Develop functional modules for SIEM, EDR, NDR, SOAR, threat intelligence, incident management, vulnerability management, identity management, firewall management, email security, digital forensics, asset management, and detection engineering.

Create a simulated enterprise infrastructure containing Windows and Linux endpoints, servers, Active Directory, firewalls, VPN gateways, databases, email services, and cloud resources.

Generate realistic security telemetry from Windows Event Logs, Sysmon, Linux Syslog, DNS, firewall logs, EDR, IDS/IPS, authentication services, Microsoft 365, and cloud environments.

Implement a real-time simulation engine that generates both legitimate and malicious activity, including false positives, background network traffic, simultaneous incidents, and multi-stage attack campaigns.

## Dynamic Incident Response

Every analyst action must affect the underlying simulated environment rather than simply changing the interface.

For example:

- Isolating an endpoint should restrict its simulated network connectivity.
- Blocking a malicious IP should prevent applicable communications.
- Disabling a compromised account should prevent new authentication attempts.
- Revoking sessions should invalidate existing simulated sessions.
- Quarantining a malicious file should prevent further execution.
- Incorrect response actions should potentially cause business disruption.
- Unresolved incidents should continue progressing when their prerequisites remain available.
- Successful containment should interrupt applicable attack stages.

Maintain hidden incident ground truth, asset states, attack dependencies, evidence records, and an auditable history of analyst actions.

All attacks and response actions must remain within a controlled, synthetic environment without targeting real external systems.

## Attack Scenarios

Include phishing, brute force, password spraying, malware infections, ransomware, command-and-control activity, credential compromise, privilege escalation, lateral movement, DNS tunneling, insider threats, data exfiltration, business email compromise, and advanced persistent threats.

Map applicable attack behavior to MITRE ATT&CK tactics and techniques.

## User Interface

Design a professional enterprise SOC interface inspired by Splunk, Microsoft Sentinel, CrowdStrike Falcon, and ServiceNow.

Include:

- Real-time security operations dashboard
- Live alert queue
- Searchable security logs
- Incident investigation workspace
- Endpoint management console
- Network topology
- Process tree visualization
- Threat intelligence portal
- Incident response action panel
- Detection rule editor
- Case management system
- Incident timeline
- Analyst performance dashboard
- Analyst career progression dashboard
- Ranking and promotion system
- Technical competency dashboard
- Achievement and milestone tracking
- Personal analyst profile
- Investigation and performance history

## Performance Evaluation

Evaluate analysts based on MTTD, MTTA, MTTC, MTTR, triage accuracy, escalation accuracy, SLA compliance, containment effectiveness, investigation quality, evidence preservation, and business impact.

Implement role-based permissions, increasing difficulty levels, analyst progression, randomized scenarios, and end-of-shift performance reports.

## Career Progression & Ranking System

Implement a persistent, competency-based career progression system that allows users to advance through the following professional SOC analyst ranks:

1. Junior SOC Analyst
2. Level 1 — SOC Analyst
3. Level 2 — Incident Response Analyst
4. Level 3 — Senior SOC Analyst / Threat Hunter

All new users should begin as Junior SOC Analysts with limited permissions, guided investigations, basic security alerts, and access to standard operating procedures.

Users should earn experience points (XP) by successfully performing realistic SOC responsibilities, demonstrating technical competency, completing investigations, and making appropriate security decisions.

### Experience Points (XP)

Award XP for:

- Correctly investigating and classifying security alerts.
- Identifying indicators of compromise.
- Successfully investigating phishing emails.
- Correlating security events across multiple log sources.
- Correctly assessing incident severity.
- Escalating incidents with sufficient supporting evidence.
- Meeting incident response SLAs.
- Successfully containing and mitigating threats.
- Preserving forensic evidence.
- Completing incident reports.
- Identifying root causes.
- Discovering previously undetected threats.
- Developing effective detection rules.
- Successfully completing threat hunts.
- Minimizing business disruption.
- Completing analyst shifts and competency assessments.

Apply performance penalties for:

- Incorrect alert classifications.
- Missing critical security alerts.
- Unnecessary endpoint isolation.
- Incorrect account disabling.
- Inappropriate incident escalation.
- Failure to preserve evidence.
- Unnecessary business disruption.
- Failure to meet response SLAs.
- Premature incident closure.
- Allowing preventable threats to spread.

Prevent XP farming by limiting rewards for repetitive actions, duplicate investigations, and repeated completion of identical scenarios.

XP should reflect the quality, complexity, accuracy, and effectiveness of the analyst's work rather than the number of actions performed.

### Rank and Level Requirements

Use the following configurable progression structure as an initial model:

| Rank | Analyst Level | Cumulative XP |
|---|---:|---:|
| Junior SOC Analyst | 1–10 | 0–4,999 |
| Level 1 SOC Analyst | 11–25 | 5,000–19,999 |
| Level 2 Incident Response Analyst | 26–50 | 20,000–49,999 |
| Level 3 Senior SOC Analyst | 51–100 | 50,000+ |

Distinguish between numerical experience levels and professional SOC analyst ranks.

Reaching an XP threshold should not automatically guarantee a promotion. Users must also demonstrate the required technical competencies, maintain acceptable performance metrics, and successfully complete practical promotion assessments.

### Promotion Requirements

**Junior SOC Analyst → Level 1 SOC Analyst**

- Demonstrate basic SIEM navigation and log analysis.
- Successfully investigate at least 25 unique security alerts.
- Achieve at least 85% alert triage accuracy.
- Demonstrate basic IOC and phishing analysis.
- Correctly document and escalate security incidents.
- Complete a practical Level 1 readiness assessment.

**Level 1 SOC Analyst → Level 2 Incident Response Analyst**

- Successfully investigate at least 100 unique security alerts.
- Achieve at least 90% alert triage accuracy.
- Achieve at least 90% escalation accuracy.
- Demonstrate multi-source log correlation.
- Complete supervised incident containment scenarios.
- Demonstrate effective endpoint and network investigations.
- Maintain acceptable SLA compliance.
- Complete a practical incident response promotion assessment.

**Level 2 Incident Response Analyst → Level 3 Senior SOC Analyst / Threat Hunter**

- Successfully investigate at least 50 unique security incidents.
- Demonstrate effective incident containment and remediation.
- Successfully investigate multi-stage attack campaigns.
- Demonstrate advanced threat hunting capabilities.
- Complete forensic investigations.
- Develop and validate custom detection rules.
- Demonstrate root cause analysis and MITRE ATT&CK mapping.
- Maintain at least 95% containment effectiveness across eligible assessment scenarios.
- Complete an advanced practical SOC assessment.

All promotion requirements, XP thresholds, accuracy requirements, and assessment criteria should be configurable and balanced through testing.

Promotion assessments should be practical, scenario-based investigations rather than multiple-choice examinations.

### Rank-Based Permissions and Unlocks

Each promotion should unlock additional tools, permissions, responsibilities, and increasingly complex security scenarios.

**Junior SOC Analyst Unlocks**
- Basic SIEM access
- Guided alert investigations
- Basic log searches
- IOC lookup tools
- Standard operating procedures
- Basic incident ticketing
- Guided training scenarios

**Level 1 SOC Analyst Unlocks**
- Full alert triage queue
- Independent security investigations
- Advanced SIEM searches
- Threat intelligence enrichment
- Phishing investigation tools
- Incident classification
- Severity assignment
- Incident escalation
- Authorized initial response playbooks

**Level 2 Incident Response Analyst Unlocks**
- Advanced EDR capabilities
- Endpoint isolation
- Firewall rule management
- Account containment
- Session revocation
- Malware quarantine
- Network traffic analysis
- Incident containment and remediation
- Evidence collection
- Multi-stage incident investigations

**Level 3 Senior SOC Analyst / Threat Hunter Unlocks**
- Advanced threat hunting workspace
- Digital forensic investigation tools
- Detection engineering
- Custom Sigma rule creation
- SIEM rule tuning
- SOAR playbook development
- Advanced threat intelligence
- Enterprise-wide incident investigation
- Root cause analysis
- Advanced persistent threat scenarios
- Post-incident reviews

Enforce rank-based permissions through the backend, not merely by hiding interface elements.

Provide supervised training environments where analysts can practice higher-tier responsibilities before earning the necessary operational permissions.

## Analyst Progress & Competency Dashboard

Develop a dedicated career progression dashboard that allows users to monitor their development throughout the simulator.

The dashboard should display:

- Current SOC analyst rank.
- Current numerical experience level.
- Total accumulated XP.
- XP required to reach the next level.
- Percentage of progress toward the next promotion.
- Current promotion eligibility.
- Completed and outstanding promotion requirements.
- Unlocked tools and permissions.
- Upcoming rank-based unlocks.
- Total time spent performing SOC operations.
- Total completed analyst shifts.
- Total security alerts investigated.
- Total incidents resolved.
- Total threats contained.
- Total successful escalations.
- Total missed threats.
- Total false positive classifications.
- Overall analyst performance score.
- Personal investigation history.
- Achievements and milestones.
- Technical strengths and areas requiring improvement.

Include real-time progress bars, historical performance charts, competency breakdowns, and a visual career progression timeline.

All progress indicators must be calculated using actual recorded simulator activity rather than hardcoded or randomly generated statistics.

### Technical Competency Tracking

Create an individual proficiency score from 0–100 for each cybersecurity skill domain.

Track the following competencies:

- Security monitoring
- Alert triage
- SIEM operations
- Log analysis
- Network security
- Endpoint security
- Phishing analysis
- IOC analysis
- Incident response
- Threat containment
- Threat remediation
- Malware analysis
- Digital forensics
- Cyber threat intelligence
- Threat hunting
- Detection engineering
- MITRE ATT&CK analysis
- Vulnerability management
- Incident documentation
- Security automation
- Root cause analysis

Each competency should develop independently based on the analyst's demonstrated performance.

Use the following proficiency classifications:

| Proficiency | Score |
|---|---:|
| Beginner | 0–20 |
| Foundational | 21–40 |
| Intermediate | 41–60 |
| Advanced | 61–80 |
| Expert | 81–100 |

Display competency scores using progress bars, radar charts, and historical performance graphs.

Distinguish between unassessed competencies and competencies where the analyst has demonstrated low proficiency.

Competency scores should consider investigation accuracy, scenario difficulty, independence, evidence quality, consistency, and response effectiveness.

Completing repetitive beginner-level tasks should not be sufficient to achieve expert-level proficiency.

### Performance History & Analytics

Maintain a persistent history of the user's performance throughout their SOC career.

Allow users to review performance across:

- Individual investigations
- Individual incidents
- Analyst shifts
- Daily performance
- Weekly performance
- Monthly performance
- All-time career performance
- Performance by analyst rank
- Performance by attack category
- Performance by technical competency

Track improvements and declines in:

- Mean Time to Detect (MTTD)
- Mean Time to Acknowledge (MTTA)
- Mean Time to Contain (MTTC)
- Mean Time to Respond (MTTR)
- Alert triage accuracy
- Incident escalation accuracy
- Investigation quality
- Containment effectiveness
- SLA compliance
- Evidence preservation
- Threat detection coverage
- Business impact

Allow users to compare their current performance against their previous performance and identify measurable improvements.

Clearly define how each metric is calculated and exclude inapplicable incidents from metric calculations.

### Achievements & Milestones

Implement an achievement system that rewards meaningful cybersecurity accomplishments.

Example achievements:

- First Alert Investigated
- First True Positive Identified
- First Phishing Investigation
- First Incident Escalated
- First Compromised Endpoint Isolated
- First Malware Incident Contained
- First Ransomware Incident Mitigated
- First Threat Hunt Completed
- First Detection Rule Created
- First Forensic Investigation Completed
- 100 Alerts Investigated
- 50 Incidents Resolved
- Perfect Triage Shift
- Zero Missed Critical Alerts
- Evidence Preservation Specialist
- Incident Response Specialist
- Threat Hunting Specialist
- Detection Engineering Specialist
- Senior SOC Analyst Promotion

Achievements should be earned through verified simulator activity and should not replace technical competency requirements.

### Personalized Analyst Feedback

Implement an intelligent feedback system that evaluates the user's investigation and incident response decisions.

After completing an incident or analyst shift, provide:

- Actions performed correctly.
- Incorrect or ineffective actions.
- Missed indicators of compromise.
- Missed investigation opportunities.
- Recommended investigation approaches.
- Appropriate containment and remediation actions.
- Relevant MITRE ATT&CK techniques.
- Applicable security best practices.
- Technical competencies demonstrated.
- Technical competencies requiring improvement.
- Recommended training scenarios.
- XP earned.
- Performance score.
- Promotion progress.

Explain why an analyst's decisions were effective or ineffective using the available incident evidence and simulated environment state.

Support multiple valid investigation and response approaches rather than requiring one predetermined sequence of actions.

The feedback system should act as a virtual senior SOC analyst or mentor, helping the user develop practical cybersecurity skills.

Do not reveal hidden incident ground truth during active investigations unless the user explicitly requests assistance in a guided training environment.

### Adaptive Difficulty System

Implement an adaptive difficulty system that increases scenario complexity as the analyst progresses.

Difficulty should increase through:

- Higher security event volumes.
- More simultaneous incidents.
- More realistic false positives.
- More complex log correlation requirements.
- Incomplete or ambiguous evidence.
- Shorter incident response deadlines.
- Multi-stage attack campaigns.
- More sophisticated adversary behavior.
- Increased business impact.
- Greater investigation independence.
- Reduced availability of guided assistance.

Allow users to select practice scenarios targeting their weakest technical competencies.

Provide both a guided training mode and an independent operational mode.

Training mode should provide optional hints, explanations, and supervised access to advanced tools.

Operational mode should replicate a realistic SOC shift with limited guidance, active SLAs, competing priorities, and measurable consequences.

### Persistent Analyst Profile

Store all user progression data persistently in the database.

The analyst profile should retain:

- Current rank and level.
- Experience points.
- Promotion history.
- Technical competency scores.
- Achievements.
- Completed investigations.
- Incident response history.
- Shift history.
- Performance metrics.
- Unlocked tools and permissions.
- Assessment results.
- Personal learning objectives.
- Historical performance trends.

User progress must persist across sessions, application restarts, and logins.

Allow users to export a professional competency and performance report summarizing their simulated SOC experience, demonstrated skills, completed investigations, and technical development.

Clearly identify exported reports as simulation-based experience rather than professional employment experience.

## Technical Architecture

Consider React or Next.js, TypeScript, Tailwind CSS, Python, FastAPI, WebSockets, PostgreSQL, Redis, OpenSearch, Sigma, and Docker.

Prioritize modularity, maintainability, scalability, realistic security workflows, and real-time state synchronization.

Before writing application code, provide:

1. A comprehensive project requirements specification.
2. A system architecture and data flow design.
3. A recommended technology stack with justification.
4. A complete feature breakdown by analyst tier.
5. A database schema and simulated environment state model.
6. A security event generation and attack progression engine design.
7. An incident response and containment engine design.
8. A proposed user interface and navigation structure.
9. A phased development roadmap.
10. Testing and validation requirements.
11. A recommended project directory structure.
12. A career progression and ranking system architecture.
13. An XP calculation and performance scoring model.
14. A technical competency tracking model.
15. A promotion assessment and rank-based permission system.
16. An analyst progress dashboard design.
17. An achievement and milestone tracking system.
18. An adaptive difficulty and personalized feedback engine.

Separate essential MVP functionality from advanced features. Identify technical limitations, dependencies, and architectural trade-offs before implementation.

The final objective is to create a professional, portfolio-ready SOC simulation platform that demonstrates practical competencies in security operations, cyber defense, incident response, threat hunting, threat intelligence, and detection engineering, while providing a measurable career development experience from Junior SOC Analyst to Level 3 Senior SOC Analyst.