# Task 9 — Advanced SQL Injection (DVWA Lab)

## Objective
Practice and document SQL injection testing in the intentionally vulnerable Damn Vulnerable Web Application (DVWA), hosted locally at `http://127.0.0.1`. All testing described here was performed against the user's own local lab.

## Environment and tools
- Kali Linux
- DVWA (local instance)
- MariaDB
- Burp Suite Community Edition
- Firefox

## Work completed (evidence available in the submitted screenshots)
1. Opened the DVWA **SQL Injection** module.
2. Confirmed the module displayed **Security Level: medium** in the response/source view captured in Burp.
3. Inspected the local DVWA database:
   - Databases listed included `dvwa`, `information_schema`, `mysql`, `performance_schema`, and `sys`.
   - The `dvwa` database contained `access_log`, `guestbook`, `security_log`, and `users`.
4. Inspected the structure of the `users` table with `DESCRIBE users;`. The visible fields included `user_id`, `first_name`, `last_name`, `user`, `password`, `avatar`, `last_login`, `failed_login`, `role`, and `account_enabled`.
5. Queried non-secret user metadata (ID, first name, last name, username, role, and account-enabled flag). Five sample rows were returned. Password values were not included in the query or report.
6. Captured a DVWA POST request in Burp Repeater and tested the input with `1 ORDER BY 1`. The response was HTTP 200 and displayed the reflected input with the admin record.
7. A later screenshot shows a further `1 ORDER BY 2` request and a response displaying the same admin record. These observations are recorded as attempts, not as proof that the column count or an exploit path was fully established.

## Current status
**Partially completed.** Local database/table inspection and Burp request/response inspection are documented. The available screenshots do not establish a successful authentication bypass, complete column-count determination, or extraction of table column data through the web application's SQL injection point. Those items are not claimed as completed.

## Evidence
See [evidence log](evidence_log.md). The screenshots were shared inline in the ChatGPT conversation. They have been described in the evidence log, but the original image files were not available as local binary files for direct upload to this repository during this commit.

## Files
- `report.md` — detailed findings, methodology, limitations, and remediation.
- `sql_injection_exploit.sh` — commented lab notes and safe reproduction checklist; it does not automate extraction.
- `evidence_log.md` — screenshot-by-screenshot evidence record.

## Safety
Use these techniques only in this deliberately vulnerable local DVWA lab or another environment where explicit authorization has been granted. Do not test public or third-party systems.
