# Task 9 — Advanced SQL Injection Lab Report

## 1. Executive summary
This exercise used a local DVWA instance to study SQL injection behavior at the **medium** security setting and inspect HTTP traffic with Burp Suite Community Edition. The work verified the local DVWA database structure and captured POST request/response evidence for an `ORDER BY` input test. The evidence currently supports a partial lab exercise only; it does not prove a successful authentication bypass or full data extraction through the web interface.

## 2. Scope and authorization
- Target: the user's own DVWA installation at `http://127.0.0.1`.
- Module: DVWA — Vulnerability: SQL Injection.
- Security level observed in Burp's response/source: medium.
- Tools: Kali Linux, MariaDB, Firefox, Burp Suite Community Edition.
- No external host or third-party application was tested.

## 3. Database reconnaissance performed locally
The MariaDB terminal screenshots show the following databases: `dvwa`, `information_schema`, `mysql`, `performance_schema`, and `sys`.

After selecting the `dvwa` database, `SHOW TABLES;` returned:
- `access_log`
- `guestbook`
- `security_log`
- `users`

The `DESCRIBE users;` output showed these ten columns:
| Column | Type shown |
|---|---|
| `user_id` | `int(6)` |
| `first_name` | `varchar(15)` |
| `last_name` | `varchar(15)` |
| `user` | `varchar(15)` |
| `password` | `varchar(32)` |
| `avatar` | `varchar(70)` |
| `last_login` | `timestamp` |
| `failed_login` | `int(3)` |
| `role` | `varchar(20)` |
| `account_enabled` | `tinyint(1)` |

A subsequent query selected only `user_id`, `first_name`, `last_name`, `user`, `role`, and `account_enabled`. The terminal showed five rows. Password data was not selected or reproduced in this report.

## 4. Burp Suite request inspection
A POST request to the local DVWA SQL injection module was opened in Burp Repeater. The request body included the `id` parameter and the `Submit` parameter. The request cookies showed `security=medium` and a PHP session cookie.

The screenshots document these input tests:
- `1 ORDER BY 1`
- `1 ORDER BY 2`

The response pane showed HTTP `200 OK` for the captured request and displayed the DVWA SQL Injection page with the admin record. The later screenshot's response text reflected `ID: 1 ORDER BY 2`, `First name: admin`, and `Surname: admin`.

### Interpretation and limitation
A successful HTTP response alone does not establish that the SQL expression was evaluated as intended. The captured evidence does not show a clear database error or a contrasting response that conclusively establishes the number of selected columns. Therefore, this report records the two tests as observations and does not claim that the column count was conclusively identified.

## 5. Findings
1. The local DVWA database and its four tables were accessible from the lab's MariaDB console.
2. The `users` table structure was inspected and its ten column names were recorded.
3. Burp Repeater captured the SQL Injection module's POST request at the medium security level.
4. The two visible `ORDER BY` attempts returned an HTTP 200 page showing the admin record; the available evidence is inconclusive regarding the SQL query's column count or successful injection.
5. No evidence supplied so far demonstrates authentication bypass or complete column-value extraction through the web application's vulnerable parameter.

## 6. Risk and remediation
SQL injection occurs when an application constructs SQL by concatenating untrusted input into a query. Depending on the query and database permissions, an attacker may read or modify data or bypass application logic.

Recommended controls:
- Use parameterized queries/prepared statements for every user-controlled value.
- Avoid building SQL statements by concatenating request parameters.
- Validate input according to the expected type and allowed range; validation is supplementary and does not replace parameterization.
- Use a database account with only the permissions the application needs.
- Return generic errors to users and keep detailed database errors in protected server logs.
- Keep the application, framework, and database patched.
- Add security tests for all input paths and review code for unsafe dynamic SQL.

### Python example (parameterized query)
```python
cursor.execute(
    "SELECT user_id, first_name, last_name FROM users WHERE user_id = %s",
    (user_id,)
)
rows = cursor.fetchall()
```

### PHP example (PDO prepared statement)
```php
$stmt = $pdo->prepare(
    "SELECT user_id, first_name, last_name FROM users WHERE user_id = :id"
);
$stmt->execute(['id' => $userId]);
$rows = $stmt->fetchAll(PDO::FETCH_ASSOC);
```

## 7. Conclusion and remaining work
The local database reconnaissance and Burp inspection portions are documented. The task remains partial until any remaining practical requirements are completed and supported by fresh screenshots, such as a conclusive authorized lab demonstration, the requested authentication-bypass test if required by the task brief, and a short demo recording if the internship rubric requires one. Do not infer success from the current HTTP 200 responses.

## 8. Evidence references
See `evidence_log.md` for the available screenshot descriptions and what each one supports.
