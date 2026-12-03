# F-05 – Certificate Pinning Bypass

## Overview

The AllSafe application implements certificate pinning using the OkHttp library. The objective was to bypass the certificate validation restrictions and intercept HTTPS traffic using Burp Suite.

## Tools Used

- Frida
- JADX
- Apktool
- Burp Suite
- ADB
- zipalign
- apksigner

## Methodology

### 1. Static Analysis

Identified OkHttp CertificatePinner configuration in the application.

- Host: `httpbin.io`
- Endpoint: `https://httpbin.io/json`

### 2. Frida Investigation

Prepared a Frida hook targeting:

`okhttp3.CertificatePinner.check$okhttp()`

The hook installation was confirmed, but its execution was not independently verified.

### 3. Network Security Configuration

The initial interception attempt was unsuccessful because the application did not trust user-installed CA certificates by default.

Decoded the APK using Apktool and modified `network_security_config.xml` to trust user-installed certificates in debug builds:

```xml
<debug-overrides>
    <trust-anchors>
        <certificates src="user"/>
    </trust-anchors>
</debug-overrides>
```

### 4. Rebuild and Signing

- Rebuilt the modified APK using Apktool.
- Aligned the APK using zipalign.
- Signed the APK using apksigner.
- Verified V1, V2 and V3 signatures.
- Reinstalled the modified APK.

### 5. Traffic Interception

Launched AllSafe and triggered the Certificate Pinning challenge.

Successfully intercepted the HTTPS request in Burp Suite.

## Evidence

Intercepted request:

```http
GET /json HTTP/1.1
Host: httpbin.io
User-Agent: okhttp/4.9.0
Connection: keep-alive
```
<img width="922" height="487" alt="image" src="https://github.com/user-attachments/assets/060a4f01-5d3a-41f4-99f7-bb5c7a08d4f4" />
<img width="1524" height="3098" alt="IMG_8526" src="https://github.com/user-attachments/assets/dc4d8d03-bb01-4e92-ae3f-7da7710c557d" />

 
## Result

**Status: Passed**

Successfully intercepted the AllSafe HTTPS request through Burp Suite after modifying the application's debug network security configuration and rebuilding, signing and reinstalling the APK.



## Security Recommendations

- Protect certificate pinning against runtime instrumentation.
- Avoid relying exclusively on client-side security controls.
- Restrict user-installed CA trust in production builds.
- Keep debug-only trust overrides out of production releases.
- Implement appropriate server-side security controls.
