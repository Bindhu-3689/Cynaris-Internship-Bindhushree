# HealthOS Medical
## Week 3 – Remediation Priority Matrix

**Project:** HealthOS Medical AWS Infrastructure Security Assessment  
**Assessment Date:** 31 December 2026  
**Status:** Proposed remediation plan – actions not yet implemented

---

## 1. Purpose

This matrix prioritises the 12 preliminary security findings identified during the HealthOS Medical infrastructure assessment.

It identifies recommended corrective actions, responsible teams, proposed completion timelines and evidence required to validate remediation.

The priorities are based on preliminary risk estimates and must be reviewed after technical validation.

## 2. Remediation Priority Matrix

| Finding ID | Security Issue | Risk | Priority | Responsible Team | Target Timeline |
|---|---|---|---|---|---|
| F-01 | Public S3 bucket permissions | High | P1 – Immediate | Cloud Security Team | 24 hours |
| F-02 | Missing encryption configuration | High | P3 – Medium | Cloud Infrastructure Team | 7 days |
| F-03 | Root account access key present | High | P2 – High | IAM Team | 24 hours |
| F-04 | Excessive deployment account permissions | High | P2 – High | IAM Team | 3 days |
| F-05 | Inactive contractor account retains privileges | High | P2 – High | IAM / HR Team | 24 hours |
| F-06 | Overly permissive Lambda IAM role | High | P2 – High | Cloud Development Team | 3 days |
| F-07 | Publicly accessible administrative ports | High | P2 – High | Network Security Team | 24 hours |
| F-08 | Database port open to all IP addresses | Critical | P1 – Immediate | Network / Cloud Security Team | Immediate |
| F-09 | CloudTrail multi-region logging disabled | Medium | P3 – Medium | SOC Team | 7 days |
| F-10 | CloudTrail log file validation disabled | Medium | P3 – Medium | SOC Team | 7 days |
| F-11 | GuardDuty disabled | Medium | P3 – Medium | SOC Team | 7 days |
| F-12 | Medical IoT devices lack network segmentation | High | P2 – High | Network / Medical IT Team | 14 days |

## 3. Recommended Remediation Actions

| Finding ID | Recommended Action | Validation Evidence |
|---|---|---|
| F-01 | Enable S3 Block Public Access and remove public ACLs. | Updated bucket configuration and access-policy review. |
| F-02 | Configure encryption at rest using AWS KMS or an approved encryption method. | Encryption configuration and object-level verification. |
| F-03 | Remove unnecessary root access keys and enable root MFA. | Root security credential review. |
| F-04 | Replace AdministratorAccess with least-privilege permissions and rotate old keys. | Updated IAM policy and credential review. |
| F-05 | Disable unnecessary contractor access and revoke unused credentials. | IAM account status and access review records. |
| F-06 | Replace wildcard permissions with specific actions and resources. | Updated Lambda execution role policy. |
| F-07 | Restrict SSH and RDP access to approved administrative network locations. | Updated security-group rules. |
| F-08 | Restrict database access to authorised application resources. | Updated database security-group rules. |
| F-09 | Enable multi-region CloudTrail logging. | CloudTrail configuration review. |
| F-10 | Enable CloudTrail log file validation. | Updated CloudTrail configuration. |
| F-11 | Enable GuardDuty and configure security alerts. | GuardDuty status and sample alert configuration. |
| F-12 | Move medical IoT devices into dedicated network segments. | Network architecture diagram and segmentation test results. |

## 4. Priority Definitions

### P1 – Immediate
Issues that could create serious exposure of sensitive information or critical services. These require urgent review and corrective action.

### P2 – High
Issues involving excessive permissions, weak administrative access or insufficient network isolation. These should be addressed promptly.

### P3 – Medium
Issues involving monitoring, logging and additional security configuration improvements. These should be addressed within the planned remediation period.

### P4 – Planned
Additional improvements and validation activities that require further assessment and scheduling.

## 5. Remediation Validation Process

The following steps should be followed after corrective actions:

1. Review the original finding and supporting evidence.
2. Apply the recommended security configuration change.
3. Capture updated configuration evidence.
4. Recheck the affected security control.
5. Confirm that the identified weakness has been corrected.
6. Update the vulnerability findings register.
7. Record the validation date and responsible reviewer.
8. Mark the finding as closed only after successful validation.

## 6. Assessment Limitations

1. The environment is a fictional AWS training scenario.
2. The remediation actions have not been implemented in a live environment.
3. Target timelines are proposed planning targets.
4. Validation evidence is described as required evidence, not evidence already collected.
5. Final priorities may change after technical validation and business-impact review.

## 7. Conclusion

The remediation priority matrix provides a structured approach for addressing the preliminary security findings identified during the HealthOS Medical assessment.

It focuses on reducing public exposure, strengthening identity and access management, improving network segmentation and enhancing security monitoring.

Successful remediation should be supported by evidence and follow-up validation before findings are marked as closed.