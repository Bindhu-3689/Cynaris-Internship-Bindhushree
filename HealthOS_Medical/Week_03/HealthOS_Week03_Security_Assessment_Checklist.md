# HealthOS Medical
## Week 3 – Infrastructure Security Assessment Checklist

**Project:** AWS Cloud Security Architecture Review  
**Assessment:** Infrastructure Security Assessment  
**Prepared by:** Cybersecurity Intern  
**Environment:** Proposed AWS Infrastructure

---

## 1. Purpose

This checklist defines the security checks that HealthOS Medical should apply when assessing its proposed AWS infrastructure.

The checklist covers five architecture domains:

1. Encryption
2. Access Control
3. Logging and Monitoring
4. Network Segmentation
5. Incident Response

The checks are based on the supplied project datasets and the security requirements identified during the initial baseline assessment.

**Status definitions:**
- Pass: Control is implemented and verified.
- Fail: A security weakness is confirmed.
- Needs Review: Evidence is insufficient to determine the control status.
- Not Applicable: The control does not apply to the assessed component.

---

## 2. Encryption Checks

| ID | Security Check | Assessment Method | Expected Secure Result | Initial Status |
|---|---|---|---|---|
| ENC-01 | Verify S3 encryption at rest. | Review bucket encryption settings. | Encryption enabled for all relevant buckets. | Needs Review |
| ENC-02 | Check public access permissions on storage buckets. | Review bucket ACLs and public access settings. | No unauthorised public access to PHI. | Fail – configuration concern |
| ENC-03 | Review encryption key management. | Inspect KMS configuration and key policies. | Keys are securely managed with restricted access. | Needs Review |
| ENC-04 | Verify database encryption at rest. | Review database configuration. | Sensitive healthcare databases are encrypted. | Needs Review |
| ENC-05 | Review encryption in transit. | Inspect TLS configurations and communication channels. | Patient data is transmitted through secure encrypted channels. | Needs Review |
| ENC-06 | Review data-field encryption indicators. | Analyse supplied data-fields CSV. | Sensitive fields have appropriate protection. | Needs Review |

---

## 3. Access Control Checks

| ID | Security Check | Assessment Method | Expected Secure Result | Initial Status |
|---|---|---|---|---|
| IAM-01 | Review root account access keys. | Inspect IAM configuration. | Root access keys are not used. | Fail – key present |
| IAM-02 | Verify MFA for privileged accounts. | Review IAM MFA settings. | MFA enabled for privileged users. | Fail – deployment bot lacks MFA |
| IAM-03 | Review administrator permissions. | Inspect IAM policies. | Permissions follow least privilege. | Fail – excessive privileges |
| IAM-04 | Identify inactive accounts. | Review account activity. | Unused accounts are disabled or removed. | Fail – inactive contractor account |
| IAM-05 | Review password policy. | Inspect password requirements. | Strong password policy enforced. | Fail – weak policy settings |
| IAM-06 | Review Lambda execution permissions. | Inspect execution-role policies. | Only required permissions are granted. | Fail – wildcard permissions |
| IAM-07 | Review external role trust relationships. | Inspect trust policies. | Only authorised principals are trusted. | Fail – wildcard trust principal |
| IAM-08 | Verify unique user identities. | Review account management. | No shared accounts for patient-record access. | Needs Review |

---

## 4. Logging and Monitoring Checks

| ID | Security Check | Assessment Method | Expected Secure Result | Initial Status |
|---|---|---|---|---|
| LOG-01 | Verify CloudTrail availability. | Inspect CloudTrail configuration. | CloudTrail enabled. | Pass – enabled |
| LOG-02 | Verify multi-region logging. | Review trail configuration. | Security events collected across relevant regions. | Fail – disabled |
| LOG-03 | Verify log-file integrity validation. | Inspect CloudTrail settings. | Log validation enabled. | Fail – disabled |
| LOG-04 | Review log retention. | Inspect retention settings. | Retention meets documented requirements. | Needs Review |
| LOG-05 | Verify GuardDuty monitoring. | Inspect service configuration. | Threat detection enabled and configured. | Fail – disabled |
| LOG-06 | Review patient-record access auditing. | Examine audit requirements and sample logs. | PHI access is traceable to user and timestamp. | Needs Review |
| LOG-07 | Review security alert generation. | Examine monitoring configuration. | Suspicious activity generates actionable alerts. | Needs Review |

---

## 5. Network Segmentation Checks

| ID | Security Check | Assessment Method | Expected Secure Result | Initial Status |
|---|---|---|---|---|
| NET-01 | Review public database exposure. | Inspect security group inbound rules. | Database access restricted to authorised application sources. | Fail – port 3306 publicly accessible |
| NET-02 | Review public SSH access. | Inspect security group rules. | SSH restricted to authorised administrative sources. | Fail – port 22 publicly accessible |
| NET-03 | Review public RDP access. | Inspect security group rules. | RDP restricted to authorised administrative sources. | Fail – port 3389 publicly accessible |
| NET-04 | Review EC2 public IP exposure. | Inspect instance configuration. | Public access limited to required resources. | Needs Review |
| NET-05 | Verify medical IoT segmentation. | Review network architecture and VLAN configuration. | Medical devices isolated from general office networks. | Fail – shared VLAN reported |
| NET-06 | Review instance metadata protection. | Inspect EC2 metadata settings. | IMDSv2 required. | Fail – not required |
| NET-07 | Review vendor remote access. | Inspect VPN and remote maintenance controls. | Remote access is logged and protected by MFA. | Fail – gaps reported in IoT assessment |

---

## 6. Incident Response Checks

| ID | Security Check | Assessment Method | Expected Secure Result | Initial Status |
|---|---|---|---|---|
| IR-01 | Review ransomware response procedures. | Examine incident response documentation. | Documented isolation, containment and recovery procedures. | Needs Review |
| IR-02 | Review compromised-account response. | Examine account suspension and investigation procedures. | Compromised accounts can be rapidly contained. | Needs Review |
| IR-03 | Review medical IoT incident response. | Examine device isolation procedures. | Compromised devices can be isolated safely. | Needs Review |
| IR-04 | Verify backup and recovery procedures. | Review backup policies and recovery evidence. | Backups are protected and restoration is tested. | Needs Review |
| IR-05 | Review incident escalation. | Examine communication procedures. | Clear escalation responsibilities and contacts. | Needs Review |
| IR-06 | Review incident documentation. | Examine historical incident records. | Incidents are documented and investigated. | Needs Review |
| IR-07 | Review incident response testing. | Inspect exercise and review records. | Response procedures are tested periodically. | Needs Review |

---

## 7. Assessment Summary

| Domain | Number of Checks |
|---|---:|
| Encryption | 6 |
| Access Control | 8 |
| Logging and Monitoring | 7 |
| Network Segmentation | 7 |
| Incident Response | 7 |
| **Total** | **35** |

---

## 8. Evidence Requirements

Evidence should be collected for each applicable check.

Acceptable evidence includes:

- AWS configuration exports.
- IAM policy configuration.
- S3 bucket settings.
- Security group rules.
- CloudTrail configuration records.
- GuardDuty configuration.
- Medical IoT assessment records.
- Incident logs.
- Approved laboratory testing results.

Each evidence item should have a unique reference ID and be linked to its corresponding security check.

No production patient information or unauthorised system data should be collected.

---

## 9. Completion Criteria

The infrastructure assessment checklist will be considered complete when:

1. All five architecture domains have been covered.
2. Each domain has documented security checks.
3. Expected secure configurations are defined.
4. Initial observations are recorded separately from validated results.
5. Evidence requirements are identified.
6. Security gaps are prepared for further investigation.
7. Relevant findings can be mapped to HIPAA safeguards.

---

## 10. Conclusion

This checklist provides a structured approach for reviewing the HealthOS Medical infrastructure.

It establishes practical security checks across encryption, access control, logging and monitoring, network segmentation and incident response.

The checklist will support the identification, validation, documentation and prioritisation of security findings during the infrastructure assessment.