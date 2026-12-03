# AllSafe – Dynamic Analysis

## 1. Overview

Dynamic analysis was performed by executing the AllSafe Android application in a controlled testing environment and observing its runtime behavior.

The assessment focused on sensitive logging, root detection, runtime instrumentation, arbitrary code execution, Android window security, and network security controls.

## 2. Testing Environment

| Component | Details |
|---|---|
| Application | AllSafe |
| Package | `infosecadventures.allsafe` |
| Platform | Android |
| Testing Environment | Mobexler |
| Device Access | ADB over wireless connection |
| Instrumentation | Frida |
| Log Monitoring | Android Logcat |
| Network Analysis | Burp Suite |
| Static Analysis | JADX |
| APK Modification | Apktool |
| APK Signing | apksigner |
| APK Alignment | zipalign |

---

## 3. Insecure Logging

### Objective

Determine whether sensitive information entered into the application is exposed through Android system logs.

### Methodology

First, retrieve the application process ID:

```bash
adb shell pidof infosecadventures.allsafe
```

Monitor logs associated with the application process:

```bash
adb shell "logcat --pid=<PID> | grep -i secret"
```

A test value was entered into the application's field labelled `secret`.

### Observation

Logcat displayed an entry similar to:

```text
D ALLSAFE: User entered secret: [REDACTED]
```

### Result

The application logged user-provided secret data without appropriate protection.

**Status:** Verified.

### Impact

Sensitive values written to application logs may be exposed to debugging tools, privileged applications, or other log-access mechanisms, depending on the Android environment.

### Recommendation

- Remove sensitive data from production logs.
- Never log passwords, authentication tokens, or secrets.
- Use safe logging practices.
- Disable unnecessary debug logging in release builds.

---

## 4. Root Detection Bypass

### Objective

Use Frida to bypass the application's RootBeer-based root detection mechanism.

### Static Analysis

The application uses:

```java
com.scottyab.rootbeer.RootBeer
```

The `isRooted()` method invokes multiple root detection checks.

### Methodology

A Frida script was created to override the RootBeer detection methods.

**Script: `rootbeer-bypass.js`**

```javascript
Java.perform(function () {
    const RootBeer = Java.use("com.scottyab.rootbeer.RootBeer");

    RootBeer.isRooted.implementation = function () {
        console.log("[+] isRooted() called - returning false");
        return false;
    };

    RootBeer.isRootedWithoutBusyBoxCheck.implementation = function () {
        console.log("[+] isRootedWithoutBusyBoxCheck() called - returning false");
        return false;
    };

    RootBeer.isRootedWithBusyBoxCheck.implementation = function () {
        console.log("[+] isRootedWithBusyBoxCheck() called - returning false");
        return false;
    };

    console.log("[+] RootBeer hooks installed successfully");
});
```

Attach Frida to the running application:

```bash
frida -D <DEVICE_SERIAL> -p <PID> -l rootbeer-bypass.js
```

### Observation

Frida confirmed that the hooks were installed successfully.

After opening the Root Detection challenge, the application displayed:

```text
ROOT IS NOT DETECTED
```

### Result

The RootBeer detection methods were successfully bypassed through runtime instrumentation.

**Status:** Verified.

---

## 5. Arbitrary Code Execution – Plugin Loading

### Objective

Investigate whether an external application could provide a plugin that gets executed by AllSafe.

### Static Analysis

The `ArbitraryCodeExecution` class contains an `invokePlugins()` method that:

1. Enumerates installed packages.
2. Checks package names using the prefix `infosecadventures.allsafe`.
3. Creates a package context.
4. Loads `infosecadventures.allsafe.plugin.Loader`.
5. Invokes its `loadPlugin()` method through reflection.

### Proof of Concept

A separate Android PoC application was created with the package name:

```text
infosecadventures.allsafe.poc
```

The PoC included the following class:

```java
package infosecadventures.allsafe.plugin;

import android.util.Log;

public class Loader {

    public static void loadPlugin() {
        Log.i("AllSafePoC", "Plugin code executed successfully!");
    }
}
```

The application was built, signed, and installed alongside AllSafe.

### Execution

Restart AllSafe:

```bash
adb shell am force-stop infosecadventures.allsafe
adb shell monkey -p infosecadventures.allsafe 1
```

Monitor the PoC log:

```bash
adb logcat | grep AllSafePoC
```

### Observation

Logcat displayed:

```text
I AllSafePoC: Plugin code executed successfully!
```

### Result

The external PoC plugin method was successfully invoked through AllSafe's plugin-loading mechanism.

**Status:** Verified.

### Impact

An application with a matching package-name prefix can provide code that AllSafe loads and executes within its own application process.

This demonstrates arbitrary code execution in the AllSafe process, not root-level or device-wide compromise.

### Recommendation

- Do not trust packages based only on their names.
- Verify plugin signing certificates and integrity.
- Use a strict trusted-plugin allowlist.
- Avoid loading executable code from untrusted applications.

---

## 6. Secure Flag Bypass

### Objective

Investigate whether the Android `FLAG_SECURE` window protection could be bypassed using Frida.

### Methodology

A Frida script was created to hook:

- `Window.addFlags(int)`
- `Window.setFlags(int, int)`
- Activity lifecycle methods

The script attempted to remove the Android secure window flag:

```javascript
const SECURE = 0x2000;
```

### Observation

The initial Frida hook installation was attempted, but the application process terminated during instrumentation.

A subsequent spawn attempt resulted in a JNI-related error and process termination.

Successful removal of `FLAG_SECURE` was not demonstrated, and the screenshot protection remained in place.

### Result

**Status:** Not successfully bypassed – further investigation required.

### Recommendation

- Do not rely exclusively on client-side screenshot protection for sensitive information.
- Apply appropriate access controls to sensitive application data.
- Test security controls against runtime instrumentation.

---

## 7. Certificate Pinning Bypass

### Objective

Investigate the application's OkHttp certificate pinning implementation and intercept its HTTPS traffic using Burp Suite.

### Static Analysis

The application uses OkHttp's `CertificatePinner` to configure certificate hashes for:

```text
httpbin.io
```

The application sends an HTTPS request to:

```text
https://httpbin.io/json
```

### Initial Testing

The initial interception attempt was unsuccessful because the application did not trust user-installed CA certificates by default.

The Burp CA certificate was installed on the Android device, but the application's original network security configuration did not explicitly trust user-installed certificates.

### Frida Investigation

A Frida hook was prepared to target:

```text
okhttp3.CertificatePinner.check$okhttp()
```

The hook was intended to bypass OkHttp certificate pin validation.

Hook installation was confirmed, but execution of the hooked method was not independently verified.

### Network Security Configuration Modification

The APK was decoded using Apktool.

The `network_security_config.xml` file was modified to trust user-installed certificates in debug builds:

```xml
<debug-overrides>
    <trust-anchors>
        <certificates src="user"/>
    </trust-anchors>
</debug-overrides>
```

### Rebuild and Signing

The modified APK was:

1. Rebuilt using Apktool.
2. Aligned using zipalign.
3. Signed using apksigner.
4. Verified using V1, V2, and V3 signature schemes.
5. Reinstalled on the Android device.

### Traffic Interception

After launching the modified application and triggering the challenge, the HTTPS request appeared in Burp Suite.

Captured request:

```http
GET /json HTTP/1.1
Host: httpbin.io
Accept-Encoding: gzip, deflate, br
User-Agent: okhttp/4.9.0
Connection: keep-alive
```

### Result

**Status:** HTTPS interception demonstrated.

Successfully intercepted the AllSafe HTTPS request in Burp Suite after modifying the debug network security configuration and rebuilding, signing, and reinstalling the APK.

**Note:** This confirms successful traffic interception with the modified APK. The individual contribution of the Frida hook was not independently verified.

### Recommendation

- Protect certificate pinning against runtime instrumentation.
- Restrict user-installed CA trust in production builds.
- Keep debug-only trust overrides out of production releases.
- Avoid relying exclusively on client-side security controls.
- Implement appropriate server-side security controls.

---

## 8. Dynamic Analysis Summary

| ID | Test | Result | Status |
|---|---|---|---|
| F-01 | Insecure Logging | Sensitive test data observed in Logcat | Verified |
| F-02 | Hardcoded Credentials | Identified during static analysis; authentication validation pending | Pending |
| F-03 | Root Detection Bypass | RootBeer checks bypassed using Frida | Demonstrated |
| F-04 | Arbitrary Code Execution | External PoC plugin executed inside AllSafe process | Verified |
| F-05 | Certificate Pinning Bypass | HTTPS request intercepted after APK modification | Demonstrated |
| — | Secure Flag Bypass | Application terminated during instrumentation; bypass not demonstrated | Inconclusive |

## 9. Conclusion

Dynamic analysis demonstrated multiple security weaknesses and weaknesses in client-side security controls within the AllSafe application.

The most significant confirmed behavior was the execution of external plugin code inside the AllSafe application process.

Sensitive information exposure through Logcat, RootBeer detection bypass, and successful HTTPS traffic interception were also demonstrated.

The Secure Flag test remains inconclusive, while the hardcoded credential findings require additional authentication testing.

All testing was performed in a controlled lab environment.
