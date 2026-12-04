# AllSafe – Security Findings

This directory contains the security findings identified during the static and dynamic security assessment of the AllSafe Android application.

## Findings Summary

| ID | Finding | Severity | Status |
|---|---|---|---|
| F-01 | Sensitive Information Disclosure Through Logcat | Medium | Demonstrated |
| F-02 | Hardcoded Credentials and Password Hashes | Pending Assessment | Demonstrated |
| F-03 | Root Detection Bypass | Informational | Demonstrated |
| F-04 | Arbitrary Code Execution Through Insecure Plugin Loading | High | Demonstrated |
| F-05 | Certificate Pinning Bypass | Informational | Demonstrated |
| F-07 | Insecure Broadcast Receiver | Medium | Demonstrated |
| F-08 | Deep Link Exploitation | Medium | Demonstrated |
| F-09 | SQL Injection | High | Demonstrated |
| F-10 | Vulnerable WebView | High | Demonstrated |
| F-11 | Smali Patching | Informational | Demonstrated |
| F-12 | Native Library Analysis | Informational | Demonstrated |

## Finding Reports

- [F-01 – Insecure Logging](F-01-Insecure-Logging.md)
- [F-02 – Hardcoded Credentials](F-02-Hardcoded-Credentials.md)
- [F-03 – Root Detection Bypass](F-03-Root-Detection-Bypass.md)
- [F-04 – Arbitrary Code Execution](F-04-Arbitrary-Code-Execution.md)
- [F-05 – Certificate Pinning Bypass](F-05-Certificate-Pinning-Bypass.md)
- [F-07 – Insecure Broadcast Receiver](F-07-Insecure-Broadcast-Receiver.md)
- [F-08 – Deep Link Exploitation](F-08-Deep-Link-Exploitation.md)
- [F-09 – SQL Injection](F-09-SQL-Injection.md)
- [F-10 – Vulnerable WebView](F-10-Vulnerable-WebView.md)
- [F-11 – Smali Patching](F-11-Smali-Patching.md)
- [F-12 – Native Library Analysis](F-12-Native-Library-Analysis.md)

## Notes

- Severity ratings are provisional and should be finalized after assessing exploitability, affected data, and business impact.
- All listed challenges were successfully demonstrated during the assessment.
- F-03 and F-05 represent security control assessments rather than necessarily independent application vulnerabilities.
- F-11 represents a reverse-engineering and application modification exercise.
- Demonstrating a challenge does not automatically establish a production security vulnerability; findings should be evaluated based on their actual security impact.
