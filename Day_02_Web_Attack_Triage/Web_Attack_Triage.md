# Day 2 – XSS, CSRF, IDOR & Broken Authentication

## 1. Cross-Site Scripting (XSS)
**Description:** Untrusted content is rendered as executable script in another user's browser.  
**Indicators:** Script-like markup or event handlers in inputs; reflected/stored payload patterns; confirmed unexpected browser-side execution in a controlled test.  
**What logs may miss:** Client-side execution may not appear in server logs; encoded or fragmented payloads can evade simple string matching.  
**Severity:** Context-dependent; stored XSS affecting privileged users or many users can be high impact.  
**Response:** Preserve request/response evidence, identify affected page and input, remove unsafe content if confirmed, and apply context-aware output encoding.

## 2. Cross-Site Request Forgery (CSRF)
**Description:** A victim's authenticated browser is induced to send an unwanted state-changing request.  
**Indicators:** Unexpected state-changing requests, absent/invalid anti-CSRF token, suspicious origin/referrer context, or actions inconsistent with user behaviour.  
**What logs may miss:** Logs may show a valid authenticated request but not how the user was induced to send it.  
**Severity:** Depends on the action and account privileges.  
**Response:** Verify the action, preserve evidence, and enforce anti-CSRF tokens and suitable SameSite cookie settings.

## 3. Insecure Direct Object Reference (IDOR)
**Description:** An application exposes an object identifier but fails to check whether the requester is authorised to access that object.  
**Indicators:** Requests for object IDs outside the user's normal scope; sequential ID access; a response containing another user's record.  
**What logs may miss:** A 200 response alone does not establish whether the object belonged to the requester.  
**Severity:** High where sensitive records are exposed; confirm actual unauthorised access.  
**Response:** Preserve access logs, identify affected objects/accounts, and enforce server-side object-level authorisation.

## 4. Broken Authentication
**Description:** Weak or incorrectly implemented authentication/session controls enable account compromise or misuse.  
**Indicators:** Repeated failed logins, password spraying, unusual successful login after failures, anomalous session reuse, or weak reset/MFA flows.  
**What logs may miss:** Shared NAT/VPN addresses can make multiple users look like one source; session theft may not produce failed logins.  
**Severity:** Medium to Critical, depending on account privilege and impact.  
**Response:** Protect affected accounts, revoke sessions/tokens if compromise is suspected, require credential reset/MFA where appropriate, and review subsequent activity.

## Triage matrix
| Type | Key indicator | Initial severity guide | Validation |
|---|---|---|---|
| XSS | Script-like input or confirmed execution | Medium–High | Stored/reflected/DOM context and affected users |
| CSRF | Unexpected state-changing request/token failure | Medium–High | Session, origin context, action impact |
| IDOR | Access outside user's permissions | High if sensitive data exposed | Ownership and authorisation result |
| Broken authentication | Login/session anomaly | Medium–Critical | Account privilege and confirmed compromise |

## Illustrative triage entries – NOT captured lab events
1. **XSS-TRAIN-01:** Script-like input in a comment field. Severity: Medium pending confirmation. Containment: preserve evidence, remove unsafe content if confirmed, fix output encoding.
2. **CSRF-TRAIN-01:** State-changing request lacks expected token. Severity: Medium pending validation. Containment: verify action/session and enforce token validation.
3. **IDOR-TRAIN-01:** User A appears to request an object assigned to User B. Severity: High if access is confirmed. Containment: restrict endpoint and correct server-side authorisation.
4. **AUTH-TRAIN-01:** Multiple failed logins followed by a successful privileged login. Severity: High pending account review. Containment: protect account, revoke sessions if compromise is suspected, investigate subsequent actions.

**Evidence status:** Scenario-based learning entries only. No genuine DVWA/Burp traffic was captured because DVWA login remains unresolved.
