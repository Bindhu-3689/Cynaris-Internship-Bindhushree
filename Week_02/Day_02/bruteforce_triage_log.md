# Brute-Force and Credential Attack Triage Log

**Week:** 2  
**Day:** 2  
**Analyst:** Bindhushree S  
**Investigation Type:** Simulated SOC Training Exercise

## 1. Objective

Investigate five simulated authentication alerts to identify repeated login failures, suspicious source addresses, targeted accounts and possible successful logins.

## 2. Evidence Collection

The following Windows Security events were checked:

- Event ID 4625 – Failed logon
- Event ID 4771 – Kerberos pre-authentication failure

**Observation:** No Event ID 4625 records were returned during the current check. Actual Event ID 4771 evidence and source IP addresses were not verified.

The following cases are simulated training examples.

## 3. Alert Investigation

### BF-001 – Repeated Failed Login Attempts
- Simulated failed attempts: 18 within 10 minutes.
- Target: Test account.
- Source IP: Not verified.
- Classification: Suspected brute-force activity.
- Severity: High.
- Action: Investigate the source, review account activity and consider temporary account protection.

### BF-002 – Failed Attempts Followed by Success
- Simulated activity: 4 failed attempts followed by one successful login.
- Target: Test account.
- Source IP: Not verified.
- Classification: Possible credential compromise.
- Severity: High.
- Action: Verify the successful login, review MFA activity and reset credentials if compromise is confirmed.

### BF-003 – Multiple Account Targeting
- Simulated activity: 22 failed attempts across 11 accounts.
- Source IP: Not verified.
- Classification: Possible password spraying.
- Severity: High.
- Action: Investigate authentication patterns and review affected accounts.

### BF-004 – Disabled Account Targeting
- Simulated activity: 12 failed attempts against a disabled test account.
- Classification: Suspicious authentication activity.
- Severity: Medium.
- Action: Review account status and identify the source of repeated attempts.

### BF-005 – Known Workstation Activity
- Simulated activity: 2 failed attempts followed by a successful login.
- Source: Known managed workstation (simulated).
- Classification: Likely benign, subject to validation.
- Severity: Low.
- Action: Monitor for unusual follow-up activity.

## 4. Geo-location Analysis

No actual source IP addresses were collected. Therefore, no geo-location lookup was performed.

For a real investigation, source IPs should be checked using approved IP intelligence services.

## 5. Summary

| Alert | Simulated Activity | Classification | Severity |
|---|---|---|---|
| BF-001 | 18 failed attempts | Suspected brute force | High |
| BF-002 | Failures followed by success | Possible compromise | High |
| BF-003 | 22 failures across 11 accounts | Possible password spraying | High |
| BF-004 | Attempts against disabled account | Suspicious | Medium |
| BF-005 | 2 failures then success | Likely benign | Low |

## 6. Recommendations

1. Enable account lockout and MFA policies.
2. Monitor repeated authentication failures.
3. Investigate successful logins following repeated failures.
4. Review unusual source IP addresses.
5. Disable compromised accounts when necessary.
6. Maintain centralised authentication logging.

## 7. Conclusion

This simulated exercise demonstrated how SOC analysts identify brute-force and credential attack patterns through authentication logs.

Actual failed-login records, attacking IP addresses and geo-location results were not available during this investigation. No real credential attack was confirmed.

**Deliverable:** bruteforce_triage_log.md  
**Status:** Simulated triage report prepared.