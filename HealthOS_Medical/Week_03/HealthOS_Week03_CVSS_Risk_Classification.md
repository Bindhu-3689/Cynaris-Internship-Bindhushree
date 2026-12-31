# HealthOS Medical
## Week 3 – CVSS Risk Classification

**Project:** HealthOS Medical AWS Infrastructure Security Assessment  
**Assessment Type:** Preliminary Risk Classification  
**Scoring Standard:** CVSS v3.1  
**Assessment Date:** 31 December 2026  
**Status:** Preliminary – Pending Technical Validation

---

## 1. Purpose

This document classifies the security findings identified during the initial HealthOS Medical infrastructure assessment.

The Common Vulnerability Scoring System (CVSS) v3.1 is used as a reference for estimating technical severity.

The scores in this document are preliminary estimates based on the supplied training configuration and assessment records. They must be reviewed against confirmed technical evidence before being treated as final CVSS scores.

## 2. CVSS Severity Reference

| CVSS Score | Severity |
|---|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

## 3. Preliminary Risk Classification

| Finding ID | Finding | CVSS Score | Provisional Risk | Priority |
|---|---|---|---|---|
| F-01 | Public S3 bucket permissions | Pending | High | Immediate |
| F-02 | Missing encryption configuration | Pending | Medium | Medium |
| F-03 | Root account access key present | Pending | High | High |
| F-04 | Excessive deployment account permissions | Pending | High | High |
| F-05 | Potentially inactive contractor account retains privileges | Pending | Medium | High |
| F-06 | Overly permissive Lambda IAM role | Pending | High | High |
| F-07 | Administrative ports allowed from all IPv4 addresses | Pending | High | High |
| F-08 | Database port allowed from all IPv4 addresses | Pending | High | Immediate |
| F-09 | CloudTrail multi-region logging disabled | Pending | Medium | Medium |
| F-10 | CloudTrail log file validation disabled | Pending | Medium | Medium |
| F-11 | GuardDuty disabled | Pending | Medium | Medium |
| F-12 | Medical IoT devices lack network segmentation | Pending | High | High |

**Note:** These are preliminary risk classifications based on supplied configuration and assessment files. CVSS scores require separate vector-based assessment. Actual exploitability and network reachability have not been verified.

## 4. Risk Assessment

## 4. Risk Assessment

The following risks are based on the supplied synthetic AWS configuration and medical IoT assessment files. Severity classifications are preliminary and do not represent confirmed exploitation or independently validated CVSS scores.

### Critical Risk

**No critical risk has been formally confirmed at this assessment stage.**

F-08 is treated as an immediate remediation priority because the database security group permits inbound traffic on port 3306 from all IPv4 addresses. Actual internet reachability has not been verified.

### High Risk

**F-01 – Public S3 Bucket Permissions**

The supplied configuration identifies two S3 buckets with public-read permissions: `demo-public-assets` and `demo-customer-exports`. Sensitive information exposure is possible if protected healthcare data is stored in either bucket. Bucket contents have not been verified.

**F-03 – Root Account Access Key Present**

A root account access key is present in the supplied configuration. Root credentials have extensive privileges and should not be used for routine operations.

**F-04 – Excessive Deployment Account Permissions**

The deployment account has AdministratorAccess, MFA is disabled, and its access key is 612 days old. These settings increase the risk of unauthorised administrative access.

**F-06 – Overly Permissive Lambda Role**

The Lambda execution role uses wildcard permissions for both actions and resources. This may allow a compromised function to access resources beyond its operational requirements.

**F-07 – Public Administrative Ports**

The supplied security-group configuration allows SSH (port 22) and RDP (port 3389) inbound from all IPv4 addresses. Actual network reachability has not been tested.

**F-12 – Medical IoT Network Segmentation**

The supplied medical IoT assessment reports that medical devices share a network segment with the general office network. The current network configuration has not been independently verified.

### Medium Risk

**F-02 – Missing Encryption Configuration**

The supplied configuration does not specify an encryption method for the `demo-customer-exports` bucket. Effective default encryption and object-level encryption should be verified.

**F-05 – Potentially Inactive Contractor Account**

The contractor account has PowerUserAccess, MFA is disabled, and its last recorded use was 280 days ago. Account ownership and current employment status require confirmation.

**F-09 – CloudTrail Multi-Region Logging Disabled**

Multi-region logging is disabled in the supplied configuration. Activity in other AWS regions may not be captured by this trail.

**F-10 – CloudTrail Log File Validation Disabled**

Log file validation is disabled, reducing the available capability to verify log integrity.

**F-11 – GuardDuty Disabled**

GuardDuty is not enabled in the supplied configuration, leaving out an additional managed threat-detection capability.

### Assessment Limitations

These findings are based on supplied synthetic data and configuration information. No live AWS environment was accessed, no exploitation was performed, and actual exposure has not been independently confirmed. Further validation is required before final risk scoring.

## 5. Remediation Priority Matrix

| Priority | Risk Level | Action |
|---|---|---|
| P1 – Immediate | Critical and urgent High | Restrict public database access and remove public storage permissions. |
| P2 – High | High | Correct IAM permissions, remove unnecessary accounts and secure administrative access. |
| P3 – Medium | Medium | Improve audit logging, log integrity validation and threat detection. |
| P4 – Planned | Further review | Complete encryption verification and additional evidence collection. |

## 6. Recommended Remediation Timeline

| Timeline | Recommended Activities |
|---|---|
| 0–24 hours | Review public S3 permissions and database exposure. |
| 1–3 days | Review root credentials, deployment permissions and contractor access. |
| 3–7 days | Correct Lambda permissions and restrict administrative ports. |
| 1–2 weeks | Improve CloudTrail configuration and enable GuardDuty. |
| 2–4 weeks | Complete encryption verification and medical IoT segmentation review. |

These are proposed remediation targets and not completed actions.

## 7. Assessment Limitations

1. The supplied AWS configuration is fictional and intended for training.
2. No live AWS infrastructure was tested.
3. Exploitability has not been confirmed.
4. CVSS scores are preliminary estimates.
5. Business impact and environmental factors may change the final risk ratings.
6. HIPAA safeguard mapping requires separate review against the applicable Security Rule requirements.

## 8. Conclusion

The preliminary risk classification identifies public network exposure, excessive access permissions and potential data protection weaknesses as important areas for remediation.

The findings should be prioritised according to their potential impact on healthcare information confidentiality, integrity and availability.

Further technical validation and evidence collection are necessary before final risk acceptance and remediation closure.