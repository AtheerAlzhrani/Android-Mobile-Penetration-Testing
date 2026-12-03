\# F-05 – Certificate Pinning Bypass



\## Overview



The AllSafe application implements certificate pinning using the OkHttp library. The objective was to bypass the certificate validation restrictions and intercept HTTPS traffic using Burp Suite.



\## Tools Used



\- Frida

\- JADX

\- Apktool

\- Burp Suite

\- ADB

\- zipalign

\- apksigner



\## Methodology



\### 1. Static Analysis



Identified OkHttp CertificatePinner configuration in the application.



\- Host: `httpbin.io`

\- Endpoint: `https://httpbin.io/json`



\### 2. Frida Investigation



Prepared a Frida hook targeting:



`okhttp3.CertificatePinner.check$okhttp()`



The hook installation was confirmed, but its execution was not independently verified.



\### 3. Network Security Configuration



The initial interception attempt was unsuccessful because the application did not trust user-installed CA certificates by default.



Decoded the APK using Apktool and modified `network\_security\_config.xml` to trust user-installed certificates in debug builds:



```xml

<debug-overrides>

&#x20;   <trust-anchors>

&#x20;       <certificates src="user"/>

&#x20;   </trust-anchors>

</debug-overrides>

```



\### 4. Rebuild and Signing



\- Rebuilt the modified APK using Apktool.

\- Aligned the APK using zipalign.

\- Signed the APK using apksigner.

\- Verified V1, V2 and V3 signatures.

\- Reinstalled the modified APK.



\### 5. Traffic Interception



Launched AllSafe and triggered the Certificate Pinning challenge.



Successfully intercepted the HTTPS request in Burp Suite.



\## Evidence



Intercepted request:



```http

GET /json HTTP/1.1

Host: httpbin.io

User-Agent: okhttp/4.9.0

Connection: keep-alive

```



\## Result



\*\*Status: Passed\*\*



Successfully intercepted the AllSafe HTTPS request through Burp Suite after modifying the application's debug network security configuration and rebuilding, signing and reinstalling the APK.



Note: The individual contribution of the Frida hook was not independently verified.



\## Security Recommendations



\- Protect certificate pinning against runtime instrumentation.

\- Avoid relying exclusively on client-side security controls.

\- Restrict user-installed CA trust in production builds.

\- Keep debug-only trust overrides out of production releases.

\- Implement appropriate server-side security controls.

