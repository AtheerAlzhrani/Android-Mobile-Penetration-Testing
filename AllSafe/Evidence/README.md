# AllSafe – Evidence

This directory contains screenshots and supporting evidence collected during the static and dynamic security assessment of the AllSafe Android application.

## Evidence Index

### F-01 – Insecure Logging
<img width="945" height="132" alt="Screenshot 2026-12-02 080700" src="https://github.com/user-attachments/assets/2b7bb6bb-1e27-4ffa-bc3a-70748a504c12" />

| Evidence | Description |
|---|---|
| `F-01-logcat-sensitive-data.png` | Logcat output showing user-entered secret data. |

### F-02 – Hardcoded Credentials
<img width="1033" height="185" alt="Screenshot 2026-12-02 090731" src="https://github.com/user-attachments/assets/0aff9cd1-a7b7-4710-8ea4-f2d34ae02d68" />

| Evidence | Description |
|---|---|
| `F-02-hardcoded-password-hashes.png` | JADX source code showing predefined usernames and password hashes. |

### F-03 – Root Detection Bypass
<img width="743" height="278" alt="Screenshot 2026-12-02 103647" src="https://github.com/user-attachments/assets/67a5c7af-e70c-4086-9ab3-e47534eeb857" />
<img width="1177" height="175" alt="image" src="https://github.com/user-attachments/assets/87042a0a-a54c-4abf-9a38-4aa091ee6381" />


| Evidence | Description |
|---|---|
| `F-03-frida-rootbeer-hooks.png` | Frida console showing successful RootBeer hooks. |
| `F-03-root-detection-bypassed.png` | AllSafe challenge displaying that root was not detected. |

### F-04 – Arbitrary Code Execution

<img width="806" height="47" alt="Screenshot 2026-12-02 105719" src="https://github.com/user-attachments/assets/899584f9-b5c7-46d2-9b25-c90a69c2684f" />
<img width="1407" height="240" alt="Screenshot 2026-12-02 110257" src="https://github.com/user-attachments/assets/7f3d9037-d862-4918-83a8-036bf045a252" />


| Evidence | Description |
|---|---|
| `F-04-plugin-loading-code.png` | JADX source code showing the plugin-loading mechanism. |
| `F-04-poc-execution-logcat.png` | Logcat output confirming successful PoC execution. |

### F-05 – Certificate Pinning Bypass

| Evidence | Description |
|---|---|
| `F-05-burp-https-interception.png` | Burp Suite capture showing the intercepted HTTPS request to `httpbin.io` after modifying the app's network security configuration. |
<img width="922" height="488" alt="Screenshot 2026-12-03 143433" src="https://github.com/user-attachments/assets/e06b7221-709c-4a8f-ba88-368121746f99" />


### F-07 – Insecure Broadcast Receiver

| Evidence | Description |
|---|---|
| `F-07-external-broadcast-command.png` | ADB command used to send an external broadcast to the receiver. |
| `F-07-broadcast-request-burp.png` | Burp Suite capture showing the HTTP request triggered by the external broadcast. |
| `F-07-broadcast-logcat.png` | Logcat output showing the constructed request URL. |
| `F-07-broadcast-success.png` | AllSafe challenge displaying the success message after triggering the exported broadcast receiver. |

<img width="1527" height="165" alt="Screenshot 2026-12-04 194549" src="https://github.com/user-attachments/assets/a0cea3f9-54ca-4969-b2af-b2fb1e459a51" />
<img width="1322" height="96" alt="Screenshot 2026-12-04 193603" src="https://github.com/user-attachments/assets/4d1bb310-a089-4ca2-abb6-1931c87ee4ca" />
<img width="866" height="103" alt="Screenshot 2026-12-04 194446" src="https://github.com/user-attachments/assets/20897f72-2f8c-4af2-9600-8bf84a643a67" />
<img width="426" height="856" alt="Screenshot 2026-12-04 200850" src="https://github.com/user-attachments/assets/8572b7c8-dbbb-442c-805d-8086cc82c2be" />


### F-08 – Deep Link Exploitation

| Evidence | Description |
|---|---|
| `F-08-hardcoded-deeplink-key.png` | Decompiled resources showing the hardcoded Deep Link key. |
| `F-08-deeplink-exploitation.png` | ADB command demonstrating external invocation of the Deep Link activity. |
| `F-08-deeplink-success.png` | AllSafe challenge displaying the success message after providing the correct key. |

<img width="1296" height="316" alt="Screenshot 2026-12-04 201040" src="https://github.com/user-attachments/assets/8faeb22b-1c7d-41e8-ad1c-97124931210b" />
<img width="382" height="852" alt="Screenshot 2026-12-04 204107hhhhh" src="https://github.com/user-attachments/assets/1a2fddcc-600e-49a9-98b1-72ea9f58dca6" />

### F-09 – SQL Injection

| Evidence | Description |
|---|---|
| `F-09-sql-injection-result.png` | Application output demonstrating the test result. |

<img width="395" height="838" alt="Screenshot 2026-12-04 201856" src="https://github.com/user-attachments/assets/e34bc10b-1117-4d28-b4ce-3523a4e09180" />


### F-10 – Vulnerable WebView

| Evidence | Description |
|---|---|
| `F-10-webview-result.png` | Application output confirming the test result. |
<img width="403" height="812" alt="Screenshot 2026-12-04 202447" src="https://github.com/user-attachments/assets/8ab4d1ac-1b10-43e3-ad20-65070ff72459" />


### F-11 – Smali Patching

| Evidence | Description |
|---|---|
| `F-11-patched-app-result.png` | Application output after installing the patched APK. |

<img width="382" height="852" alt="Screenshot 2026-12-04 204107" src="https://github.com/user-attachments/assets/05a56aa4-be1e-4726-ab19-546296cbbd40" />


### F-12 – Native Library Analysis

| Evidence | Description |
|---|---|

| `F-12-native-challenge-result.png` | Evidence of the native library challenge result. |

<img width="382" height="852" alt="Screenshot 2026-12-04 204107" src="https://github.com/user-attachments/assets/58f130d6-6fec-44b4-84b7-e1a8ddec7fd5" />

