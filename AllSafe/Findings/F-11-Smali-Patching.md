# F-11 – Smali Patching

## Overview

This assessment explores the modification of Android application bytecode using Smali to understand how client-side security checks and application logic can be altered.

## Target

- **Application:** AllSafe
- **Package:** `infosecadventures.allsafe`
- **Component:** Smali Patching Challenge

## Objective

Identify the relevant Smali implementation, modify the target logic, rebuild the APK, and verify whether the modified application behaves differently.

## Static Analysis

The assessment includes:

- Locating the relevant Smali classes and methods.
- Understanding the original application logic.
- Identifying conditional branches and validation checks.
- Reviewing the instructions responsible for the challenge behavior.

## Dynamic Analysis

### Test Methodology

1. Decode the original APK using Apktool.
2. Locate the target Smali class.
3. Inspect the relevant method and control flow.
4. Identify the instruction responsible for the target check.
5. Apply a controlled modification.
6. Rebuild and sign the modified APK.
7. Install the modified APK.
8. Verify the resulting application behavior.

### Tools

- Apktool
- JADX
- Android Debug Bridge (ADB)
- apksigner
- Mobexler

## Security Observation

Smali patching demonstrates that client-side application logic can be modified by an attacker with access to the APK.

Client-side security checks should therefore not be treated as trusted authorization controls.

## Recommendations

- Enforce sensitive authorization decisions on the backend.
- Avoid relying exclusively on client-side validation.
- Implement server-side integrity and authorization checks.
- Consider application integrity verification where appropriate.
- Protect sensitive operations independently of client-side logic.

## Evidence

| Evidence | Description |
|---|---|
| `F-11-original-smali-code.png` | Original Smali code before modification. |
| `F-11-modified-smali-code.png` | Modified Smali code showing the applied patch. |
| `F-11-patched-app-result.png` | Application output after installing the modified APK. |

## Status

Successfully Demonstrated.
