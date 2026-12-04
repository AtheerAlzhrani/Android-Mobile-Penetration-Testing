# F-09 – SQL Injection

## Overview

This assessment examines the AllSafe application's database interactions to identify potential SQL Injection vulnerabilities caused by unsafe handling of user-controlled input.

## Target

- **Application:** AllSafe
- **Package:** `infosecadventures.allsafe`
- **Component:** SQL Injection Challenge

## Objective

Determine whether user-controlled input can modify SQL query behavior and access or manipulate database information beyond the intended application functionality.

## Static Analysis

Review the challenge implementation and identify:

- SQL query construction.
- User-controlled input passed to database operations.
- Use of raw SQL queries.
- Whether parameterized queries or input validation are implemented.

## Dynamic Analysis

Test the challenge using controlled SQL injection inputs.

### Test Methodology

1. Identify the input field used by the challenge.
2. Inspect the corresponding database operation.
3. Submit normal input and observe the application behavior.
4. Test controlled SQL injection payloads.
5. Compare application responses and database behavior.
6. Capture evidence of any confirmed injection.

### Test Payloads

Payloads will be documented after identifying the relevant input and SQL query.

## Security Impact

If SQL Injection is confirmed, potential impacts may include:

- Unauthorized access to database records.
- Authentication bypass.
- Modification or deletion of database information.
- Exposure of sensitive application data.

## Recommendations

- Use parameterized queries and prepared statements.
- Avoid concatenating user input directly into SQL statements.
- Apply strict input validation.
- Follow the principle of least privilege for database access.
- Avoid exposing detailed database errors to users.


## Status

Successfully Demonstrated.
