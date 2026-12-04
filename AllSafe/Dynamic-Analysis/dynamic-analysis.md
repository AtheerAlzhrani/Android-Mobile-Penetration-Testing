# AllSafe – Dynamic Analysis

## 1. Overview

Dynamic analysis was performed by executing the AllSafe Android application in a controlled testing environment and observing its runtime behavior.

The assessment focused on identifying and demonstrating Android application security weaknesses through runtime instrumentation, reverse engineering, network traffic interception, component interaction, and controlled exploitation.

The assessment covered sensitive information disclosure, hardcoded credentials, root detection, plugin loading, certificate pinning, broadcast receivers, deep links, SQL injection, WebView security, Smali modification, and native library analysis.

## 2. Testing Environment

| Component | Details |
|---|---|
| Application | AllSafe |
| Package | `infosecadventures.allsafe` |
| Platform | Android |
| Testing Environment | Mobexler |
| Device Access | ADB over wireless connection |
| Instrumentation | Frida |
| Runtime Analysis | Objection |
| Log Monitoring | Android Logcat |
| Network Analysis | Burp Suite |
| Static Analysis | JADX |
| APK Modification | Apktool |
| APK Signing | apksigner |
| APK Alignment | zipalign |
| Native Analysis | Ghidra and command-line utilities |

---

## 3. F-01 – Insecure Logging

### Objective

Determine whether sensitive information entered into the application is exposed through Android system logs.

### Methodology

Retrieve the application process ID:

```bash
adb shell pidof infosecadventures.allsafe
```

Monitor application logs:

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

The application successfully logged user-provided secret data without appropriate protection.

**Status:** Demonstrated.

### Impact

Sensitive values written to application logs may be exposed through debugging tools, privileged applications, or other log-access mechanisms, depending on the Android environment.

### Recommendation

- Remove sensitive data from application logs.
- Never log passwords, authentication tokens, or secrets.
- Use safe logging practices.
- Disable unnecessary debug logging in release builds.

---

## 4. F-02 – Hardcoded Credentials and Password Hashes

### Objective

Identify predefined credentials and password hashes embedded in the application.

### Methodology

The application's database initialization logic was inspected using JADX.

The `populateDatabase()` method was examined to identify predefined user records and password hashes.

### Observation

The application contained predefined usernames and 32-character hexadecimal password hashes.

The identified administrator hash corresponded to the MD5 hash of `admin`.

### Result

Hardcoded usernames and password hashes were successfully identified in the application implementation.

**Status:** Demonstrated.

### Impact

Hardcoded authentication information can expose sensitive implementation details and may facilitate unauthorized access if the records are used by an authentication mechanism.

### Recommendation

- Avoid embedding credentials in application code.
- Do not use MD5 for password storage.
- Use secure password hashing algorithms such as Argon2id, scrypt, or bcrypt.
- Perform authentication and authorization securely on the backend.

---

## 5. F-03 – Root Detection Bypass

### Objective

Use Frida to bypass the application's RootBeer-based root detection mechanism.

### Static Analysis

The application uses:

```java
com.scottyab.rootbeer.RootBeer
```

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

**Status:** Demonstrated.

### Recommendation

- Do not rely exclusively on client-side root detection.
- Implement appropriate server-side security controls.
- Consider runtime integrity checks as an additional security layer.

---

## 6. F-04 – Arbitrary Code Execution Through Plugin Loading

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

**Status:** Demonstrated.

### Impact

An application with a matching package-name prefix can provide code that AllSafe loads and executes within its own application process.

This demonstrates code execution inside the AllSafe process, not root-level or device-wide compromise.

### Recommendation

- Do not trust packages based only on their names.
- Verify plugin signing certificates and integrity.
- Use a strict trusted-plugin allowlist.
- Avoid loading executable code from untrusted applications.

---

## 7. F-05 – Certificate Pinning Bypass

### Objective

Investigate the application's OkHttp certificate pinning implementation and intercept HTTPS traffic using Burp Suite.

### Static Analysis

The application uses OkHttp's `CertificatePinner` with a configuration referencing:

```text
httpbin.io
```

The application sends an HTTPS request to:

```text
https://httpbin.io/json
```

### Initial Testing

The initial interception attempt was unsuccessful because the original application configuration did not trust user-installed CA certificates by default.

### Frida Investigation

A Frida hook was prepared to target:

```text
okhttp3.CertificatePinner.check$okhttp()
```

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
4. Verified using the supported signature schemes.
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

HTTPS interception was successfully demonstrated after modifying the application's network security configuration and rebuilding the APK.

**Status:** Demonstrated.

**Note:** This confirms HTTPS interception with the modified APK. The individual contribution of the Frida hook was not independently verified.

### Recommendation

- Protect certificate pinning against runtime instrumentation.
- Restrict user-installed CA trust in production builds.
- Keep debug-only trust overrides out of production releases.
- Avoid relying exclusively on client-side security controls.

---

## 8. F-07 – Insecure Broadcast Receiver

### Objective

Determine whether an external application or process can trigger the exported broadcast receiver and influence its behavior.

### Static Analysis

The manifest declares the following receiver as exported:

```xml
<receiver
    android:exported="true"
    android:name="infosecadventures.allsafe.challenges.NoteReceiver">
```

The receiver registers the action:

```text
infosecadventures.allsafe.action.PROCESS_NOTE
```

### Methodology

An external broadcast was sent using ADB with attacker-controlled extras.

Example:

```bash
adb shell am broadcast \
-a infosecadventures.allsafe.action.PROCESS_NOTE \
-n infosecadventures.allsafe/infosecadventures.allsafe.challenges.NoteReceiver \
--es server prod.allsafe.infosecadventures.io \
--es note ExternalBroadcastTest \
--es notification_message "External Broadcast Test"
```

### Observation

The receiver processed the external broadcast and constructed an HTTP request.

The request was captured in Burp Suite:

```http
GET /api/v1/note/add?auth_token=<LAB_TOKEN>&note=ExternalBroadcastTest HTTP/1.1
Host: prod.allsafe.infosecadventures.io
User-Agent: okhttp/4.9.0
```

Logcat also showed the generated request URL.

### Result

The exported receiver was successfully triggered externally, and the attacker-controlled note value was included in the generated HTTP request.

**Status:** Demonstrated.

**Note:** The request generation and interception were verified. Successful server-side note creation was not independently confirmed.

### Impact

- Unauthorized triggering of application functionality.
- Manipulation of request parameters.
- Exposure of a predefined application token.
- Unintended network requests.

### Recommendation

- Restrict exported receivers when external access is unnecessary.
- Validate and sanitize broadcast extras.
- Apply appropriate sender authentication.
- Avoid embedding authentication tokens in client-side code.
- Use HTTPS for sensitive network communication.

---

## 9. F-08 – Deep Link Exploitation

### Objective

Determine whether the exported DeepLinkTask activity can be invoked externally using a crafted URI.

### Static Analysis

The activity is declared as exported and registers a custom URI scheme:

```text
allsafe://infosecadventures/congrats
```

The activity retrieves the incoming URI and extracts the `key` query parameter.

The expected key is stored in the application's string resources.

### Methodology

The predefined key was identified through reverse engineering of:

```text
res/values/strings.xml
```

The activity was invoked externally using ADB:

```bash
adb shell am start \
-a android.intent.action.VIEW \
-d "allsafe://infosecadventures/congrats?key=<KEY>" \
-n infosecadventures.allsafe/infosecadventures.allsafe.challenges.DeepLinkTask
```

### Observation

The application processed the externally supplied URI and evaluated the supplied key against its embedded value.

### Result

The Deep Link challenge was successfully demonstrated by externally invoking the exported activity and supplying the expected key.

**Status:** Demonstrated.

### Impact

- Exposure of a predefined key through application reverse engineering.
- Unauthorized access to the activity's intended functionality.
- Reliance on a client-side embedded secret for access control.

### Recommendation

- Avoid embedding security-sensitive secrets in APK resources.
- Do not rely on client-side checks as the sole authorization mechanism.
- Validate access to sensitive operations on a trusted backend.
- Restrict exported activities when external access is unnecessary.
- Validate incoming intents and URI parameters.

---

## 10. F-09 – SQL Injection

### Objective

Assess the SQL Injection challenge and demonstrate the effect of unsafe handling of user-controlled input in database queries.

### Methodology

The challenge was examined through static and dynamic analysis.

The testing process included:

1. Identifying the relevant database operation.
2. Reviewing SQL query construction.
3. Identifying user-controlled input.
4. Submitting controlled test input.
5. Observing the application's response.
6. Verifying the challenge behavior.

### Observation

The SQL Injection challenge was successfully exercised, demonstrating the impact of unsafe SQL input handling.

### Result

The SQL Injection challenge was successfully demonstrated.

**Status:** Demonstrated.

### Impact

Depending on the affected query and database permissions, SQL injection may allow:

- Unauthorized access to database records.
- Authentication bypass.
- Modification or deletion of database information.
- Exposure of sensitive application data.

### Recommendation

- Use parameterized queries and prepared statements.
- Avoid concatenating user input directly into SQL statements.
- Apply strict input validation.
- Follow the principle of least privilege for database access.
- Avoid exposing detailed database errors to users.

---

## 11. F-10 – Vulnerable WebView

### Objective

Evaluate the WebView challenge and demonstrate the security implications of insecure WebView behavior.

### Methodology

The WebView implementation was examined to understand its configuration and handling of external content.

The dynamic assessment included:

1. Identifying the WebView functionality.
2. Inspecting its runtime behavior.
3. Testing controlled navigation and content loading.
4. Observing how the application handles external content.
5. Verifying the challenge behavior.

### Observation

The Vulnerable WebView challenge was successfully demonstrated during dynamic testing.

### Result

**Status:** Demonstrated.

### Potential Impact

Depending on the specific weakness, insecure WebView configurations may result in:

- Execution of untrusted JavaScript.
- Exposure of sensitive application data.
- Abuse of exposed JavaScript interfaces.
- Unauthorized access to application functionality.
- Loading of malicious external content.

### Recommendation

- Disable JavaScript unless required.
- Avoid exposing sensitive JavaScript interfaces to untrusted content.
- Restrict navigation to trusted domains.
- Disable unnecessary file access.
- Avoid ignoring SSL certificate errors.
- Validate URLs before loading them into WebView.

---

## 12. F-11 – Smali Patching

### Objective

Investigate whether application behavior can be modified by changing its compiled Smali code.

### Methodology

The application APK was decoded using Apktool.

The testing process included:

1. Locating the relevant Smali class.
2. Inspecting the target method.
3. Identifying the relevant conditional logic.
4. Modifying the target Smali instructions.
5. Rebuilding the APK.
6. Signing the modified APK.
7. Installing the modified application.
8. Verifying the resulting behavior.

### Observation

The Smali Patching challenge was successfully demonstrated through modification of the application's compiled bytecode and verification of the resulting behavior.

### Result

**Status:** Demonstrated.

### Security Observation

Smali patching demonstrates that client-side application logic can be modified through reverse engineering and APK repackaging.

This is particularly relevant when applications rely exclusively on local checks for security-sensitive decisions.

### Recommendation

- Enforce sensitive authorization decisions on the backend.
- Avoid relying exclusively on client-side validation.
- Implement server-side integrity and authorization checks.
- Consider application integrity verification where appropriate.

---

## 13. F-12 – Native Library Analysis

### Objective

Analyze the native code included in the AllSafe application and demonstrate the Native Library Analysis challenge.

### Methodology

The assessment included:

1. Identifying native libraries included in the APK.
2. Extracting relevant `.so` files.
3. Inspecting native library strings and symbols.
4. Reviewing relevant native functions.
5. Examining JNI interactions.
6. Analyzing the challenge implementation.
7. Verifying the challenge behavior.

### Tools

- JADX
- Apktool
- Ghidra
- `strings`
- `readelf`
- ADB

### Observation

The Native Library Analysis challenge was successfully demonstrated through examination of the application's native implementation.

### Result

**Status:** Demonstrated.

### Security Considerations

Native libraries may introduce weaknesses such as:

- Hardcoded secrets.
- Insecure cryptographic implementations.
- Unsafe memory operations.
- Insufficient input validation.
- Improper JNI interaction.

### Recommendation

- Avoid storing sensitive secrets directly in native libraries.
- Use secure and maintained cryptographic implementations.
- Validate inputs passed through JNI.
- Apply secure memory-handling practices.
- Review native dependencies and exported functions.

---

## 14. Secure Flag Bypass

### Objective

Investigate whether Android's `FLAG_SECURE` window protection could be bypassed using Frida.

### Methodology

A Frida script was created to hook:

- `Window.addFlags(int)`
- `Window.setFlags(int, int)`
- Activity lifecycle methods.

The script attempted to remove the Android secure window flag:

```javascript
const SECURE = 0x2000;
```

### Observation

The initial Frida hook installation was attempted, but the application process terminated during instrumentation.

A subsequent spawn attempt resulted in a JNI-related error and process termination.

Successful removal of `FLAG_SECURE` was not demonstrated.

### Result

**Status:** Inconclusive – further investigation required.

### Recommendation

- Do not rely exclusively on client-side screenshot protection for sensitive information.
- Apply appropriate access controls to sensitive application data.
- Test security controls against runtime instrumentation.

---

## 15. Dynamic Analysis Summary

| ID | Test | Result | Status |
|---|---|---|---|
| F-01 | Insecure Logging | Sensitive test data observed in Logcat | Demonstrated |
| F-02 | Hardcoded Credentials | Predefined usernames and password hashes identified | Demonstrated |
| F-03 | Root Detection Bypass | RootBeer checks bypassed using Frida | Demonstrated |
| F-04 | Arbitrary Code Execution | External PoC plugin executed inside AllSafe process | Demonstrated |
| F-05 | Certificate Pinning Bypass | HTTPS request intercepted after APK modification | Demonstrated |
| F-07 | Insecure Broadcast Receiver | External broadcast triggered receiver and generated HTTP request | Demonstrated |
| F-08 | Deep Link Exploitation | Exported activity invoked using a crafted Deep Link | Demonstrated |
| F-09 | SQL Injection | SQL Injection challenge successfully demonstrated | Demonstrated |
| F-10 | Vulnerable WebView | WebView security challenge successfully demonstrated | Demonstrated |
| F-11 | Smali Patching | Application bytecode modified and behavior verified | Demonstrated |
| F-12 | Native Library Analysis | Native library challenge successfully demonstrated | Demonstrated |
| — | Secure Flag Bypass | Process terminated during instrumentation; bypass not confirmed | Inconclusive |

## 16. Conclusion

Dynamic analysis demonstrated multiple security weaknesses and weaknesses in client-side security controls within the AllSafe Android application.

The assessment covered sensitive information disclosure, hardcoded credentials, root detection bypass, insecure plugin loading, certificate pinning, exported broadcast receivers, Deep Link handling, SQL injection, WebView security, Smali patching, and native library analysis.

The most significant demonstrated behavior was the execution of external plugin code inside the AllSafe application process.

Additional testing demonstrated how exported Android components, embedded application data, and client-side security mechanisms can be examined and manipulated through reverse engineering and runtime testing.

The Secure Flag bypass test remains inconclusive and requires further investigation.

All testing was performed in a controlled lab environment using the AllSafe deliberately vulnerable Android application.
