\# Vulnerability Assessment



\## 1. Overview



This assessment consolidates the security observations identified during static and dynamic testing of the Damn Vulnerable Bank Android application.



\## 2. Assessment Results



\### VA-01 — Unvalidated Deep Link URL Loading in WebView



\*\*Affected Component:\*\* CurrencyRates  

\*\*Status:\*\* Behavior confirmed; impact assessment incomplete  

\*\*Severity:\*\* Provisional; not finalized



\*\*Observations:\*\*

\- The activity is registered to handle HTTP and HTTPS deep links associated with `xe.com`.

\- The activity extracts a URL from the incoming intent.

\- The extracted URL is passed directly to `WebView.loadUrl()`.

\- JavaScript is enabled.

\- External HTTP and HTTPS websites were successfully loaded.



\*\*Impact:\*\*



An attacker may induce the application to display an arbitrary external website inside its WebView. Further investigation is required to establish additional impact.



\*\*Recommendation:\*\*

\- Validate URLs before loading them.

\- Restrict URLs to explicitly trusted domains.

\- Prefer HTTPS.

\- Disable JavaScript unless necessary.

\- Avoid exposing unnecessary native functionality to WebView content.



\### VA-02 — REST API Security



Selected API endpoints and behaviors were examined during dynamic testing.



Testing included authentication, profile-related functionality, password-related requests, and beneficiary management.



The observations require further validation against security requirements before individual vulnerabilities can be confirmed.



\### VA-03 — Sensitive Information Disclosure



Sensitive information disclosure was investigated during API and application testing.



Only information demonstrated to be accessible to an unauthorized party should be classified as a confirmed finding.



\### VA-04 — Exported Activities



Application activities and their intent filters were reviewed during static analysis.



External accessibility and security impact must be validated individually before classifying an activity as vulnerable.



\## 3. Conclusion



The assessment identified an externally accessible WebView deep-link behavior that allows arbitrary URLs to be loaded within the application.



Other areas were examined, but additional validation is required before assigning vulnerability classifications or severity ratings.

