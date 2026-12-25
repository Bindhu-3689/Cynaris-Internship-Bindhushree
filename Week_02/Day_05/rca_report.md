# Root Cause Analysis (RCA) Report

**Week:** 2  
**Day:** 5  
**Analyst:** Bindhushree S  
**Investigation Type:** Simulated SOC Training Exercise

## 1. Objective

The objective is to perform a Five Whys analysis on two simulated security incidents, identify possible technical and procedural weaknesses, and recommend corrective actions.

**Important:** These are simulated cases, not confirmed security incidents.

## 2. Incident 1 – Suspicious PowerShell Execution

**Incident ID:** MAL-001  
**Severity:** High (Mock)  
**Simulated Process Chain:** WINWORD.EXE → powershell.exe → cmd.exe

### Five Whys Analysis

**Why 1:** Why was suspicious PowerShell execution flagged?  
Because an Office application launched PowerShell unexpectedly.

**Why 2:** Why is this suspicious?  
Because Office applications launching command interpreters can indicate malicious script execution.

**Why 3:** Why could this activity occur?  
Because a user may open a document containing potentially unsafe content.

**Why 4:** Why might the activity not be prevented?  
Because application controls and script execution restrictions may be insufficient.

**Why 5:** Why is this a security weakness?  
Because monitoring and preventive controls may not adequately restrict unusual process behaviour.

### Possible Root Cause

Insufficient restrictions and monitoring of Office-to-script process execution.

### Contributing Factors

- Potentially unsafe document content.
- Insufficient application control.
- Limited process monitoring.

### Corrective Actions

1. Enable process creation auditing.
2. Apply application control policies.
3. Restrict unnecessary PowerShell execution.
4. Monitor suspicious parent-child process relationships.
5. Educate users about malicious attachments.

## 3. Incident 2 – Repeated Authentication Failures

**Incident ID:** BF-001  
**Severity:** High (Mock)  
**Simulated Activity:** 18 failed login attempts within 10 minutes.

### Five Whys Analysis

**Why 1:** Why were repeated login failures detected?  
Because multiple unsuccessful authentication attempts occurred.

**Why 2:** Why might repeated failures occur?  
Because someone or something may be repeatedly attempting different passwords.

**Why 3:** Why could the attempts continue?  
Because account protection or rate-limiting controls may be insufficient.

**Why 4:** Why might the activity not be detected quickly?  
Because authentication monitoring and alert thresholds may not be properly configured.

**Why 5:** Why is this a security weakness?  
Because preventive authentication controls and continuous monitoring may not be adequate.

### Possible Root Cause

Insufficient authentication protection and monitoring.

### Contributing Factors

- Weak password practices.
- Inadequate login attempt monitoring.
- Insufficient account protection policies.

### Corrective Actions

1. Enforce multi-factor authentication.
2. Configure account lockout policies appropriately.
3. Monitor repeated failed logins.
4. Alert on unusual authentication patterns.
5. Review successful logins following repeated failures.

## 4. Technical and Process Gaps

| Area | Identified Gap | Recommended Improvement |
|---|---|---|
| Endpoint Security | Insufficient process monitoring | Enable Event ID 4688 auditing |
| Application Control | Unrestricted script execution | Apply application restrictions |
| Authentication | Weak login protection | Enforce MFA and account policies |
| Monitoring | Delayed alert detection | Configure centralised log monitoring |
| User Awareness | Risk of malicious attachments | Conduct security awareness training |

## 5. Overall Recommendations

- Improve endpoint monitoring.
- Strengthen authentication security.
- Implement least-privilege access.
- Maintain centralised security logs.
- Review and update incident response procedures.
- Conduct regular security awareness training.

## 6. Conclusion

This exercise demonstrated the Five Whys methodology for identifying possible root causes of cybersecurity incidents.

Two simulated scenarios were analysed: suspicious PowerShell execution and repeated authentication failures.

The analysis identified possible technical and procedural weaknesses and proposed corrective actions.

No actual confirmed incidents were investigated. The findings are training hypotheses and require validation against real evidence.

**Deliverable:** rca_report.md  
**Status:** Simulated RCA report prepared.