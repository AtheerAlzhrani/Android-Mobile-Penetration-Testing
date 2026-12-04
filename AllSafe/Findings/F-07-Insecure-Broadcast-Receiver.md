# F-07 – Insecure Broadcast Receiver

## Overview

| Field | Details |
|---|---|
| Finding ID | F-07 |
| Vulnerability | Insecure Broadcast Receiver |
| Category | Android Component Security |
| Severity | Medium |
| Status | Successfully Demonstrated |
| Testing Type | Static and Dynamic Analysis |

## Vulnerability Description

An insecure Broadcast Receiver configuration or implementation can allow unauthorized applications to interact with application components by sending crafted broadcast intents.

Depending on its configuration and implementation, this may expose internal functionality or allow unintended application behavior.

## Technical Details

The assessment examined the application's Broadcast Receiver components, their manifest declarations, exported status, intent filters, and runtime behavior.

The vulnerability was successfully demonstrated by testing the receiver's interaction with broadcast intents.

## Testing Methodology

1. Inspected the AndroidManifest.xml file.
2. Identified registered Broadcast Receiver components.
3. Reviewed receiver export settings and intent filters.
4. Examined receiver implementation and expected input.
5. Tested broadcast interaction using ADB.
6. Observed and documented the application's response.

## Tools Used

- JADX
- Apktool
- ADB
- Mobexler
- Android

## Proof of Concept

Broadcast testing can be performed using:

```bash
adb -s 172.20.10.3:33645 shell am broadcast \
-a infosecadventures.allsafe.action.PROCESS_NOTE \
-n infosecadventures.allsafe/infosecadventures.allsafe.challenges.NoteReceiver \
--es server prod.allsafe.infosecadventures.io \
--es note ExternalBroadcastTest \
--es notification_message "External Broadcast Test"
```



**Observed Behavior:** Document the receiver's actual response and the unauthorized functionality demonstrated during testing.

## Evidence

<img width="1322" height="96" alt="Screenshot 2026-12-04 193603" src="https://github.com/user-attachments/assets/c05eba11-9893-448d-a135-f64306840b0f" />


## Security Impact

An improperly protected Broadcast Receiver may allow unauthorized applications to trigger internal application functionality.

Potential consequences include unauthorized actions, information disclosure, or unintended application state changes, depending on the receiver's implementation.

## Recommended Remediation

- Set `android:exported="false"` for receivers that do not require external access.
- Protect externally accessible receivers with appropriate permissions.
- Validate incoming broadcast actions and extras.
- Avoid exposing sensitive functionality through unprotected broadcasts.
- Restrict access to trusted application components.

## Assessment Result

**Successfully Demonstrated.**

The Broadcast Receiver security weakness was demonstrated during the Android application security assessment.
