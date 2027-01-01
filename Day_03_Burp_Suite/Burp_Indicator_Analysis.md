# Day 3 – Burp Suite Fundamentals: Proxy, Repeater & Intruder

## Objective
Understand how a SOC analyst can inspect suspicious HTTP requests and record indicators.

## Proxy
Burp Proxy sits between a browser and a web application in an authorised test setup. It can capture HTTP requests and responses. Use only with the local training application and a browser deliberately configured for the lab.

## Repeater
Repeater resends a selected request after controlled edits. It helps compare response status, size, content, and timing when one parameter changes.

## Intruder
Intruder automates repeated requests using configured payload positions. Repeated, patterned requests may create detectable traffic. Keep any testing low-volume and limited to the local lab.

## Request inspection checklist
- Timestamp and source/destination
- HTTP method and URI
- Parameter name and location (query, form, JSON, cookie, header)
- Content type and user-agent
- Suspicious payload or encoding
- Response status, size, and timing
- Authentication/session context (never expose secrets in reports)
- Repetition rate and sequence

## Indicator list
| Indicator | Why it matters | Triage caution |
|---|---|---|
| Repeated parameter variations | May indicate probing | Could be normal QA |
| SQL syntax in a parameter | Possible SQLi probe | Keywords alone are not proof |
| Script-like markup in input | Possible XSS probe | Confirm rendering safely |
| Sequential object IDs | Possible IDOR enumeration | Confirm ownership and access |
| High request rate | May indicate automation | Compare with baseline and shared NAT |
| Unusual user-agent | May indicate a tool | User-agent can be spoofed |

**Evidence status:** Conceptual guide only; no Burp request/response capture or screenshot is claimed.
