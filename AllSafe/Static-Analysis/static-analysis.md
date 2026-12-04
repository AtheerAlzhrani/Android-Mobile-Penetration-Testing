# AllSafe – Static Analysis

## 1. Overview

Static analysis was performed on the AllSafe Android APK using JADX and Apktool to inspect the application's decompiled source code, Android manifest, resources, security configurations, Smali code, and internal implementation.

The assessment focused on identifying insecure coding practices, exposed application components, hardcoded data, cryptographic weaknesses, and potential attack surfaces.

### Application Information

| Property | Value |
|---|---|
| Application | AllSafe |
| Package | `infosecadventures.allsafe` |
| Version | `1.5` |
| Version Code | `5` |
| Target SDK | `35` |
| Analysis Tools | JADX, Apktool |
| APK | `allsafe.apk` |

## 2. AndroidManifest.xml Analysis

The AndroidManifest.xml file was reviewed to identify application configurations, permissions, intent filters, and exported components.

### Security-Relevant Configurations

| Configuration | Observed Value | Security Consideration |
|---|---|---|
| `android:debuggable` | `true` | Debugging is enabled, potentially exposing debugging functionality. |
| `android:allowBackup` | `true` | Application data may be eligible for backup, depending on Android version and backup rules. |
| `android:requestLegacyExternalStorage` | `true` | Legacy external storage behavior is requested. |
| `android:networkSecurityConfig` | Configured | Requires inspection of the referenced XML configuration. |
| `android:targetSdkVersion` | `35` | Application targets Android API level 35. |

### Exported Components

The manifest contains the following exported components:

- `ProxyActivity`
- `DeepLinkTask`
- `MainActivity`
- `NoteReceiver`
- `RecorderService`
- `DataProvider`

Exported components can potentially be accessed by other applications, depending on their component type, permissions, intent filters, and access controls.

### Deep Link Configuration

The `DeepLinkTask` activity is explicitly exported and contains intent filters for:

- Custom URI scheme: `allsafe`
- Host: `infosecadventures`
- Path prefix: `/congrats`
- HTTPS scheme.

The activity retrieves the incoming URI and extracts a query parameter named `key`.

The supplied value is compared against a predefined value stored in the application's string resources.

### Broadcast Receiver Configuration

The `NoteReceiver` component is exported and registers the following broadcast action:

```text
infosecadventures.allsafe.action.PROCESS_NOTE
```

The receiver processes externally supplied broadcast extras, making its input handling and sender validation important areas of security assessment.

**Note:** An exported component is not automatically vulnerable. Its security depends on the implementation and access controls.

## 3. Hardcoded Credentials

During inspection of the `populateDatabase()` method, predefined user records were identified.

The method creates a local SQLite database named `allsafe` and inserts multiple usernames with 32-character hexadecimal password hashes.

Example:

```java
db.execSQL(
    "insert into user (username, password) " +
    "values ('admin', '[REDACTED]')"
);
```

### Observations

- Usernames are embedded directly in the application code.
- Password hashes are hardcoded.
- The identified admin hash corresponds to the MD5 hash of `admin`.
- The application uses a local SQLite database.

### Security Considerations

Hardcoded authentication data can expose application information and may enable unauthorized access if the records are used in an authentication mechanism.

The security impact depends on how these records are used and whether they provide access to protected functionality.

## 4. Weak Cryptography

The `WeakCryptography` class was identified during source code inspection.

The following implementations were observed:

| Implementation | Observation |
|---|---|
| AES | Uses `AES/ECB/PKCS5PADDING` |
| Encryption key | Static key embedded in application code |
| Hashing | MD5 implementation |
| Random generation | Uses `java.util.Random` |

### Security Considerations

- AES ECB mode does not provide semantic security because identical plaintext blocks produce identical ciphertext blocks.
- A static encryption key embedded in the APK can be extracted through reverse engineering.
- MD5 is not suitable for secure password hashing.
- `java.util.Random` is not appropriate for generating security-sensitive random values.

These implementations may expose sensitive information or weaken the application's cryptographic protections.

## 5. Sensitive Information Disclosure Through Logcat

Source code inspection identified logging statements that record user-provided sensitive information.

The application uses Android logging functionality, including:

```java
Log.d("ALLSAFE", ...);
```

### Observations

- User-entered secret information is written to Logcat.
- Application debug messages expose internal execution details.
- Sensitive values may remain accessible through device logging mechanisms.

### Security Considerations

Sensitive information should not be written to application logs because logs may be accessible to debugging tools, privileged applications, or users with elevated device privileges.

## 6. Insecure Plugin Loading

The `ArbitraryCodeExecution` implementation contains a method named:

```java
invokePlugins()
```

### Observations

The method:

1. Retrieves installed application packages.
2. Searches for package names beginning with `infosecadventures.allsafe`.
3. Creates a package context for matching applications.
4. Attempts to load the class:

```text
infosecadventures.allsafe.plugin.Loader
```

5. Invokes the static `loadPlugin()` method.

The inspected implementation does not show an apparent plugin signature or integrity verification mechanism.

### Security Considerations

Loading executable code from other installed packages without sufficient trust and integrity validation can expose the application to unauthorized code execution.

## 7. Deep Link Implementation

The `DeepLinkTask` class processes incoming Android intents.

### Observed Implementation

The activity retrieves the incoming intent:

```java
Intent intent = getIntent();
Uri data = intent.getData();
```

It then extracts the `key` query parameter:

```java
data.getQueryParameter("key");
```

The extracted value is compared with a predefined string resource.

The expected key is stored in:

```text
res/values/strings.xml
```

### Security Considerations

- The key is embedded in the application resources.
- The exported activity accepts externally supplied intents.
- The application relies on a client-side comparison.
- Reverse engineering can reveal the predefined key.

This implementation demonstrates why embedded secrets should not be used as authorization controls.

## 8. Insecure Broadcast Receiver

The `NoteReceiver` implementation processes incoming broadcasts.

### Observed Behavior

The receiver:

- Reads the `server` extra.
- Reads the `note` extra.
- Reads the `notification_message` extra.
- Constructs an HTTP request to `/api/v1/note/add`.
- Includes a predefined authentication token in the request.
- Logs the generated request URL.
- Sends the request using OkHttp.
- Creates a notification using the supplied message.

### Security Considerations

The externally accessible receiver processes attacker-controlled input and constructs a network request without an apparent sender verification mechanism in the inspected implementation.

Potential security concerns include:

- Unauthorized triggering of application functionality.
- Manipulation of request parameters.
- Exposure of authentication tokens.
- Unintended network requests.

## 9. Certificate Pinning Configuration

The application contains an OkHttp `CertificatePinner` configuration.

### Observations

- Certificate pinning is implemented using OkHttp.
- A pinning configuration references `httpbin.io`.
- The application performs an HTTPS request to `https://httpbin.io/json`.

### Security Considerations

Certificate pinning is intended to restrict trusted server certificates and reduce the risk of interception.

Its effectiveness depends on correct implementation and resistance to runtime manipulation.

The dynamic assessment separately examined the application's HTTPS interception behavior and certificate pinning controls.

## 10. Root Detection

The application uses the RootBeer library.

### Observations

The inspected implementation references RootBeer root-detection functionality, including methods such as:

- `isRooted()`
- `isRootedWithoutBusyBoxCheck()`
- `isRootedWithBusyBoxCheck()`

### Security Considerations

Root detection is a security control that attempts to identify rooted environments.

However, client-side root-detection checks can potentially be bypassed through runtime instrumentation or application modification.

Root detection should not be treated as a standalone security boundary.

## 11. SQL Injection

The application contains a dedicated SQL Injection challenge.

Static analysis focused on identifying database operations, SQL query construction, and user-controlled input handling.

### Areas Reviewed

- SQLite database interactions.
- SQL query construction.
- Input handling.
- Use of raw SQL statements.
- Query parameterization and validation.

### Security Considerations

Unsafe SQL query construction can allow user-controlled input to alter database query behavior.

Parameterized queries and prepared statements should be used to prevent SQL injection.

## 12. WebView Security

The application contains a dedicated WebView security challenge.

The WebView implementation was included in the static analysis to examine its configuration and handling of external content.

### Areas Reviewed

- JavaScript execution settings.
- JavaScript interface exposure.
- File access configuration.
- URL loading behavior.
- Navigation validation.
- SSL error handling.

### Security Considerations

Insecure WebView configurations can expose applications to malicious content, unauthorized JavaScript execution, or unintended access to application functionality.

WebView components should restrict untrusted content and disable unnecessary capabilities.

## 13. Smali Code Analysis

Smali code was inspected using the Apktool-decoded application directory.

### Areas Reviewed

- Application class and method implementations.
- Conditional branches.
- Validation logic.
- Security-related checks.
- Challenge-specific execution paths.

### Security Considerations

Smali inspection provides visibility into the application's compiled Dalvik bytecode and can reveal implementation details that may not be immediately apparent during higher-level source analysis.

Client-side logic can potentially be modified through APK reverse engineering and repackaging.

## 14. Native Library Analysis

Native library analysis was included to investigate application functionality implemented outside the Java/Kotlin layer.

### Areas Reviewed

- Native library files (`.so`).
- Library architecture.
- Exported symbols.
- Readable strings.
- JNI interactions.
- Native challenge implementation.

### Security Considerations

Native libraries may contain hardcoded secrets, insecure cryptographic implementations, unsafe memory operations, or insufficient input validation.

Native code should be reviewed independently from the application's Java/Kotlin implementation.

## 15. Summary of Static Analysis

The static analysis identified multiple security-relevant implementation patterns and attack surfaces.

| ID | Area | Observation |
|---|---|---|
| F-01 | Insecure Logging | Sensitive user-entered information is logged. |
| F-02 | Hardcoded Credentials | Predefined usernames and password hashes are embedded in the application. |
| F-03 | Root Detection | RootBeer-based root-detection checks are implemented. |
| F-04 | Plugin Loading | Dynamic plugin loading is performed without apparent integrity verification. |
| F-05 | Certificate Pinning | OkHttp CertificatePinner configuration is present. |
| F-07 | Broadcast Receiver | An exported receiver processes externally supplied data. |
| F-08 | Deep Links | An exported activity uses a predefined key stored in application resources. |
| F-09 | SQL Injection | Dedicated database challenge and SQL query handling identified. |
| F-10 | WebView | Dedicated WebView security challenge identified. |
| F-11 | Smali Patching | Application bytecode and challenge logic inspected. |
| F-12 | Native Library | Native code and JNI-related implementation included in the assessment. |

## 16. Conclusion

The static analysis provided an overview of the AllSafe application's internal implementation, security configurations, exposed components, and potential attack surfaces.

The identified areas were used to guide subsequent dynamic testing, reverse engineering, runtime instrumentation, and controlled exploitation exercises.

Static analysis findings were evaluated alongside dynamic testing results to understand application behavior and validate the security challenges.

The assessment demonstrates the importance of combining static and dynamic analysis when evaluating Android application security.
