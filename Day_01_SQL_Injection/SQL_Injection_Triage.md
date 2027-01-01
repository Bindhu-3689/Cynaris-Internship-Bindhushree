# Day 1 – SQL Injection: Theory, Types & Detection

## Objective
Understand SQL injection (SQLi), recognise suspicious HTTP input, and document a SOC triage decision.

## What is SQL injection?
SQLi occurs when an application places untrusted input into a database query without safe parameterisation, allowing the input to alter the query's intended logic.

## Common types
- **Error-based:** database errors reveal query or database details.
- **UNION-based:** an injected query attempts to combine results from another query.
- **Boolean-based blind:** response differences reveal whether a condition is true or false.
- **Time-based blind:** response delays are used to infer query behaviour.
- **Out-of-band:** results are inferred through a separate communication channel.

## Detection indicators
- Unexpected SQL syntax or operators in parameters.
- Quotes, comments, or boolean expressions in query strings or form fields.
- Repeated requests that vary one parameter at a time.
- Database error messages in application responses.
- Unusual response-size, status-code, or timing patterns.
- A sequence of probing requests from one source.

A keyword alone is not proof. Correlate request evidence with application and database behaviour.

## Illustrative triage entry – NOT a captured lab event
**Scenario ID:** SQLI-TRAIN-01  
**Request found:** `GET /item?id=1%27%20OR%20%271%27%3D%271 HTTP/1.1`  
**Parameter:** `id`  
**Indicator:** Encoded quote and boolean expression in an identifier parameter.  
**Severity:** Medium, provisional; increase if unauthorised access or impact is confirmed.  
**Triage:** Preserve request and relevant application/database logs; compare response with baseline; identify source, account, endpoint, and request frequency.  
**Containment:** If confirmed malicious, apply proportionate WAF blocking or rate limiting while preserving evidence. Remediate using parameterised queries and least-privilege database accounts.  
**Evidence status:** Illustrative only. No genuine DVWA request or log was captured.

## Synthetic example log line
`2027-01-01T10:15:22Z app01 access: src=192.0.2.25 method=GET path=/item?id=1%27%20OR%20%271%27%3D%271 status=200 bytes=1840 ua="TrainingClient/1.0"`

This line is fabricated for learning and must not be represented as a real system log. A 200 response does not prove successful exploitation.

## Analyst notes
Record UTC time, source, destination, account, endpoint, parameter, outcome, and evidence location. Redact credentials and session tokens.
