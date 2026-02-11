# SOC Incident Report — SSH Authentication Activity (Wazuh)

## 1. Summary
Wazuh detected multiple SSH authentication failures on host `web01`, followed by a successful authentication. A quick follow-up check found no evidence of privilege escalation within the observed time window.

## 2. Scope
- Monitored host: `web01` (agent id `001`)
- Log source: `sshd` / `journald`
- Observation window: Last 60 minutes (lab time range)

## 3. Key Findings
### 3.1 Authentication failures
- Multiple failed SSH authentication attempts were recorded.
- Wazuh correlation produced a higher-severity alert for repeated failures.

### 3.2 Authentication success
- A successful SSH authentication was later observed.
- The event was validated via raw log fields (`full_log`, `srcip`, `dstuser`).

### 3.3 Post-auth activity check
- A targeted search for `sudo` activity returned no results in the selected time window.
- No immediate indicators of privilege escalation were observed.

## 4. Triage Decision
**Classification:** Benign / False Positive (lab scenario)  
**Severity:** Low

**Reasoning:**
- Successful login was correlated and validated in raw logs.
- No follow-on escalation activity observed.
- Activity pattern is consistent with user mistyping credentials followed by a successful login.

## 5. Recommendations
If this pattern occurs in a production environment:
1. Confirm whether the source IP is expected (internal vs external).
2. Verify the account owner and login context (time, location, expected admin access).
3. If suspicious: temporarily block the source IP to port 22, force a password reset, and increase monitoring for persistence and escalation.

## 6. Evidence
Screenshots stored in `screenshots/`:
- `01-agent-overview.png`
- `02-auth-failures.png`
- `03-auth-success.png`
- `04-timeline.png`
- `05-no-priv-esc.png`
