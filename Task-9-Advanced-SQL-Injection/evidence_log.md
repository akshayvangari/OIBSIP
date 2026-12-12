# Task 9 — Evidence Log

The following entries are based on screenshots shared in the ChatGPT conversation. Original image files were not available to this GitHub upload action, so this log records what is visibly supported without pretending the images themselves are attached.

| Evidence | Visible content | What it supports |
|---|---|---|
| Screenshot 1 | Kali terminal lists databases, selects `dvwa`, and runs `SHOW TABLES;` | The local DVWA database contains `access_log`, `guestbook`, `security_log`, and `users`. |
| Screenshot 2 | MariaDB `DESCRIBE users;` output | The visible `users` table schema contains ten columns, including `user_id`, name fields, username, password field, avatar, login metadata, role, and account-enabled flag. |
| Screenshot 3 | MariaDB SELECT output | Five rows of selected non-secret user metadata were displayed. The query did not select password values. |
| Screenshot 4 | Burp Repeater request body | A POST request to the local DVWA SQLi endpoint contains `id=1 ORDER BY 1` and `Submit=Submit`. |
| Screenshot 5 | Burp Repeater response/source | HTTP 200 response; DVWA page source shows security level medium and reflects the input. |
| Screenshot 6 | Burp response body | The page output shows `ID: 1 ORDER BY 1`, `First name: admin`, and `Surname: admin`. |
| Screenshot 7 | Burp response after second input | The page output shows `ID: 1 ORDER BY 2`, with the same admin name fields. |

## Evidence limitations
- The screenshots are conversation images, not original files committed into this repository.
- The visible response for the ORDER BY attempts is not sufficient to confirm the query's column count.
- The screenshots do not show a successful authentication bypass or a complete extraction of data through the web application.
- Session cookies and other sensitive values are intentionally not copied into this log.

## Suggested filenames if the original screenshots are later saved from Kali
- `01-dvwa-database-tables.png`
- `02-users-table-schema.png`
- `03-users-metadata-query.png`
- `04-burp-order-by-1-request.png`
- `05-burp-order-by-1-response.png`
- `06-burp-order-by-2-response.png`
