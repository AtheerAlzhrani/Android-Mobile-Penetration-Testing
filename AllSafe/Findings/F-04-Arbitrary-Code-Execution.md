# F-04 – Arbitrary Code Execution Through Insecure Plugin Loading

| Field | Details |
|---|---|
| Finding ID | F-04 |
| Category | Insecure Dynamic Code Loading |
| Affected Component | `ArbitraryCodeExecution.invokePlugins()` |
| Package | `infosecadventures.allsafe` |
| Severity | High – provisional |
| Status | Successfully demonstrated |

## Description

The application enumerates installed packages and attempts to load a plugin from packages whose names begin with:

`infosecadventures.allsafe`

It creates a package context, obtains its class loader, loads a predefined plugin class, and invokes its method using reflection.

The package-name prefix check does not establish the authenticity of the plugin application.

## Root Cause

The application relies on a package-name prefix to identify trusted plugin providers without visible signing-certificate verification in the inspected method.

## Proof of Concept

A separate Android application was created with the package name:

`infosecadventures.allsafe.poc`

The PoC implemented:

```java
public static void loadPlugin() {
    Log.i("AllSafePoC", "Plugin code executed successfully!");
}
```

The PoC was installed alongside AllSafe.

## Reproduction Steps

1. Install AllSafe.
2. Install the PoC application.
3. Restart AllSafe:

```bash
adb shell am force-stop infosecadventures.allsafe
adb shell monkey -p infosecadventures.allsafe 1
```

4. Monitor Logcat:

```bash
adb logcat | grep AllSafePoC
```

5. Observe the execution message.

## Evidence

```text
I AllSafePoC: Plugin code executed successfully!
```

This confirms that the PoC plugin method was invoked through AllSafe's plugin-loading mechanism.

## Impact

An application with a matching package-name prefix can provide code that AllSafe loads and executes within its own application process.

This demonstrates code execution in the vulnerable application's process. It does not demonstrate root-level or device-wide compromise.

## Recommendation

- Do not trust applications based only on package names.
- Verify plugin signing certificates against a trusted allowlist.
- Validate plugin integrity before loading executable code.
- Avoid loading code from untrusted third-party applications.
- Fail securely when plugin validation fails.

## Evidence Files

- `Evidence/F-04-plugin-loading-code.png`
- `Evidence/F-04-poc-execution-logcat.png`
