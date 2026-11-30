# Static Analysis

## 1. Overview

Static analysis was performed on the Damn Vulnerable Bank (DVB) Android application using JADX to examine the AndroidManifest.xml, application configuration, decompiled source code, and security-related implementations.

The objective was to identify potential security weaknesses affecting application components, authentication, data protection, network communication, and transaction handling.

## 2. Tools

- JADX
- Android Manifest
- Mobexler

## 3. Areas Reviewed

- Android application configuration
- Android activities and exported components
- Network security configuration
- Deep links and intent filters
- Authentication and session management
- Local data storage
- Cryptographic implementation
- Password management
- Financial transaction processing
- API configuration
- Logging and information exposure
- Input validation

## 4. Key Observations

| ID | Security Area | Observation |
|---|---|---|
| S-01 | Network Security | Cleartext traffic is permitted. |
| S-02 | Network Security | User-installed certificates are trusted. |
| S-03 | Data Protection | Application backup is enabled. |
| S-04 | Access Control | SendMoney activity is explicitly exported. |
| S-05 | Access Control | ViewBalance activity is explicitly exported. |
| S-06 | Deep Links | HTTP and HTTPS deep links are configured for xe.com. |
| S-07 | Logging | Access token is written to Logcat. |
| S-08 | Storage | JWT is stored in SharedPreferences. |
| S-09 | Cryptography | Custom XOR-based encoding uses a hardcoded key. |
| S-10 | Transaction Security | Biometric authentication is implemented in the transfer flow. |
| S-11 | Input Validation | Transaction input validation requires further review. |
| S-12 | Logging | Transaction response data is logged. |
| S-13 | Session Management | Access token is not explicitly cleared after password changes. |
| S-14 | API Configuration | Backend URL is configurable and stored locally. |
| S-15 | Registration | Client-side input validation requires further review. |

## 5. Exported Activities Analysis

The AndroidManifest.xml identifies two activities explicitly configured with `android:exported="true"`:

- `com.app.damnvulnerablebank.SendMoney`
- `com.app.damnvulnerablebank.ViewBalance`

Neither activity declares an activity-level permission in the inspected manifest.

### SendMoney Activity

Source file: `SendMoney.java`

The following behavior was identified:

- Accepts a beneficiary account number through an Intent extra.
- Implements biometric authentication through `BiometricPrompt`.
- Executes the transfer request inside the biometric authentication callback.
- Retrieves the JWT access token from SharedPreferences.
- Sends transfer requests to `/api/balance/transfer`.

### ViewBalance Activity

Source file: `ViewBalance.java`

The following behavior was identified:

- Retrieves the JWT access token from SharedPreferences.
- Sends an authenticated request to `/api/balance/view`.
- Uses the JWT in the HTTP Authorization header.
- Processes the API response and displays the account balance.

These implementations indicate that both activities handle sensitive financial functionality and should enforce appropriate authentication and authorization controls.

## 6. Preliminary Assessment

Static analysis identified several areas requiring security attention:

- Exported activities handling sensitive financial functionality.
- Weak custom cryptographic implementation.
- Sensitive information stored locally.
- Potential exposure of authentication tokens through logging.
- Insecure network communication configurations.
- Deep-link URL handling.
- Transaction authorization and input validation.
- Session management.

The exported activity declarations and their implementations were subsequently examined through dynamic testing.

## 7. Conclusion

Static analysis provided an initial understanding of the application's architecture and identified potential security weaknesses in its configuration, data handling, authentication mechanisms, and financial transaction components.

The findings were used to guide dynamic testing and vulnerability assessment.

## 8. Evidence

- <img width="835" height="927" alt="image" src="https://github.com/user-attachments/assets/2252c13d-2362-4033-a855-c91ab4991272" />
- <img width="680" height="202" alt="image" src="https://github.com/user-attachments/assets/3969efce-5115-4604-9c05-3b85265f880f" />
- <img width="950" height="810" alt="Screenshot 2026-11-30 094312" src="https://github.com/user-attachments/assets/9491f540-54e4-4ce9-ba69-b9423af0c293" />
- <img width="937" height="387" alt="image" src="https://github.com/user-attachments/assets/89642e51-2939-45e6-988a-1173862fb67d" />
- <img width="786" height="505" alt="image" src="https://github.com/user-attachments/assets/4420ada4-cdb5-4215-a6fc-03f359692e07" />
- <img width="931" height="767" alt="image" src="https://github.com/user-attachments/assets/ca05b5f3-04ca-45db-a3cf-7c133e6b4986" />
- <img width="942" height="931" alt="image" src="https://github.com/user-attachments/assets/e036ea9b-49fd-4c1c-8257-f358a9acd0ec" />
- <img width="936" height="686" alt="image" src="https://github.com/user-attachments/assets/3cf838b9-0f4d-4aeb-b079-0626473d3fbb" />


## 9. Next Phase

Dynamic analysis and vulnerability assessment were conducted to validate the identified observations, examine externally accessible activities, and evaluate their potential security impact.










