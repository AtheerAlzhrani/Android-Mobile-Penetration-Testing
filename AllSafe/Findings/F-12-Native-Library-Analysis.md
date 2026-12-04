# F-12 – Native Library Analysis

## Overview

This assessment examines native libraries included in the AllSafe Android application to understand their functionality and identify potential security weaknesses in native code.

## Target

- **Application:** AllSafe
- **Package:** `infosecadventures.allsafe`
- **Component:** Native Library Challenge

## Objective

Analyze native libraries, inspect exported functions and strings, and understand how the Android application interacts with native code through the Java Native Interface (JNI).

## Static Analysis

The assessment includes:

- Identifying native libraries inside the APK.
- Inspecting library architecture and file format.
- Extracting readable strings.
- Identifying exported symbols.
- Reviewing JNI methods and native function references.
- Analyzing relevant native code and challenge logic.

## Dynamic Analysis

### Test Methodology

1. Extract native libraries from the APK.
2. Identify the target `.so` file.
3. Inspect library strings and exported symbols.
4. Analyze relevant functions using suitable reverse-engineering tools.
5. Trace JNI interactions between Java/Kotlin and native code.
6. Validate the identified behavior through controlled testing.

### Tools

- JADX
- Apktool
- readelf
- strings
- Ghidra
- ADB

## Security Observation

Native code can introduce security weaknesses that may not be immediately visible during Java/Kotlin source analysis.

Potential issues include:

- Hardcoded secrets.
- Insecure cryptographic implementations.
- Unsafe memory operations.
- Insufficient input validation.
- Improper JNI interaction.

## Recommendations

- Avoid storing sensitive secrets directly in native libraries.
- Use secure and well-maintained cryptographic implementations.
- Validate inputs passed through JNI.
- Apply secure memory-handling practices.
- Review native dependencies and exported functions.
- Avoid relying on native code obfuscation as a security control.


## Status

Successfully Demonstrated.
