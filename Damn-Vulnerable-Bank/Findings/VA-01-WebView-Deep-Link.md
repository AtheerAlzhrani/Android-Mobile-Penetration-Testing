# Vulnerability Assessment

## 1. Overview

This document consolidates the security observations identified during static and dynamic testing of the Damn Vulnerable Bank Android application.

The assessment focused on Android application components, WebView behavior, deep links, exported activities, REST API communication, authentication, and sensitive information handling.

## 2. Assessment Results

### VA-01 — Unvalidated Deep Link URL Loading in WebView

**Affected Component:** `CurrencyRates`  
**Testing Type:** Static and Dynamic Analysis  
**Status:** Confirmed behavior  
**Severity:** Informational

**Observations:**
- The activity is registered to handle HTTP and HTTPS deep links associated with `xe.com`.
- The activity extracts a URL from the incoming intent.
- The extracted URL is passed directly to `WebView.loadUrl()`.
- JavaScript is enabled in the WebView.
- Dynamic testing confirmed that external HTTP and HTTPS websites could be loaded.

**Impact:**

An attacker may be able to induce the application to display an arbitrary external website inside its WebView. However, additional impact, such as unauthorized access to sensitive application functionality or data, was not demonstrated.

**Recommendation:**
- Validate incoming URLs before loading them.
- Restrict navigation to explicitly trusted domains.
- Prefer HTTPS connections.
- Disable JavaScript unless required.
- Avoid exposing unnecessary native functionality to WebView content.

---

### VA-02 — REST API Security Assessment

**Affected Component:** REST API  
**Testing Type:** Dynamic Analysis  
**Status:** Assessed

**Observations:**

Selected API endpoints and application request/response behavior were examined during dynamic testing.

Testing included:
- Authentication and authorization headers.
- Profile-related functionality.
- Password-related requests.
- Beneficiary management.
- Transaction-related API communication.
- Custom request encoding and response decoding.

**Impact:**

The tested functionality provided insight into the application's API security controls. No additional confirmed vulnerability is documented under this assessment item.

**Recommendation:**
- Enforce authentication and authorization on the backend.
- Validate API inputs server-side.
- Apply appropriate access controls to sensitive operations.
- Avoid exposing sensitive information in API responses and logs.

---

### VA-03 — Sensitive Information Disclosure

**Affected Component:** Application Storage and Data Processing  
**Testing Type:** Static and Dynamic Analysis  
**Status:** Assessed

**Observations:**

Sensitive information handling was reviewed during application and API testing.

The assessment included:
- JWT storage in SharedPreferences.
- Custom encoding and decoding mechanisms.
- API response processing.
- Application logging.
- Authentication token handling during password-related operations.

**Impact:**

Potentially sensitive data-handling concerns were examined. However, no separate confirmed unauthorized disclosure is documented under this assessment item.

**Recommendation:**
- Use secure storage mechanisms for authentication tokens.
- Avoid logging credentials, tokens, or sensitive response data.
- Use established cryptographic mechanisms instead of custom encoding.
- Ensure authentication tokens are invalidated appropriately after security-sensitive operations.

---

### VA-04 — Externally Accessible Exported Activities

**Affected Components:** `SendMoney`, `ViewBalance`  
**Testing Type:** Static and Dynamic Analysis  
**Status:** External accessibility confirmed  
**Severity:** Impact not fully established

**Observations:**

Static analysis identified that both `SendMoney` and `ViewBalance` are explicitly exported in the Android manifest without activity-level permissions.

Dynamic testing confirmed the following:

**SendMoney:**
- The activity was successfully launched externally using ADB.
- The SendMoney interface was displayed.
- Pressing the Send button invoked the Android biometric authentication prompt displaying "User fingerprint to Proceed".
- Logcat confirmed that Android created a biometric authentication session.
- The transfer request is handled inside the biometric authentication success callback, according to source code analysis.
- No unauthorized transaction has been demonstrated.

**ViewBalance:**
- The activity was successfully launched externally using ADB.
- The activity displayed an account balance.
- Source code analysis showed that it retrieves a JWT from SharedPreferences and includes it in an authenticated API request.

**Impact:**

Both activities can be invoked externally. The ViewBalance activity displayed account information in an existing authenticated session.

However, this does not establish unauthenticated access to another user's information. Similarly, the SendMoney activity's external accessibility does not demonstrate that biometric authentication can be bypassed.

Further testing of backend authorization and transaction handling would be required to establish additional security impact.

**Recommendation:**
- Set `android:exported="false"` for activities that do not require external access.
- If external access is required, implement appropriate access controls and validate incoming intents.
- Enforce authorization for sensitive operations on the backend.
- Ensure transaction authorization is independently enforced by the server.
- Do not rely exclusively on client-side biometric controls for financial transaction security.

---

## 3. Conclusion

The assessment identified and documented the following security observations:

| ID | Finding | Result |
|---|---|---|
| VA-01 | Unvalidated Deep Link URL Loading in WebView | Confirmed behavior — Informational |
| VA-02 | REST API Security Assessment | Assessed |
| VA-03 | Sensitive Information Disclosure | Assessed |
| VA-04 | Externally Accessible Exported Activities | External accessibility confirmed |

The testing confirmed that externally supplied URLs could be loaded inside the application's WebView and that selected exported activities could be launched externally.

The `SendMoney` activity invoked biometric authentication during the tested flow. The `ViewBalance` activity displayed account information using an existing authenticated session.

No biometric bypass, unauthorized transaction, or unauthorized access to another user's information has been demonstrated.

These results represent the observations established during the testing performed. Additional impact should only be reported when supported by evidence.
