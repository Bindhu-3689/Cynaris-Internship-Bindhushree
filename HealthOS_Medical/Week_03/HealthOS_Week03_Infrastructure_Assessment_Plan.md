# HealthOS Medical
## Week 3 – Infrastructure Security Assessment Plan

**Project:** AWS Cloud Security Architecture Review  
**Client:** HealthOS Medical  
**Industry:** Healthcare  
**Location:** Bengaluru, India  
**Assessment:** Infrastructure Assessment  
**Prepared by:** Cybersecurity Intern  
**Project Phase:** Phase 1 – Foundation & Discovery

---

## 1. Project Overview

HealthOS Medical is a fictional hospital group with approximately 1,500 staff members and 500,000 patient records migrating to Amazon Web Services (AWS).

The objective of this assessment is to review the proposed cloud infrastructure, identify security weaknesses, evaluate existing security controls and recommend remediation measures.

The assessment focuses on protecting patient information, maintaining system availability and ensuring appropriate access to healthcare infrastructure.

## 2. Assessment Objectives

The main objectives are:

1. Review the existing AWS infrastructure configuration.
2. Identify insecure network services and exposed ports.
3. Evaluate authentication and access-control mechanisms.
4. Review encryption at rest and in transit.
5. Assess logging and security monitoring capabilities.
6. Evaluate network segmentation and medical IoT security.
7. Review incident detection, containment and recovery procedures.
8. Document security findings with appropriate CVSS severity scores.
9. Map identified findings to relevant HIPAA Security Rule safeguards.
10. Prepare remediation recommendations and priorities.

## 3. Scope of Assessment

The assessment covers the following infrastructure components:

- AWS S3 storage buckets.
- AWS IAM users, roles and permissions.
- EC2 instances.
- AWS Lambda functions.
- API Gateway endpoints.
- AWS security groups.
- CloudTrail logging.
- GuardDuty monitoring.
- Healthcare data-handling processes.
- Medical IoT network security.
- Historical healthcare security incidents.

Testing will be restricted to supplied project datasets and authorised isolated laboratory environments.

No real hospital infrastructure or patient systems will be tested.

## 4. Five Architecture Domains

### Domain 1: Encryption

**Objective:** Protect sensitive healthcare information from unauthorised disclosure.

Checks:

- Verify encryption at rest for storage resources.
- Review S3 bucket encryption configurations.
- Review encryption key management.
- Check encryption requirements for patient databases.
- Review TLS configurations for data transmission.
- Identify sensitive data fields without encryption.

Expected outcome:

Identify encryption weaknesses and recommend appropriate encryption and key-management controls.

### Domain 2: Access Control

**Objective:** Ensure only authorised users and services can access healthcare information.

Checks:

- Review IAM users and assigned policies.
- Check MFA enforcement.
- Identify unnecessary administrator privileges.
- Review root account access keys.
- Check inactive and former employee accounts.
- Review password policies.
- Identify overly permissive IAM roles.
- Review API authentication mechanisms.

Expected outcome:

Identify excessive permissions, weak authentication and unnecessary access privileges.

### Domain 3: Logging and Monitoring

**Objective:** Ensure security events and patient information access can be monitored and investigated.

Checks:

- Review CloudTrail configuration.
- Verify multi-region logging.
- Review log integrity validation.
- Evaluate log retention.
- Check PHI access audit requirements.
- Review GuardDuty availability.
- Identify monitoring gaps.

Expected outcome:

Recommend improvements to security visibility, auditability and threat detection.

### Domain 4: Network Segmentation

**Objective:** Prevent unauthorised communication between infrastructure components and healthcare devices.

Checks:

- Review security group inbound rules.
- Identify publicly exposed administrative ports.
- Check database network exposure.
- Review EC2 public IP configurations.
- Evaluate medical IoT network isolation.
- Review vendor remote-access controls.
- Identify unnecessary network communication paths.

Expected outcome:

Recommend secure network boundaries and restricted access between systems.

### Domain 5: Incident Response

**Objective:** Ensure the hospital can detect, contain and recover from cybersecurity incidents.

Checks:

- Review historical incident records.
- Examine ransomware response procedures.
- Review compromised-account response.
- Assess medical IoT incident handling.
- Review backup and recovery procedures.
- Evaluate escalation and communication procedures.
- Review incident response documentation.

Expected outcome:

Identify incident response gaps and recommend improvements to detection, containment and recovery.

## 5. Assessment Methodology

The assessment will follow these stages:

**Stage 1 – Information Collection**
- Review supplied AWS configuration.
- Examine healthcare data dictionaries.
- Review incident logs.
- Study the medical IoT assessment.

**Stage 2 – Security Configuration Review**
- Examine cloud configuration.
- Review IAM permissions.
- Inspect network exposure.
- Evaluate encryption and logging controls.

**Stage 3 – Vulnerability Identification**
- Identify insecure configurations.
- Document potential attack surfaces.
- Validate findings using supplied evidence or authorised laboratory testing.

**Stage 4 – Risk Assessment**
- Assign appropriate CVSS scores.
- Classify findings by severity.
- Evaluate potential impact on patient information and hospital operations.

**Stage 5 – Remediation Planning**
- Recommend corrective actions.
- Prioritise critical and high-risk findings.
- Map findings to relevant HIPAA safeguards.

## 6. Tools and Resources

| Tool / Resource | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| Nmap | Network service and port assessment |
| Wireshark | Network traffic analysis |
| Burp Suite | Web application security testing |
| AWS configuration JSON | Cloud configuration review |
| GitHub | Version control and evidence management |
| Provided incident logs | Historical incident analysis |
| Healthcare security checklist | Supporting security-control reference |

## 7. Risk Classification

Findings will be classified using CVSS severity categories:

| Severity | CVSS Score |
|---|---|
| Critical | 9.0–10.0 |
| High | 7.0–8.9 |
| Medium | 4.0–6.9 |
| Low | 0.1–3.9 |
| None | 0.0 |

Final scores will be assigned after evaluating and validating each finding.

## 8. Compliance Mapping

Identified findings will be mapped to relevant HIPAA Security Rule safeguards, including:

- Administrative safeguards.
- Physical safeguards.
- Technical safeguards.

The mapping will identify the relevant safeguard, associated security gap and recommended remediation.

## 9. Expected Deliverables

1. Infrastructure security assessment plan.
2. Initial infrastructure security baseline.
3. Five-domain security assessment checklist.
4. Vulnerability findings register.
5. CVSS-based risk classification.
6. HIPAA safeguard mapping.
7. Remediation priority matrix.
8. Annotated cloud architecture diagram.

## 10. Conclusion

This infrastructure assessment will establish an understanding of the security posture of the proposed HealthOS Medical AWS environment.

By reviewing encryption, access control, logging, network segmentation and incident response, the assessment aims to identify security weaknesses and recommend practical improvements.

The findings will support the secure migration and protection of healthcare information within the proposed cloud environment.