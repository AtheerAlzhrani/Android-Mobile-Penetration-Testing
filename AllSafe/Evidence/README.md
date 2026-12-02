\# AllSafe – Evidence



This directory contains screenshots and supporting evidence collected during the static and dynamic security assessment of the AllSafe Android application.



\## Evidence Index



\### F-01 – Insecure Logging

| Evidence | Description |

|---|---|

| `F-01-logcat-sensitive-data.png` | Logcat output showing user-entered secret data. |



\### F-02 – Hardcoded Credentials

| Evidence | Description |

|---|---|

| `F-02-hardcoded-password-hashes.png` | JADX source code showing predefined usernames and password hashes. |



\### F-03 – Root Detection Bypass

| Evidence | Description |

|---|---|

| `F-03-frida-rootbeer-hooks.png` | Frida console showing successful RootBeer hooks. |

| `F-03-root-detection-bypassed.png` | AllSafe challenge displaying that root was not detected. |



\### F-04 – Arbitrary Code Execution

| Evidence | Description |

|---|---|

| `F-04-plugin-loading-code.png` | JADX source code showing the plugin-loading mechanism. |

| `F-04-poc-execution-logcat.png` | Logcat output confirming successful PoC execution. |



\## Evidence Guidelines



\- Capture clear screenshots with relevant commands or application output.

\- Avoid including passwords, tokens, or sensitive test values.

\- Use descriptive filenames.

\- Reference evidence files in their corresponding finding reports.

