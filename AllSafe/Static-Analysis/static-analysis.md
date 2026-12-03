# AllSafe – Static Analysis

## 1. Overview

Static analysis was performed on the AllSafe Android APK using JADX to decompile the application and inspect its source code, manifest, security configurations, and internal implementation.

**Application Information**

| Property | Value |
|---|---|
| Application | AllSafe |
| Package | `infosecadventures.allsafe` |
| Version | `1.5` |
| Analysis Tool | JADX |
| APK | `allsafe.apk` |

## 2. AndroidManifest.xml Analysis

The AndroidManifest.xml file was reviewed to identify application configurations, permissions, and exported components.

### Security-Relevant Configurations

| Configuration | Observed Value | Security Consideration |
|---|---|---|
| `android:debuggable` | `true` | Debugging is enabled, potentially exposing debugging functionality. |
| `android:allowBackup` | `true` | Application data may be eligible for backup, depending on Android version and backup rules. |
| `android:requestLegacyExternalStorage` | `true` | Legacy external storage behavior is requested. |
| `android:networkSecurityConfig` | Configured | Requires inspection of the referenced XML configuration. |

### Exported Components

The manifest contains the following exported components:

- `ProxyActivity`
- `DeepLinkTask`
- `MainActivity`
- `NoteReceiver`
- `RecorderService`
- `DataProvider`

Exported components can potentially be accessed by other applications. Their permissions, input validation, and behavior require further investigation.

**Note:** An exported component is not automatically vulnerable. Exploitability must be verified dynamically.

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
- The first observed hash corresponds to the MD5 hash of `admin`.
- The application uses a local SQLite database.

### Security Considerations

Hardcoded authentication data can expose application information and may enable unauthorized access if the records are used in an authentication mechanism.

Further investigation is required to establish how these records are used and whether they provide access to protected functionality.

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

- AES ECB mode does not
