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
<img width="1725" height="3647" alt="image" src="https://github.com/user-attachments/assets/5fbeb40d-7abf-4626-9413-f0a8cd07eace" />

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

