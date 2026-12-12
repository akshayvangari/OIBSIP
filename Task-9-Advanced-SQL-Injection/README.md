# Task 9 — Advanced SQL Injection (DVWA Lab)

Practice SQL injection assessment in the intentionally vulnerable DVWA application hosted locally at `http://127.0.0.1`. All testing described here was against the user's own lab.

 Environment
- Kali Linux
- DVWA (local instance)
- MariaDB
- Burp Suite Community Edition
- Firefox

completed
1. Opened the DVWA SQL Injection module.
2. Confirmed the page/source view reported **Security Level: medium**.
3. Inspected the local MariaDB databases and selected the `dvwa` database.
4. Enumerated the four tables: `access_log`, `guestbook`, `security_log`, and `users`.
5. Inspected the `users` schema. The visible columns included `user_id`, `first_name`, `last_name`, `user`, `password`, `avatar`, `last_login`, `failed_login`, `role`, and `account_enabled`.
6. Queried five rows of non-secret user metadata. Password values were not selected.

