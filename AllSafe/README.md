# AllSafe – Android Mobile Application Security Testing

## Overview

This project documents the security assessment of the AllSafe Android application, a deliberately vulnerable application designed for practicing Android application penetration testing.

The assessment focuses on static analysis, dynamic analysis, reverse engineering, Frida instrumentation, native library analysis, network traffic interception, and identifying common Android security weaknesses.

## Objectives

- Perform static analysis of the APK.
- Inspect application components and configurations.
- Perform dynamic analysis on a rooted Android device.
- Practice Frida-based runtime manipulation and method hooking.
- Investigate insecure data handling and code-loading mechanisms.
- Analyze certificate pinning and intercept HTTPS traffic.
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
| Runtime Instrumentation | Frida |
| APK Signing | apksigner |
| APK Alignment | zipalign |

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
│   └── F-05-Certificate-Pinning-Bypass.md
└── Evidence/
    └── README.md
```

## Challenges and Progress

| # | Challenge | Status |
|---|---|---|
| 1 | Insecure Logging | Verified |
| 2 | Hardcoded Credentials | Identified; authentication validation pending |
| 3 | Root Detection Bypass | Successfully demonstrated using Frida |
| 4 | Arbitrary Code Execution | Successfully demonstrated using a PoC application |
| 5 | Secure Flag Bypass | Attempted; bypass not confirmed |
| 6 | Certificate Pinning Bypass | HTTPS interception demonstrated after APK modification |
| 7 | Insecure Broadcast Receiver | Not started |
| 8 | Deep Link Exploitation | Not started |
| 9 | SQL Injection | Not started |
| 10 | Vulnerable WebView | Not started |
| 11 | Smali Patching | In Progress |
| 12 | Native Library Analysis | In Progress |

## Recent Work

### Challenge 11 – Smali Patching

- Located the firewall state in the application's Smali code.
- Modified the firewall state from `INACTIVE` to `ACTIVE`.
- Rebuilt and aligned the modified APK.
- Signed the modified APK and installed it on Android.
- Prepared runtime verification and screenshot evidence.

### Challenge 12 – Native Library Analysis

- Identified native libraries for multiple Android architectures.
- Inspected `libnative_library.so` using ELF symbol analysis.
- Identified native functions including:
  - `checkPass`
  - `hardcoreEncryption`
  - `jstring2string`
  - `Java_infosecadventures_allsafe_challenges_NativeLibrary_checkPassword`
- Analyzed the Smali implementation to identify the JNI method invocation.
- Used Frida to hook `NativeLibrary.checkPassword(String)`.
- Configured the hook to return `true` and bypass native password validation.
- Prepared runtime verification and screenshot evidence.

## Findings Summary

| ID | Finding | Status |
|---|---|---|
| F-01 | Sensitive Information Disclosure Through Logcat | Verified |
| F-02 | Hardcoded Credentials and Password Hashes | Identified |
| F-03 | Root Detection Bypass | Demonstrated |
| F-04 | Arbitrary Code Execution Through Insecure Plugin Loading | Demonstrated |
| F-05 | Certificate Pinning Bypass | Demonstrated |

## Documentation

- [Environment Setup](Setup/environment-setup.md)
- [Static Analysis](Static-Analysis/static-analysis.md)
- [Dynamic Analysis](Dynamic-Analysis/dynamic-analysis.md)
- [Security Findings](Findings/README.md)
- [Evidence](Evidence/README.md)

## Disclaimer

This project is intended for educational purposes and authorized security testing only. All testing was performed against a deliberately vulnerable application in a controlled environment.
