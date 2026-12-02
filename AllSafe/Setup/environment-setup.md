# Environment Setup

## 1. Testing Environment

The AllSafe Android application was tested using a Windows host machine and Mobexler virtual machine.

| Component | Configuration |
|---|---|
| Host OS | Windows |
| Virtualization | VirtualBox |
| Testing Environment | Mobexler |
| Target Platform | Android |
| Application | AllSafe |
| Package Name | `infosecadventures.allsafe` |
| APK | `allsafe.apk` |

## 2. Tools Used

| Tool | Purpose |
|---|---|
| ADB | Android device communication and application management |
| JADX | APK decompilation and source code inspection |
| APKTool | APK resource and Smali analysis |
| Frida | Runtime instrumentation and method hooking |
| Logcat | Android application log monitoring |
| Burp Suite | HTTP/HTTPS traffic interception |
| Java / Android SDK | Building and signing the Proof of Concept application |

## 3. Verify ADB Connection

List connected Android devices:

```bash
adb devices
```

For wireless ADB:

```bash
adb connect <ANDROID_DEVICE_IP>:<PORT>
```

Verify the connection:

```bash
adb devices
```

Check the installed AllSafe package:

```bash
adb shell pm list packages | grep infosecadventures.allsafe
```

## 4. Application Information

| Property | Value |
|---|---|
| Package Name | `infosecadventures.allsafe` |
| Version | `1.5` |
| Minimum SDK | `23` |
| Target SDK | `35` |

## 5. Frida Verification

Check the installed Frida version:

```bash
frida --version
```

List running application processes:

```bash
frida-ps -D <ANDROID_DEVICE_IP>:<PORT>
```

## 6. Important Notes

- Testing was conducted in a controlled environment.
- A rooted Android device was used for dynamic analysis.
- Frida was used to inspect and modify application behavior at runtime.
- Burp Suite was used for network traffic analysis.
- Device-specific identifiers and sensitive test values are excluded from this documentation.
