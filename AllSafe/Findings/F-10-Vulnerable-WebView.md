# F-10 – Vulnerable WebView

## Overview

This assessment evaluates the security configuration and behavior of WebView components within the AllSafe Android application.

The objective is to identify insecure WebView configurations and determine whether untrusted content can interact with application functionality.

## Target

- **Application:** AllSafe
- **Package:** `infosecadventures.allsafe`
- **Component:** Vulnerable WebView Challenge

## Objective

Assess the WebView implementation for common Android security weaknesses, including unsafe JavaScript settings, insecure content loading, and improper handling of external URLs.

## Static Analysis

Inspect the WebView implementation and review:

- JavaScript configuration.
- JavaScript interface exposure.
- File access settings.
- Universal and file URL access.
- URL validation and navigation handling.
- SSL error handling.
- Content loading restrictions.

## Dynamic Analysis

### Test Methodology

1. Identify the WebView activity.
2. Inspect its configuration and loaded URLs.
3. Observe WebView behavior during normal operation.
4. Test controlled URLs and navigation inputs.
5. Evaluate whether untrusted content can access exposed functionality.
6. Record confirmed security weaknesses.

## Security Impact

Depending on the identified weakness, insecure WebView configurations may lead to:

- Execution of untrusted JavaScript.
- Exposure of sensitive application data.
- Abuse of exposed JavaScript interfaces.
- Unauthorized access to application functionality.
- Loading of malicious external content.

## Recommendations

- Disable JavaScript unless required.
- Avoid exposing sensitive JavaScript interfaces to untrusted content.
- Restrict navigation to trusted domains.
- Disable unnecessary file access.
- Avoid ignoring SSL certificate errors.
- Validate URLs before loading them into WebView.


## Status

Successfully Demonstrated.
