# Day 4 – SQLMap: Automated SQL Injection Testing

## Objective
Recognise characteristics of automated SQL injection testing and compare them with manual probing.

## What SQLMap is
SQLMap is an automated tool used by authorised testers to assess SQL injection. It can send sequences of requests with different test patterns and analyse application responses.

## Detection ideas
- Repeated requests to the same endpoint and parameter.
- Similar request structure with changing payload values.
- Bursty or patterned request rates.
- User-agent strings that identify SQLMap (but can be changed).
- Response-time changes or database error patterns.
- Multiple SQLi test techniques attempted against one parameter.

## Manual vs automated testing
| Aspect | Manual | Automated SQLMap testing |
|---|---|---|
| Request pattern | Often fewer crafted requests | Often many structured variations |
| Rate | Usually slower, varies | Rapid or configurable |
| Payloads | Selected by tester | Generated from configured tests |
| User-agent | Browser/custom client | May identify tool, but can change |
| Detection limitation | Low volume may blend in | Rate/pattern can be more distinctive |

## Detection idea
Alert when one source sends an unusual number of requests to the same endpoint while repeatedly varying one parameter and producing SQL-related errors or response-time anomalies. Tune thresholds and correlate with application/database telemetry.

## Limitations
- User-agent strings are not proof; they are easy to spoof.
- Rate-based rules can miss slow testing and flag legitimate scanners.
- Encrypted traffic limits network payload visibility unless authorised inspection is available.
- A suspicious request does not prove successful exploitation.
- Correlate WAF, web, application, database, identity, and endpoint logs.

**Evidence status:** Detection note only. No SQLMap traffic was generated or captured in the local lab.
