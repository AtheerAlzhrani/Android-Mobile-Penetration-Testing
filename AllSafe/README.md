\# AllSafe – Android Mobile Application Security Testing



\## Overview



This project documents the security assessment of the AllSafe Android application, a deliberately vulnerable application designed for practicing Android application penetration testing.



The assessment focuses on static analysis, dynamic analysis, reverse engineering, Frida instrumentation, and identifying common Android security weaknesses.



\## Objectives



\- Perform static analysis of the APK.

\- Inspect application components and configurations.

\- Perform dynamic analysis on a rooted Android device.

\- Practice Frida-based runtime manipulation.

\- Investigate insecure data handling and code-loading mechanisms.

\- Document findings, evidence, impact, and remediation.



\## Environment



| Component | Tool |

|---|---|

| Host OS | Windows |

| Testing VM | Mobexler |

| Target Platform | Android |

| Static Analysis | JADX, APKTool |

| Dynamic Analysis | Frida, ADB, Logcat |

| Network Analysis | Burp Suite |

| Reverse Engineering | JADX, APKTool |



\## Project Structure



```text

AllSafe/

├── README.md

├── Setup/

│   └── environment-setup.md

├── Static-Analysis/

│   └── static-analysis.md

├── Dynamic-Analysis/

│   └── dynamic-analysis.md

├── Findings/

│   └── README.md

└── Evidence/

&#x20;   └── README.md

```



\## Challenges and Progress



| # | Challenge | Status |

|---|---|---|

| 1 | Insecure Logging | Verified |

| 2 | Hardcoded Credentials | Static analysis completed; validation pending |

| 3 | Root Detection | Successfully bypassed using Frida |

| 4 | Arbitrary Code Execution | Successfully demonstrated using a PoC application |

| 5 | Secure Flag Bypass | Attempted; bypass not confirmed |

| 6 | Certificate Pinning Bypass | Static investigation in progress |

| 7 | Insecure Broadcast Receiver | Not started |

| 8 | Deep Link Exploitation | Not started |

| 9 | SQL Injection | Not started |

| 10 | Vulnerable WebView | Not started |

| 11 | Smali Patching | Not started |

| 12 | Native Library | Not started |



\## Documentation



\- \[Environment Setup](Setup/environment-setup.md)

\- \[Static Analysis](Static-Analysis/static-analysis.md)

\- \[Dynamic Analysis](Dynamic-Analysis/dynamic-analysis.md)

\- \[Findings](Findings/README.md)

\- \[Evidence](Evidence/README.md)



\## Disclaimer



This project is intended for educational purposes and authorized security testing only. All testing was performed against a deliberately vulnerable application in a controlled environment.

