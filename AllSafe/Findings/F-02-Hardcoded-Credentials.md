\# F-02 – Hardcoded Credentials and Password Hashes



| Field | Details |

|---|---|

| Finding ID | F-02 |

| Category | Hardcoded Credentials |

| Affected Component | `populateDatabase()` |

| Database | SQLite (`allsafe`) |

| Status | Identified – authentication validation pending |

| Severity | Pending assessment |



\## Description



During static analysis using JADX, predefined usernames and 32-character hexadecimal password hashes were identified in the application's source code.



The `populateDatabase()` method creates a local SQLite database and inserts predefined user records.



\## Evidence



The following implementation was identified:



```java

db.execSQL("create table user (id integer primary key autoincrement, username text, password text)");



db.execSQL("insert into user (username, password) values ('admin', '\[REDACTED]')");

```



Additional predefined user records were identified.



\## Security Observations



\- Usernames are embedded in the application.

\- Password hashes are hardcoded.

\- The administrator password hash corresponds to MD5 of `admin`.

\- The authentication flow has not yet been fully validated.



\## Potential Impact



If these records are used for authentication, an attacker with access to the APK may recover or crack weak passwords and potentially access application functionality.



\## Recommendation



\- Do not embed credentials or password hashes in client-side code.

\- Perform authentication on a trusted backend.

\- Use a strong password-hashing algorithm such as Argon2id, scrypt, or bcrypt.

\- Use unique salts and appropriate work factors.

\- Avoid storing reusable credentials in the Android application.



\## Evidence Files



\- `Evidence/F-02-hardcoded-password-hashes.png`

