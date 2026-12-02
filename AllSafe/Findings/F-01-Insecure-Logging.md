\# F-01 – Sensitive Information Disclosure Through Logcat



| Field | Details |

|---|---|

| Finding ID | F-01 |

| Category | Information Disclosure |

| Affected Component | AllSafe Android Application |

| Package | `infosecadventures.allsafe` |

| Status | Verified |

| Severity | Pending assessment |



\## Description



The application writes user-provided values from a field labelled `secret` to Android Logcat.



During dynamic testing, the application exposed the entered value through a debug log entry.



\## Evidence



```text

D ALLSAFE: User entered secret: \[REDACTED]

```



\## Reproduction Steps



1\. Launch AllSafe.

2\. Navigate to the relevant challenge.

3\. Enter a test value in the field labelled `secret`.

4\. Retrieve the application PID:



```bash

adb shell pidof infosecadventures.allsafe

```



5\. Monitor application logs:



```bash

adb shell "logcat --pid=<PID> | grep -i secret"

```



6\. Observe the logged value.



\## Impact



Sensitive information written to Logcat may be exposed through debugging or privileged log-access mechanisms, depending on the Android environment.



The actual impact depends on the sensitivity of the logged data and the ability of other parties to access the logs.



\## Root Cause



The application logs user-provided secret data without appropriate filtering or redaction.



\## Recommendation



\- Remove sensitive values from application logs.

\- Never log passwords, authentication tokens, or secrets.

\- Use safe logging practices.

\- Disable unnecessary debug logging in production builds.



\## Evidence Files



\- `Evidence/F-01-logcat-sensitive-data.png`

