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
│   └── environment
