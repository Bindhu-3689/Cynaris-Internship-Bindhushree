# HealthOS Medical
## Week 3 – Initial Infrastructure Security Baseline

**Project:** AWS Cloud Security Architecture Review  
**Client:** HealthOS Medical  
**Assessment Phase:** Infrastructure Assessment  
**Prepared by:** Cybersecurity Intern  
**Environment:** Proposed AWS Cloud Infrastructure  
**Assessment Type:** Configuration and Documentation Review

---

## 1. Introduction

This document establishes the initial security baseline for the HealthOS Medical AWS migration project.

The hospital group is migrating approximately 500,000 patient records to AWS.

The purpose of this baseline assessment is to understand the existing security configuration, identify potential weaknesses and document the current security posture across five architecture domains.

The assessment is based on the fictional AWS configuration and supporting project datasets supplied by Cynaris.

No live hospital infrastructure has been accessed or tested.

## 2. Assessment Scope

The baseline assessment covers:

- Encryption and data protection.
- Identity and access management.
- Logging and security monitoring.
- Network security and segmentation.
- Incident response and recovery.

Supporting resources reviewed:

1. AWS environment configuration.
2. Healthcare data fields.
3. Healthcare data dictionary.
4. Historical healthcare incident logs.
5. Medical IoT security assessment.
6. Healthcare security checklist.
7. Assessment scope and rules.

---

## 3. Domain 1 – Encryption

### Objective
Evaluate the protection of sensitive healthcare information during storage and transmission.

### Existing Configuration

- One S3 bucket uses AES-256 encryption.
- The customer exports bucket has no encryption configuration.
- The public assets bucket has public-read access.
- The customer exports bucket has public-read access.
- S3 versioning is disabled on both buckets.
- The data-fields dataset contains inconsistent encryption indicators.

### Potential Security Gaps

1. Customer export storage does not specify encryption.
2. Public storage permissions may expose sensitive information if healthcare records are stored there.
3. Data-field encryption controls are inconsistent.
4. Encryption key-management requirements need further review.
5. Encryption in transit requires validation.

### Initial Status

**Assessment result:** Security configuration concerns identified.

**Further investigation:** Confirm whether the affected buckets contain PHI and verify encryption settings across all storage and database services.

---

## 4. Domain 2 – Access Control

### Objective
Evaluate authentication, authorisation and user privilege management.

### Existing Configuration

- An AWS root access key is present.
- The password policy requires a minimum of six characters.
- Symbol requirements are not enforced.
- The deployment bot has AdministratorAccess.
- MFA is not enabled for the deployment bot.
- An ex-contractor account retains PowerUserAccess.
- The contractor account has not been used for 280 days.
- A Lambda execution role has wildcard permissions.
- A partner-access role trusts all principals.

### Potential Security Gaps

1. Root access key creates unnecessary privileged access risk.
2. Deployment bot has excessive permissions.
3. MFA is missing for a privileged account.
4. Former contractor account retains access.
5. Lambda role has unrestricted permissions.
6. Partner trust configuration requires restriction.
7. Password policy requires strengthening.

### Initial Status

**Assessment result:** Multiple identity and access-management weaknesses identified.

**Further investigation:** Review account ownership, access history, trust policies and least-privilege requirements.

---

## 5. Domain 3 – Logging and Monitoring

### Objective
Evaluate the ability to detect, record and investigate security incidents.

### Existing Configuration

- CloudTrail is enabled.
- Multi-region CloudTrail logging is disabled.
- Log-file validation is disabled.
- Log retention is configured for 30 days.
- GuardDuty is disabled.
- Healthcare incident records show previous suspicious activities.

### Historical Incident Evidence

The supplied incident logs document:

1. Ransomware affecting Radiology systems.
2. Unusual patient-record access from a compromised account.
3. Suspicious outbound communication from a medical IoT device.
4. Patient portal defacement.

### Potential Security Gaps

1. CloudTrail does not have multi-region coverage.
2. Log integrity validation is disabled.
3. Threat detection through GuardDuty is unavailable.
4. Log retention requires review against operational and compliance requirements.
5. Healthcare record access monitoring needs further validation.

### Initial Status

**Assessment result:** Monitoring and audit-control improvements are required.

**Further investigation:** Review CloudTrail event coverage, centralised log storage, alerting and PHI access audit records.

---

## 6. Domain 4 – Network Segmentation

### Objective
Evaluate network exposure and separation between healthcare infrastructure components.

### Existing Configuration

- Web security group allows HTTPS traffic on port 443.
- Administrative security group allows SSH on port 22 from all IP addresses.
- Administrative security group allows RDP on port 3389 from all IP addresses.
- Database security group allows port 3306 from all IP addresses.
- EC2 web instance has a public IP.
- IMDSv2 is not required.
- Medical IoT assessment identifies devices sharing a VLAN with the general office network.

### Potential Security Gaps

1. Publicly exposed database access.
2. Publicly exposed administrative services.
3. Insufficient network separation for medical IoT.
4. Public-facing EC2 configuration requires review.
5. Instance metadata protection requires improvement.
6. Vendor remote-access security requires further assessment.

### Initial Status

**Assessment result:** Significant network exposure and segmentation concerns identified.

**Further investigation:** Review VPC architecture, subnet design, route tables, network ACLs and authorised access paths.

---

## 7. Domain 5 – Incident Response

### Objective
Evaluate the hospital's ability to detect, contain, investigate and recover from security incidents.

### Existing Evidence

The supplied historical incident records describe:

- A ransomware outbreak affecting Radiology infrastructure.
- Compromised healthcare account credentials.
- Suspicious medical IoT outbound communication.
- Patient portal defacement.

The records also describe previous containment and recovery actions, including network isolation, account suspension, patching and restoration from backup.

### Potential Security Gaps

1. Incident response documentation requires review.
2. Ransomware recovery procedures require validation.
3. Healthcare account compromise procedures need assessment.
4. Medical IoT isolation procedures require evaluation.
5. Backup restoration and recovery testing need verification.
6. Incident communication and escalation procedures require review.

### Initial Status

**Assessment result:** Historical incidents demonstrate the need for stronger and regularly tested response procedures.

**Further investigation:** Review the formal incident response plan, recovery objectives, escalation contacts and incident communication process.

---

## 8. Initial Security Baseline Summary

| Architecture Domain | Initial Observation | Assessment Status |
|---|---|---|
| Encryption | Storage encryption and data protection concerns | Review required |
| Access Control | Excessive privileges and authentication weaknesses | Review required |
| Logging & Monitoring | Incomplete monitoring and logging controls | Review required |
| Network Segmentation | Public exposure and IoT segmentation concerns | Review required |
| Incident Response | Historical incidents and recovery-control gaps | Review required |

---

## 9. Assessment Limitations

This baseline is based on the supplied synthetic project datasets.

The following limitations apply:

- No live AWS account was accessed.
- No production network scanning was performed.
- No real patient information was accessed.
- Operating-system patch levels have not been independently verified.
- Actual exploitability has not been established.
- Historical incident records do not establish the current incident-response maturity.

Further validation will be performed only within authorised isolated laboratory environments.

---

## 10. Conclusion

The initial baseline assessment identified security concerns across all five architecture domains.

The most significant areas requiring further investigation include public storage permissions, excessive IAM privileges, incomplete security monitoring, publicly exposed network services and healthcare incident-response readiness.

The baseline provides a starting point for the detailed security checks, vulnerability validation and remediation planning that will follow.

The findings will be evaluated further and mapped to applicable HIPAA Security Rule safeguards.