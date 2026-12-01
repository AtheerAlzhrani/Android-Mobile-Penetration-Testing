# Dynamic Analysis

## 1. Overview

Dynamic analysis was performed on the Damn Vulnerable Bank (DVBA) Android application to examine runtime behavior, network communication, API security, exported activities, and WebView functionality.

**Application:** Damn Vulnerable Bank  
**Package:** `com.app.damnvulnerablebank`  
**Testing Device:** Rooted Android device  
**Testing Environment:** Mobexler  
**Tools:** Burp Suite, ADB, Frida, Objection


## 2. Network Traffic Analysis

Burp Suite was used to intercept and inspect application network traffic.

Testing activities included:

- Capturing HTTP and HTTPS requests.
- Identifying API endpoints and request parameters.
- Inspecting server responses and HTTP status codes.
- Reviewing authentication headers and JWT usage.
- Examining application-server communication.

An observation was made that some API responses returned HTTP 200 while the JSON response contained an application-level error status.

## 3. API Security Testing

Selected API functionality was examined during dynamic testing.

Testing covered:

- User authentication.
- Profile information retrieval.
- Password-related requests.
- Beneficiary management.
- JWT inspection.
- API request and response handling.

Beneficiary management was also tested by submitting multiple accounts. No enforced maximum limit was observed during testing.

Further validation against application business requirements would be necessary before classifying this behavior as a vulnerability.

## 4. Custom Encryption Analysis

A custom encoding and obfuscation implementation was identified during application testing.

The implementation uses:

- Base64 encoding.
- Repeating-key XOR.
- A hardcoded key embedded within the application.

A Python script was developed to reproduce the encoding and decoding process and generate test payloads.

**Security Observation:**

The implementation provides obfuscation rather than secure encryption. A hardcoded XOR key can be extracted through application reverse engineering, making the mechanism unsuitable for protecting sensitive information.

## 5. WebView and Deep Link Testing

### Affected Component

`com.app.damnvulnerablebank.CurrencyRates`

### Static Analysis Observations

The activity:

- Registers HTTP and HTTPS deep links for `xe.com`.
- Enables JavaScript in the WebView.
- Extracts a URL from the incoming intent.
- Passes the extracted URL directly to `WebView.loadUrl()`.

No URL validation or domain allowlisting was identified in the inspected source code.

### Dynamic Testing

The activity was launched externally using Android VIEW intents.

The following URLs were tested:

| Test URL | Result |
|---|---|
| `https://example.com` | Successfully loaded |
| `http://example.com` | Successfully loaded |
| `https://example.org` | Successfully loaded |

All three external URLs were successfully loaded inside the application's WebView.

### Security Observation

**Unvalidated Deep Link URL Loading in WebView**

The activity accepts externally supplied URLs without apparent domain restrictions. This allows external websites to be displayed within the application's WebView.

The full security impact, including potential access to sensitive native functionality, was not established.

**Recommendation:**

- Validate incoming URLs against an explicit allowlist.
- Restrict navigation to trusted HTTPS destinations.
- Disable JavaScript when it is not required.
- Avoid exposing unnecessary native functionality to WebView content.

## 6. Exported Activities Testing

### 6.1 Overview

The AndroidManifest.xml identified two activities explicitly configured with:

`android:exported="true"`

The affected activities were:

- `com.app.damnvulnerablebank.SendMoney`
- `com.app.damnvulnerablebank.ViewBalance`

Neither activity declares an activity-level permission in the inspected manifest.

### 6.2 SendMoney Activity

**Component:** `com.app.damnvulnerablebank.SendMoney`

The activity was launched externally using ADB:

```bash
adb shell am start -W -n com.app.damnvulnerablebank/.SendMoney
```

**Observed Results:**

- The activity launched successfully.
- The activity was accessible through an explicit external intent.
- The activity displayed its transaction interface.

Source-code analysis also identified a biometric authentication mechanism. The transfer request is executed inside the biometric authentication callback.

**Assessment:**

External activity invocation was confirmed. However, bypassing biometric authentication or completing an unauthorized financial transaction was not demonstrated.

### 6.3 ViewBalance Activity

**Component:** `com.app.damnvulnerablebank.ViewBalance`

The activity was launched externally using ADB:

```bash
adb shell am start -W -n com.app.damnvulnerablebank/.ViewBalance
```

**Observed Results:**

- The activity launched successfully.
- The balance screen displayed an actual account balance.
- The activity retrieved the JWT from SharedPreferences.
- The application sent the JWT through the HTTP Authorization header.

**Assessment:**

External invocation and balance display were confirmed.

However, because the activity retrieves an existing JWT from application storage, the test does not independently establish that an unauthenticated user without a valid session can access another user's financial information.

### 6.4 Security Recommendations

- Review all exported activities and disable external access where unnecessary.
- Implement appropriate access controls for sensitive application components.
- Enforce authentication and authorization independently of client-side navigation.
- Validate transaction permissions on the backend.
- Ensure financial operations require appropriate authorization.
- Avoid relying exclusively on client-side biometric controls.

## 7. Evidence


- <img width="407" height="855" alt="image" src="https://github.com/user-attachments/assets/ca0845a1-3131-4c87-bb73-c2e5c0d86a08" />

- <img width="932" height="375" alt="image" src="https://github.com/user-attachments/assets/59946a68-5511-45be-b9a9-e8829ce578d8" />

- <img width="935" height="462" alt="image" src="https://github.com/user-attachments/assets/98e59cb3-9287-440a-a72e-78e082f9522c" />
- <img width="938" height="402" alt="Screenshot 2026-11-22 132219" src="https://github.com/user-attachments/assets/728a7a13-ce7f-458c-a5b0-6dcc0d66b4c4" />
- <img width="942" height="606" alt="Screenshot 2026-11-22 132136" src="https://github.com/user-attachments/assets/a7da5cda-668f-41ce-9713-9526aa098f9a" />

- <img width="403" height="842" alt="Screenshot 2026-11-30 095012" src="https://github.com/user-attachments/assets/7ad02042-6ad4-4431-a4a1-0d4331bf7150" />
- <img width="377" height="852" alt="Screenshot 2026-11-30 095034bb" src="https://github.com/user-attachments/assets/6dafb35f-5b3c-4e0e-9964-51f9ae0df043" />


## 8. Current Findings and Observations

| Area | Observation | Status |
|---|---|---|
| Network Traffic | Application requests intercepted and inspected | Completed |
| API Testing | Selected API functionality examined | Completed |
| JWT | Token structure and usage inspected | Completed |
| Custom Encryption | Base64 and XOR implementation identified | Confirmed |
| Beneficiary Management | Multiple accounts submitted | Tested |
| WebView Deep Link | External URL loading confirmed | Confirmed |
| Exported Activities | SendMoney and ViewBalance launched externally | Confirmed |
| Financial Information | Account balance displayed through external activity invocation | Confirmed |

 ## Runtime Inspection Using Frida and Objection

Frida and Objection were used to perform runtime inspection of the Damn Vulnerable Bank application.

### Activities Performed

- Attached Objection to the running application.
- Enumerated application activities.
- Inspected methods in the `SendMoney` and `ViewBalance` classes.
- Registered a method hook on `ViewBalance.onCreate()` to monitor its execution.

### Observations

The hook registration command was accepted successfully by Objection. However, method execution interception was not confirmed.

During testing, the Activity was relaunched using ADB, but no clear method invocation output appeared in the Objection console.

Burp Suite was also temporarily disconnected, preventing verification of the associated API communication.

### Current Status

- Runtime attachment: Successful.
- Activity enumeration: Successful.
- Method inspection: Successful.
- Hook registration: Successful.
- Hook execution: Not confirmed.
- API traffic verification: Pending.

### Next Steps

- Restore the Burp proxy connection.
- Register the hook before launching the Activity.
- Recreate the Activity and verify method execution.
- Correlate runtime observations with API traffic in Burp Suite.

## 9. Conclusion

Dynamic analysis provided insight into the application's runtime behavior, network communication, API functionality, custom encoding implementation, exported activities, and WebView deep-link handling.

The testing confirmed that:

- External websites can be loaded through the CurrencyRates WebView.
- The SendMoney activity can be launched externally.
- The ViewBalance activity can be launched externally and displays an account balance.
- The transfer implementation includes a biometric authentication callback.

These observations were documented for the vulnerability assessment.

External activity invocation and balance display were demonstrated.




