# HealthOS Medical
## Week 3 – HIPAA Security Safeguard Mapping

**Project:** HealthOS Medical AWS Infrastructure Security Assessment  
**Framework:** HIPAA Security Rule  
**Assessment Date:** 31 December 2026  
**Status:** Preliminary mapping – pending validation

---

## 1. Purpose

This document maps the 12 preliminary security findings identified during the HealthOS Medical infrastructure assessment to relevant provisions of the HIPAA Security Rule.

The purpose is to identify how each security weakness may affect the confidentiality, integrity and availability of electronic Protected Health Information (ePHI).

The mappings are preliminary and should be reviewed by qualified compliance personnel before being treated as a formal HIPAA compliance determination.

## 2. HIPAA Security Rule Safeguard Categories

The HIPAA Security Rule includes three major safeguard categories:

### 2.1 Administrative Safeguards
These safeguards address security management, workforce security, access management, contingency planning and evaluation.

### 2.2 Physical Safeguards
These safeguards address facility access, workstation security, device controls and physical protection of systems.

### 2.3 Technical Safeguards
These safeguards address access control, audit controls, integrity, authentication and transmission security.

## 3. Finding-to-Safeguard Mapping

| Finding ID | Security Finding | HIPAA Provision | Safeguard Category |
|---|---|---|---|
| F-01 | Public S3 bucket permissions | §164.312(a)(1), §164.312(e)(1) | Technical |
| F-02 | Missing encryption configuration | §164.312(a)(2)(iv), §164.312(e)(2)(ii) | Technical |
| F-03 | Root account access key present | §164.308(a)(4), §164.312(d) | Administrative / Technical |
| F-04 | Excessive deployment account permissions | §164.308(a)(4), §164.312(a)(1) | Administrative / Technical |
| F-05 | Inactive contractor account retains privileges | §164.308(a)(3), §164.308(a)(4) | Administrative |
| F-06 | Overly permissive Lambda IAM role | §164.312(a)(1) | Technical |
| F-07 | Publicly accessible administrative ports | §164.312(a)(1), §164.312(d) | Technical |
| F-08 | Database port open to all IP addresses | §164.312(a)(1), §164.312(e)(1) | Technical |
| F-09 | CloudTrail multi-region logging disabled | §164.312(b) | Technical |
| F-10 | CloudTrail log file validation disabled | §164.312(b), §164.312(c)(1) | Technical |
| F-11 | GuardDuty disabled | §164.308(a)(1), §164.312(b) | Administrative / Technical |
| F-12 | Medical IoT devices lack network segmentation | §164.312(a)(1), §164.312(e)(1) | Technical |

## 4. Detailed Safeguard Analysis

### F-01: Public S3 Bucket Permissions

**Applicable provision:** §164.312(a)(1) – Access Control.

Public storage permissions may allow unauthorised individuals to access information stored in the bucket.

**Recommended action:** Enable S3 Block Public Access, remove public ACLs and restrict access through appropriate IAM policies.

### F-02: Missing Encryption Configuration

**Applicable provisions:** §164.312(a)(2)(iv) – Encryption and Decryption; §164.312(e)(2)(ii) – Encryption.

The absence of an encryption method in the supplied configuration requires further investigation to determine whether stored information is adequately protected.

**Recommended action:** Configure appropriate encryption at rest and verify encryption settings for existing objects.

### F-03: Root Account Access Key Present

**Applicable provisions:** §164.308(a)(4) – Information Access Management; §164.312(d) – Person or Entity Authentication.

An unnecessary root access key increases the risk associated with compromise of privileged credentials.

**Recommended action:** Remove unnecessary root access keys, protect root credentials and enable MFA.

### F-04: Excessive Deployment Account Permissions

**Applicable provisions:** §164.308(a)(4) – Information Access Management; §164.312(a)(1) – Access Control.

Administrator-level permissions increase the potential impact of compromised deployment credentials.

**Recommended action:** Apply least-privilege permissions, rotate old credentials and strengthen authentication.

### F-05: Inactive Contractor Account Retains Privileges

**Applicable provisions:** §164.308(a)(3) – Workforce Security; §164.308(a)(4) – Information Access Management.

Inactive accounts retaining privileges may create unnecessary access risks.

**Recommended action:** Review account status, disable unnecessary accounts and implement periodic access reviews.

### F-06: Overly Permissive Lambda IAM Role

**Applicable provision:** §164.312(a)(1) – Access Control.

Wildcard permissions may grant a cloud function more access than necessary.

**Recommended action:** Replace wildcard permissions with specific actions and resources required by the function.

### F-07: Publicly Accessible Administrative Ports

**Applicable provisions:** §164.312(a)(1) – Access Control; §164.312(d) – Person or Entity Authentication.

Publicly accessible administrative services increase exposure to unauthorised connection attempts.

**Recommended action:** Restrict administrative access to approved network locations and require strong authentication.

### F-08: Database Port Open to All IP Addresses

**Applicable provisions:** §164.312(a)(1) – Access Control; §164.312(e)(1) – Transmission Security.

Public database access may increase the risk of unauthorised access to stored healthcare information.

**Recommended action:** Restrict database connectivity to authorised application resources and private network paths.

### F-09: CloudTrail Multi-Region Logging Disabled

**Applicable provision:** §164.312(b) – Audit Controls.

Limited regional logging coverage may reduce visibility into activity across the cloud environment.

**Recommended action:** Enable multi-region logging and centralise audit records.

### F-10: CloudTrail Log File Validation Disabled

**Applicable provisions:** §164.312(b) – Audit Controls; §164.312(c)(1) – Integrity.

Log integrity verification helps identify unauthorised modification of audit records.

**Recommended action:** Enable log file validation and protect audit records against modification and deletion.

### F-11: GuardDuty Disabled

**Applicable provisions:** §164.308(a)(1) – Security Management Process; §164.312(b) – Audit Controls.

Without GuardDuty, the environment lacks this additional managed threat-detection capability.

**Recommended action:** Enable GuardDuty, configure alerts and establish an appropriate security monitoring process.

### F-12: Medical IoT Devices Lack Network Segmentation

**Applicable provisions:** §164.312(a)(1) – Access Control; §164.312(e)(1) – Transmission Security.

Medical devices sharing a network segment with office systems may increase the risk of unauthorised access and lateral movement.

**Recommended action:** Introduce dedicated medical IoT network segments, restrict inter-network traffic and monitor device communication.

## 5. Compliance Review Considerations

The following areas require additional assessment:

1. Review access permissions for all systems processing ePHI.
2. Verify encryption at rest and in transit.
3. Review audit logging and monitoring coverage.
4. Confirm user authentication and privileged account controls.
5. Review medical device network isolation.
6. Evaluate incident-response procedures and contingency planning.
7. Maintain evidence supporting each compliance assessment.

## 6. Important Assessment Limitations

1. The HealthOS Medical environment is a fictional training scenario.
2. No live patient information was accessed.
3. The supplied configuration does not establish whether all systems process ePHI.
4. A security configuration weakness does not automatically establish a HIPAA violation.
5. HIPAA safeguard mappings require formal review and validation.
6. The supplied DISHA checklist is a separate training reference and is not an authoritative HIPAA compliance document.

## 7. Conclusion

The safeguard mapping connects the preliminary infrastructure findings with relevant HIPAA Security Rule provisions.

It highlights the importance of access control, workforce security, authentication, audit controls, integrity and transmission security.

Further technical validation and compliance review will be required to determine whether the proposed HealthOS Medical environment meets applicable healthcare information security requirements.