# Insider Threat Alert Triage Log

**Week:** 2  
**Day:** 3  
**Analyst:** Bindhushree S  
**Investigation Type:** Simulated SOC Training Exercise

## 1. Objective

Investigate five simulated insider-threat alerts to identify unusual data access, large file transfers, activity outside business hours and potential data exfiltration.

## 2. Alert Investigation

### INS-001 – Large File Download Before Employee Departure
- Activity: Large data download before a simulated employee departure.
- Indicator: Unusual volume of file access.
- Potential Impact: Possible unauthorised data collection.
- Severity: High.
- Classification: Suspicious.
- Action: Review access logs, file permissions and approved business requirements.

### INS-002 – Unusual After-Hours Data Transfer
- Activity: Large file transfer outside normal working hours.
- Indicator: Unusual timing and transfer volume.
- Potential Impact: Possible data exfiltration.
- Severity: High.
- Classification: Suspicious.
- Action: Verify the user's normal working pattern and destination.

### INS-003 – Unrelated Project Access
- Activity: Access to files belonging to an unrelated project.
- Indicator: Access outside normal job responsibilities.
- Potential Impact: Unauthorised information exposure.
- Severity: Medium.
- Classification: Needs Investigation.
- Action: Review access permissions and business justification.

### INS-004 – Upload to Unapproved External Storage
- Activity: Bulk file upload to an unapproved external storage destination.
- Indicator: Large outbound data movement.
- Potential Impact: Possible data leakage.
- Severity: Critical.
- Classification: High-Risk Suspicious Activity.
- Action: Escalate to the incident response team and preserve relevant evidence.

### INS-005 – Approved Dataset Download
- Activity: Download of an approved dataset for an assigned task.
- Indicator: Activity consistent with authorised work.
- Potential Impact: Low.
- Severity: Informational.
- Classification: Likely Benign.
- Action: No immediate action; retain normal monitoring.

## 3. Simulated HR Correlation

The exercise includes fictional employee departure indicators.

No real HR records or employee personal information were accessed.

## 4. Summary of Findings

| Alert ID | Activity | Classification | Severity |
|---|---|---|---|
| INS-001 | Large download before departure | Suspicious | High |
| INS-002 | After-hours transfer | Suspicious | High |
| INS-003 | Unrelated project access | Needs Investigation | Medium |
| INS-004 | Unapproved external upload | High-Risk Suspicious | Critical |
| INS-005 | Approved dataset download | Likely Benign | Informational |

## 5. Recommendations

1. Apply least-privilege access controls.
2. Monitor unusual file access and transfer volumes.
3. Review access outside normal working hours.
4. Investigate unapproved external storage usage.
5. Coordinate with authorised HR and security personnel when required.
6. Preserve logs and evidence during investigations.

## 6. Conclusion

This simulated investigation demonstrated how SOC analysts identify unusual data movement and potential insider threats.

The cases are fictional training examples. No real employee activity, HR records or confirmed data exfiltration were investigated.

**Deliverable:** insider_threat_triage_log.md  
**Status:** Simulated triage report prepared.