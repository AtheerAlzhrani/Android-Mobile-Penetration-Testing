# AllSafe – Security Findings

This directory contains the security findings identified during the static and dynamic assessment of the AllSafe Android application.

## Findings Summary

| ID | Finding | Severity | Status |
|---|---|---|---|
| F-01 | Sensitive Information Disclosure Through Logcat | Pending assessment | Verified |
| F-02 | Hardcoded Credentials and Password Hashes | Pending validation | Identified |
| F-03 | Root Detection Bypass | Informational | Demonstrated |
| F-04 | Arbitrary Code Execution Through Insecure Plugin Loading | High | Demonstrated |
| F-05 | Certificate Pinning Bypass | Informational | Demonstrated |

## Finding Reports

- [F-01 – Insecure Logging](F-01-Insecure-Logging.md)
- [F-02 – Hardcoded Credentials](F-02-Hardcoded-Credentials.md)
- [F-03 – Root Detection Bypass](F-03-Root-Detection-Bypass.md)
- [F-04 – Arbitrary Code Execution](F-04-Arbitrary-Code-Execution.md)
- [F-05 – Certificate Pinning Bypass](F-05-Certificate-Pinning-Bypass.md)

## Notes

Severity ratings are provisional and should be finalized after assessing exploitability, affected data, and business impact.

Root detection bypass and certificate pinning bypass are documented as security control assessments rather than confirmed independent vulnerabilities.
