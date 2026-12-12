# Task 9 — Evidence Log

This log describes the screenshots supplied for the local DVWA exercise. It distinguishes what is visible from conclusions that the evidence does not establish.

| Evidence | Visible content | What it supports |
|---|---|---|
| Database enumeration | MariaDB lists databases, selects `dvwa`, and runs `SHOW TABLES;` | The DVWA database contains `access_log`, `guestbook`, `security_log`, and `users`. |
| Users schema | MariaDB `DESCRIBE users;` output | Ten visible columns, including user ID, name fields, username, password field, avatar, login metadata, role, and account-enabled flag. |
| Users metadata | SELECT output | Five rows of selected non-secret metadata; password values were not selected. |
| Burp request | POST request body to the local DVWA SQLi endpoint | The request contains the `id` parameter and submit value. |
| ORDER BY 1 response | Burp Repeater request/response and DVWA page output | HTTP 200; output reflects `1 ORDER BY 1` and displays the admin name fields. |
| ORDER BY 2 response | Burp response body | Output reflects `1 ORDER BY 2` and displays the same admin name fields. |

## Evidence limitations
- The ORDER BY responses shown do not establish the query's column count.
- The available evidence does not show a successful authentication bypass.
- The available evidence does not show complete extraction through the web application's SQL injection point.
- Session cookies and other sensitive values are intentionally excluded.

## Screenshot package
A local evidence package was assembled with 18 named WebP screenshot files. See `screenshots/README.md` for the exact inventory and transfer status.
