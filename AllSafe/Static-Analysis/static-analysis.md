\# AllSafe – Static Analysis



\## 1. Overview



Static analysis was performed on the AllSafe Android APK using JADX to decompile the application and inspect its source code, manifest, security configurations, and internal implementation.



\*\*Application Information\*\*



| Property | Value |

|---|---|

| Application | AllSafe |

| Package | `infosecadventures.allsafe` |

| Version | `1.5` |

| Analysis Tool | JADX |

| APK | `allsafe.apk` |



\## 2. AndroidManifest.xml Analysis



The AndroidManifest.xml file was reviewed to identify application configurations, permissions, and exported components.



\### Security-Relevant Configurations



| Configuration | Observed Value | Security Consideration |

|---|---|---|

| `android:debuggable` | `true` | Debugging is enabled. Investigate whether this exposes sensitive application functionality. |

| `android:allowBackup` | `true` | Application data may be eligible for backup, depending on Android version and backup rules. |

| `android:requestLegacyExternalStorage` | `true` | Legacy external storage behavior is requested. |

| `android:networkSecurityConfig` | Configured | Requires further inspection of the referenced XML configuration. |



\### Exported Components



The manifest contains the following exported components:



\- `ProxyActivity`

\- `DeepLinkTask`

\- `MainActivity`

\- `NoteReceiver`

\- `RecorderService`

\- `DataProvider`



Exported components can potentially be accessed by other applications. Their permissions, input validation, and behavior require further investigation.



\*\*Note:\*\* An exported component is not automatically vulnerable. Exploitability must be verified dynamically.



\## 3. Hardcoded Credentials



During inspection of the `populateDatabase()` method, predefined user records were identified.



The method creates a local SQLite database named `allsafe` and inserts multiple usernames with 32-character hexadecimal password hashes.



Example:



```java

db.execSQL(

&#x20;   "insert into user (username, password) " +

&#x20;   "values ('admin', '\[REDACTED]')"

);

```



\### Observations



\- Usernames are embedded directly in the application code.

\- Password hashes are hardcoded.

\- The first observed hash corresponds to the MD5 hash of `admin`.

\- The application uses a local SQLite database.



\### Security Considerations



Hardcoded authentication data can expose application information and may enable unauthorized access if the records are used in an authentication mechanism.



Further investigation is required to establish how these records are used and whether they provide access to protected functionality.



\## 4. Weak Cryptography



The `WeakCryptography` class was identified during source code inspection.



The following implementations were observed:



| Implementation | Observation |

|---|---|

| AES | Uses `AES/ECB/PKCS5PADDING` |

| Encryption key | Static key embedded in application code |

| Hashing | MD5 implementation |

| Random generation | Uses `java.util.Random` |



\### Security Considerations



\- AES ECB mode does not provide semantic security for repeated plaintext blocks.

\- A hardcoded encryption key can be extracted through reverse engineering.

\- MD5 is unsuitable for password storage.

\- `java.util.Random` is not appropriate for security-sensitive random values.



Further analysis is required to trace the use of these methods and determine their practical impact.



\## 5. Arbitrary Code Execution – Plugin Loading



\### Vulnerable Class



`infosecadventures.allsafe.ArbitraryCodeExecution`



The `invokePlugins()` method enumerates installed packages and attempts to load a plugin class from packages whose names start with:



```java

"infosecadventures.allsafe"

```



The relevant implementation:



```java

Context packageContext =

&#x20;   createPackageContext(packageName, 3);



packageContext.getClassLoader()

&#x20;   .loadClass("infosecadventures.allsafe.plugin.Loader")

&#x20;   .getMethod("loadPlugin", new Class\[0])

&#x20;   .invoke(null, new Object\[0]);

```



\### Security Observations



1\. Installed packages are enumerated.

2\. Package names are checked using a prefix comparison.

3\. A package context is created.

4\. The application class loader loads the plugin class.

5\. Reflection invokes the `loadPlugin()` method.

6\. No plugin signing-certificate verification is visible in this method.



\### Potential Impact



An untrusted application with a matching package-name prefix may be treated as a trusted plugin source.



This creates a potential arbitrary code execution vulnerability within the AllSafe application process.



The behavior was subsequently validated using a separate Proof of Concept application during dynamic analysis.



\## 6. External APK Loading



The `invokeUpdate()` method also contains a separate dynamic code-loading mechanism.



It checks for:



```text

/sdcard/Download/allsafe\_updater.apk

```



If the file exists, the application uses `DexClassLoader` to load:



```text

infosecadventures.allsafe.updater.VersionCheck

```



\### Security Considerations



Loading executable code from shared external storage without appropriate integrity and authenticity verification can expose the application to code tampering.



This is a separate investigation

