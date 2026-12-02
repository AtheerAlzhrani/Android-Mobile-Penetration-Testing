\# F-03 – Root Detection Bypass Using Frida



| Field | Details |

|---|---|

| Finding ID | F-03 |

| Category | Runtime Instrumentation |

| Affected Component | RootBeer |

| Package | `infosecadventures.allsafe` |

| Status | Successfully demonstrated |

| Classification | Security Control Bypass |



\## Description



The application uses the RootBeer library to detect whether the Android environment is rooted.



During dynamic testing, Frida was used to override the RootBeer detection methods and force them to return `false`.



\## Methodology



The following methods were hooked:



\- `isRooted()`

\- `isRootedWithoutBusyBoxCheck()`

\- `isRootedWithBusyBoxCheck()`



The hooks returned `false` regardless of the actual root status.



\## Frida Script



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



\## Execution



```bash

frida -D <DEVICE\_SERIAL> -p <PID> -l rootbeer-bypass.js

```



\## Observation



Frida confirmed successful hook installation.



After opening the Root Detection challenge, AllSafe displayed:



```text

ROOT IS NOT DETECTED

```



\## Result



The application's RootBeer-based detection methods were successfully bypassed using runtime instrumentation.



\## Security Impact



This demonstrates that client-side root detection can be manipulated through runtime instrumentation.



Root detection should not be treated as a standalone security boundary.



\## Recommendation



\- Avoid relying exclusively on client-side root detection.

\- Implement defense-in-depth controls.

\- Protect sensitive server-side operations with independent authorization and risk checks.

\- Consider runtime integrity signals as supplementary controls rather than absolute guarantees.



\## Evidence Files



\- `Evidence/F-03-frida-rootbeer-hooks.png`

\- `Evidence/F-03-root-detection-bypassed.png`

