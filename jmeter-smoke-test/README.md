# Login API Smoke Test

## Overview

I used Apache JMeter to run a small smoke test against a login API in a training environment. The test extracted an access token and used it for an authenticated request.

## Configuration

| Setting | Value |
| --- | ---: |
| Virtual users | 3 |
| Loop count | 1 |
| Ramp-up | 1 second |

## Recorded results

| Metric | Result |
| --- | ---: |
| Average response time | 2,780 ms |
| Maximum response time | 5,071 ms |
| Error rate | 0% |

This was a smoke test only. It does not provide load, stress, or endurance test results.

## Tools and artifact status

Apache JMeter. The `.jmx` test plan is not included yet, so this README describes the recorded exercise but is not a runnable JMeter test.

No company names, private endpoints, tokens, or credentials are included.
