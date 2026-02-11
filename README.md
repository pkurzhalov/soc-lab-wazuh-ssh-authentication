# SOC Lab: SSH Authentication Monitoring with Wazuh

## Objective
Simulate SSH authentication attacks and perform SOC-style triage using Wazuh SIEM:
- detect repeated authentication failures
- validate successful logins
- check for post-auth privilege escalation
- document findings and recommendations

## Environment
- Wazuh Manager + Dashboard (SIEM)
- Ubuntu 20.04 (monitored endpoint: `web01`)
- Kali Linux (attack simulation source)

## Scenario
1. Multiple SSH authentication failures were generated against `web01`.
2. Wazuh raised a correlated alert for repeated authentication failures.
3. A successful SSH login was observed and validated in the raw event details.
4. A follow-up check for privilege escalation activity (`sudo`) returned no results in the time window.

## Evidence (Screenshots)
- `screenshots/01-agent-overview.png` — agent status and endpoint details
- `screenshots/02-auth-failures.png` — authentication failures + correlated alert
- `screenshots/03-auth-success.png` — successful authentication (single document view)
- `screenshots/04-timeline.png` — timeline correlation of events
- `screenshots/05-no-priv-esc.png` — no sudo/privilege escalation events found

## Skills Demonstrated
- SIEM monitoring and event filtering
- Alert triage and correlation (failures → success)
- Evidence-based investigation using raw logs (`full_log`, `srcip`, `user`)
- Basic incident documentation and recommendations

## Incident Report
See: `incident-report/SOC_Incident_Report_SSH_Auth.md`
