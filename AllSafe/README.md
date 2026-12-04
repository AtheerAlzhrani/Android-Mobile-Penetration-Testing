# AllSafe – Android Mobile Application Security Testing

## Overview

This project documents the security assessment of the AllSafe Android application, a deliberately vulnerable application designed for practicing Android application penetration testing.

The assessment covers static and dynamic analysis, reverse engineering, Frida instrumentation, network traffic interception, Smali patching, native library analysis, and the identification and demonstration of common Android security weaknesses.

## Objectives

- Perform static analysis of the APK.
- Inspect application components, permissions, and security configurations.
- Perform dynamic analysis on a rooted Android device.
- Practice Frida-based runtime manipulation and method hooking.
- Investigate insecure data handling and code-loading mechanisms.
- Analyze certificate pinning and intercept HTTPS traffic.
- Test exported components, broadcast receivers, and deep links.
- Explore SQL injection and vulnerable WebView challenges.
- Perform Smali patching and APK modification.
- Analyze native libraries and JNI methods.
- Document findings, evidence, impact, and remediation.

## Environment

| Component | Tool |
|---|---|
| Testing VM | Mobexler |
| Target Platform | Android |
| Static Analysis | JADX, Apktool |
| Dynamic Analysis | Frida, ADB, Logcat |
| Network Analysis | Burp Suite |
| Reverse Engineering | JADX, Apktool, readelf, objdump |
| Runtime Instrumentation | Frida, Objection |
| APK Signing | apksigner |
| APK Alignment | zipalign |
| Native Analysis | ELF analysis tools |

## Project Structure

```text
AllSafe/
├── README.md
├── Setup/
│   └── environment-setup.md
├── Static-Analysis/
│   └── static-analysis.md
├── Dynamic-Analysis/
│   └── dynamic-analysis.md
├── Findings/
│   ├── README.md
│   ├── F-01-Insecure-Logging.md
│   ├── F-02-Hardcoded-Credentials.md
│   ├── F-03-Root-Detection-Bypass.md
│   ├── F-04-Arbitrary-Code-Execution.md
│   ├── F-05-Certificate-Pinning-Bypass.md
│   ├── F-07-Insecure-Broadcast-Receiver.md
│   ├── F-08-Deep-Link-Exploitation.md
│   ├── F-09-SQL-Injection.md
│   ├── F-10-Vulnerable-WebView.md
│   ├── F-11-Smali-Patching.md
│   └── F-12-Native-Library-Analysis.md
└── Evidence/
    └── README.md
```

## Challenges and Progress

| # | Challenge | Status |
|---|---|---|
| 1 | Insecure Logging | Successfully demonstrated |
| 2 | Hardcoded Credentials | Identified and demonstrated |
| 3 | Root Detection Bypass | Successfully demonstrated using Frida |
| 4 | Arbitrary Code Execution | Successfully demonstrated using a PoC application |
| 5 | Secure Flag Bypass | Attempted; bypass not confirmed |
| 6 | Certificate Pinning Bypass | HTTPS interception demonstrated after APK modification |
| 7 | Insecure Broadcast Receiver | Successfully demonstrated |
| 8 | Deep Link Exploitation | Successfully demonstrated |
| 9 | SQL Injection | Successfully demonstrated |
| 10 | Vulnerable WebView | Successfully demonstrated |
| 11 | Smali Patching | Successfully demonstrated |
| 12 | Native Library Analysis | Successfully demonstrated |



## Findings Summary

| ID | Finding | Status |
|---|---|---|
| F-01 | Sensitive Information Disclosure Through Logcat | Demonstrated |
| F-02 | Hardcoded Credentials and Password Hashes | Demonstrated |
| F-03 | Root Detection Bypass | Demonstrated |
| F-04 | Arbitrary Code Execution Through Insecure Plugin Loading | Demonstrated |
| F-05 | Certificate Pinning Bypass | Demonstrated |
| F-07 | Insecure Broadcast Receiver | Demonstrated |
| F-08 | Deep Link Exploitation | Demonstrated |
| F-09 | SQL Injection | Demonstrated |
| F-10 | Vulnerable WebView | Demonstrated |
| F-11 | Smali Patching | Demonstrated |
| F-12 | Native Library Analysis | Demonstrated |

**Note:** Challenge demonstrations do not necessarily confirm every potential real-world impact. For example, the F-07 assessment confirmed that an external broadcast triggered the receiver and generated a request; server-side note creation was not independently verified. F-05 HTTPS interception was achieved after modifying the APK's Network Security Configuration, rather than through a confirmed Frida pinning-hook execution.

## Documentation

- [Environment Setup](Setup/environment-setup.md)
- [Static Analysis](Static-Analysis/static-analysis.md)
- [Dynamic Analysis](Dynamic-Analysis/dynamic-analysis.md)
- [Security Findings](Findings/README.md)
- [Evidence](Evidence/README.md)

## Disclaimer

This project is intended for educational purposes and authorized security testing only. All testing was performed against a deliberately vulnerable application in a controlled environment.
