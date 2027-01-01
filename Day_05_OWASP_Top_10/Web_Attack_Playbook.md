# Playbook 2 – Web Application Attack Alert Response

## Purpose
A repeatable SOC workflow for investigating suspected web application attacks.

## 1. Alert intake
1. Record alert ID, UTC timestamp, source/destination, hostname, endpoint, HTTP method, account, and detection rule.
2. Preserve raw request/response and relevant WAF, web, application, database, identity, and endpoint logs.
3. Record evidence source and location. Redact credentials, tokens, cookies, and personal data.

## 2. Initial triage
1. Identify suspected class: SQLi, XSS, CSRF, IDOR, authentication abuse, or other.
2. Validate the indicator; a keyword or status code alone is not proof.
3. Establish scope: endpoint, accounts, records, time window, source addresses, and related alerts.
4. Compare activity with baseline and known authorised testing.

## 3. Severity and escalation
- **Low:** weak or unconfirmed indicator, no impact evidence.
- **Medium:** credible probing or suspicious activity; impact not established.
- **High:** confirmed unauthorised access, sensitive data exposure, account compromise, or persistent unsafe content.
- **Critical:** widespread/ongoing compromise, privileged takeover, major sensitive-data exposure, or material service disruption.

Escalate high/critical confirmed impact, suspected data exposure, privileged compromise, or active exploitation to the SOC lead and application/security owner. Follow incident, privacy, and legal escalation policy.

## 4. Containment
Use proportionate approved controls: temporary WAF rule, rate limit, endpoint restriction, account/session protection, or component isolation. Preserve evidence and coordinate disruptive changes with the service owner.

## 5. Eradication and recovery
Fix root cause using parameterised queries, context-aware output encoding, CSRF protection, server-side object authorisation, and secure authentication/session controls. Test changes, rotate affected secrets if needed, restore service safely, and monitor recurrence.

## 6. Communication
Provide what happened, affected systems/accounts, confirmed versus suspected impact, actions taken, outstanding risks, owner, and next update time. Avoid unsupported claims and never include passwords or tokens.

## 7. Closure
Document timeline, evidence, root cause, impact, containment, remediation, validation, lessons learned, and detection improvements.
