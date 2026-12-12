# Task 9 — Advanced SQL Injection (DVWA Lab)

## Objective
Practice SQL injection assessment in the intentionally vulnerable DVWA application hosted locally at `http://127.0.0.1`. All testing described here was against the user's own lab.

## Environment
- Kali Linux
- DVWA (local instance)
- MariaDB
- Burp Suite Community Edition
- Firefox

## Work completed
1. Opened the DVWA SQL Injection module.
2. Confirmed the page/source view reported **Security Level: medium**.
3. Inspected the local MariaDB databases and selected the `dvwa` database.
4. Enumerated the four tables: `access_log`, `guestbook`, `security_log`, and `users`.
5. Inspected the `users` schema. The visible columns included `user_id`, `first_name`, `last_name`, `user`, `password`, `avatar`, `last_login`, `failed_login`, `role`, and `account_enabled`.
6. Queried five rows of non-secret user metadata. Password values were not selected.
7. Captured a POST request in Burp Repeater with the input `1 ORDER BY 1`. The response was HTTP 200 and reflected the input while displaying the admin record.
8. A separate capture shows a `1 ORDER BY 2` attempt with the same visible admin record.

## Status and limitations
**Partially completed.** The database inspection and Burp request/response review are evidenced. The current evidence does not establish a successful authentication bypass, a confirmed SQL result-column count, or complete data extraction through the web application's injection point. These are not claimed as completed.

## Repository files
- `report.md` — detailed findings, methodology, limitations, and remediation.
- `evidence_log.md` — evidence-by-evidence observations and limitations.
- `sql_injection_exploit.sh` — commented lab notes and a safe reproduction checklist; it does not automate extraction.
- `screenshots/README.md` — screenshot inventory and upload status.

## Safety
Use these techniques only in this deliberately vulnerable local DVWA lab or another environment where explicit authorization has been granted. Do not test public or third-party systems.
