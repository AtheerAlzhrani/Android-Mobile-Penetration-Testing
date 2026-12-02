\# AllSafe – Dynamic Analysis



\## 1. Overview



Dynamic analysis was performed by executing the AllSafe Android application in a controlled testing environment and observing its runtime behavior.



The assessment focused on sensitive logging, root detection, runtime instrumentation, arbitrary code execution, and network security.



\## 2. Testing Environment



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



\---



\## 3. Insecure Logging



\### Objective



Determine whether sensitive information entered into the application is exposed through Android system logs.



\### Methodology



First, retrieve the application process ID:



```bash

adb shell pidof infosecadventures.allsafe

```



Monitor logs associated with the application process:



```bash

adb shell "logcat --pid=<PID> | grep -i secret"

```



A test value was entered into the application's field labelled `secret`.



\### Observation



Logcat displayed an entry similar to:



```text

D ALLSAFE: User entered secret: \[REDACTED]

```



\### Result



The application logged user-provided secret data without appropriate protection.



\*\*Status:\*\* Verified.



\### Impact



Sensitive values written to application logs may be exposed to debugging tools, privileged applications, or other log-access mechanisms, depending on the Android environment.



\### Recommendation



\- Remove sensitive data from production logs.

\- Never log passwords, authentication tokens, or secrets.

\- Use safe logging practices.

\- Disable unnecessary debug logging in release builds.



\---



\## 4. Root Detection Bypass



\### Objective



Use Frida to bypass the application's RootBeer-based root detection mechanism.



\### Static Analysis



The application uses:



```java

com.scottyab.rootbeer.RootBeer

```



The `isRooted()` method invokes multiple root detection checks.



\### Methodology



A Frida script was created to override the RootBeer detection methods.



\*\*Script: `rootbeer-bypass.js`\*\*



```javascript

Java.perform(function () {

&#x20;   const RootBeer = Java.use("com.scottyab.rootbeer.RootBeer");



&#x20;   RootBeer.isRooted.implementation = function () {

&#x20;       console.log("\[+] isRooted() called - returning false");

&#x20;       return false;

&#x20;   };



&#x20;   RootBeer.isRootedWithoutBusyBoxCheck.implementation = function () {

&#x20;       console.log("\[+] isRootedWithoutBusyBoxCheck() called - returning false");

&#x20;       return false;

&#x20;   };



&#x20;   RootBeer.isRootedWithBusyBoxCheck.implementation = function () {

&#x20;       console.log("\[+] isRootedWithBusyBoxCheck() called - returning false");

&#x20;       return false;

&#x20;   };



&#x20;   console.log("\[+] RootBeer hooks installed successfully");

});

```



Attach Frida to the running application:



```bash

frida -D <DEVICE\_SERIAL> -p <PID> -l rootbeer-bypass.js

```



\### Observation



Frida confirmed that the hooks were installed successfully.



After opening the Root Detection challenge, the application displayed:



```text

ROOT IS NOT DETECTED

```



\### Result



The RootBeer detection methods were successfully bypassed through runtime instrumentation.



\*\*Status:\*\* Verified.



\---



\## 5. Arbitrary Code Execution – Plugin Loading



\### Objective



Investigate whether an external application could provide a plugin that gets executed by AllSafe.



\### Static Analysis



The `ArbitraryCodeExecution` class contains an `invokePlugins()` method that:



1\. Enumerates installed packages.

2\. Checks package names using the prefix `infosecadventures.allsafe`.

3\. Creates a package context.

4\. Loads `infosecadventures.allsafe.plugin.Loader`.

5\. Invokes its `loadPlugin()` method through reflection.



\### Proof of Concept



A separate Android PoC application was created with the package name:



```text

infosecadventures.allsafe.poc

```



The PoC included the following class:



```java

package infosecadventures.allsafe.plugin;



import android.util.Log;



public class Loader {



&#x20;   public static void loadPlugin() {

&#x20;       Log.i("AllSafePoC", "Plugin code executed successfully!");

&#x20;   }

}

```



The application was built, signed, and installed alongside AllSafe.



\### Execution



Restart AllSafe:



```bash

adb shell am force-stop infosecadventures.allsafe

adb shell monkey -p infosecadventures.allsafe 1

```



Monitor the PoC log:



```bash

adb logcat | grep AllSafePoC

```



\### Observation



Logcat displayed:



```text

I AllSafePoC: Plugin code executed successfully!

```



\### Result



The external PoC plugin method was successfully invoked through AllSafe's plugin-loading mechanism.



\*\*Status:\*\* Verified.



\### Impact



An application with a matching package-name prefix can provide code that AllSafe loads and executes within its own application process.



This demonstrates arbitrary code execution in the AllSafe process, not root-level or device-wide compromise.



\### Recommendation



\- Do not trust packages based only on their names.

\- Verify plugin signing certificates and integrity.

\- Use a strict trusted-plugin allowlist.

\- Avoid loading executable code from untrusted applications.



\---



\## 6. Secure Flag Bypass



\### Objective



Investigate whether the Android `FLAG\_SECURE` window protection could be bypassed using Frida.



\### Methodology



A Frida script was created to hook:



\- `Window.addFlags(int)`

\- `Window.setFlags(int, int)`



The script attempted to remove the Android secure window flag:



```javascript

const SECURE = 0x2000;

```



\### Observation



The Frida hooks were installed successfully, but no matching flag operations were observed when opening the challenge.



Screenshots remained protected.



\### Result

