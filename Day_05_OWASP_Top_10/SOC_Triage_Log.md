# SOC Triage Log – 15 Training Scenarios

**Important:** These are synthetic tabletop scenarios, not genuine lab alerts or captured logs. They practise triage structure only. Replace them with real evidence when an authorised lab is available.

| ID | Scenario / indicator | Provisional severity | Initial triage | Containment / next step |
|---|---|---|---|---|
| SOC-01 | SQL-like quote and boolean expression in `id` parameter | Medium | Preserve request; compare app/database behaviour | Rate-limit confirmed malicious pattern; parameterise queries |
| SOC-02 | Repeated SQL syntax variations against one search parameter | Medium | Correlate source, endpoint, frequency, responses | Tune WAF rule; investigate database logs |
| SOC-03 | Database error text returned after unusual input | High if details exposed | Identify error source and endpoint | Suppress detailed errors; fix query handling |
| SOC-04 | Script-like markup submitted to a comment field | Medium | Determine whether input is stored/reflected | Remove unsafe content if confirmed; encode output |
| SOC-05 | Stored content appears to execute for another user | High | Identify affected page/users; preserve evidence | Disable affected content/feature; escalate |
| SOC-06 | State-changing request lacks expected CSRF token | Medium | Validate session, origin, and action | Enforce token validation and cookie protections |
| SOC-07 | Unexpected account setting change during active session | High if unauthorised | Verify user activity and session context | Revoke session/reverse change if confirmed |
| SOC-08 | User requests object ID outside assigned scope | Medium | Check object ownership and authorisation | Restrict endpoint and investigate |
| SOC-09 | Sensitive record returned to unauthorised account | High | Preserve access evidence; determine data scope | Restrict access and escalate privacy response |
| SOC-10 | Many failed logins across accounts from one source | High | Assess password-spraying pattern | Apply rate limits and account protections |
| SOC-11 | Successful privileged login follows repeated failures | High | Verify user, MFA, device, subsequent actions | Protect account; revoke sessions if compromised |
| SOC-12 | Session reused from unusual client context | High | Validate session/device history without exposing token | Revoke suspicious sessions; rotate credentials if needed |
| SOC-13 | Bursty repeated requests with changing parameters | Medium | Compare rate and payload sequence with baseline | Rate-limit confirmed abuse; investigate |
| SOC-14 | Tool-identifying user-agent with SQLi-like requests | Medium | Treat user-agent as clue, not proof | Correlate payloads and endpoint evidence |
| SOC-15 | Multiple web attack indicators followed by unusual data access | Critical if confirmed | Build timeline across WAF, web, app, DB, identity logs | Escalate immediately and contain under policy |

## Required fields for real alerts
Alert ID, UTC timestamp, source/destination, endpoint, method, parameter, account/session reference (redacted), indicator, evidence source, validation result, severity rationale, containment, owner, and status.

**Evidence status:** No real log lines or screenshots are included. DVWA login was not completed; no exploitation or live traffic capture is claimed.
