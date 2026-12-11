# SQL Injection Remediation Guidance

## Core fix

Do not build SQL by concatenating request values into query text. Use prepared statements with bound parameters. A placeholder represents a value; it cannot change the SQL statement's structure.

## PHP with mysqli

```php
<?php
// Assume $mysqli is an authenticated mysqli connection.
$userId = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);
if ($userId === false || $userId === null || $userId < 1) {
    http_response_code(400);
    exit('Invalid user ID');
}

$stmt = $mysqli->prepare(
    'SELECT user_id, first_name, surname FROM users WHERE user_id = ?'
);
$stmt->bind_param('i', $userId);
$stmt->execute();
$result = $stmt->get_result();

while ($row = $result->fetch_assoc()) {
    // Escape output for HTML context when rendering it.
    echo htmlspecialchars($row['first_name'], ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

$stmt->close();
```

For a `mysqli` connection without `get_result()` support, bind output columns with `bind_result()` and fetch rows. The key protection is `?` plus `bind_param`, not input filtering alone.

## Python with sqlite3

```python
import sqlite3

user_id = request.args.get("id", type=int)
if user_id is None or user_id < 1:
    abort(400, "Invalid user ID")

with sqlite3.connect("app.db") as connection:
    row = connection.execute(
        "SELECT user_id, first_name, surname FROM users WHERE user_id = ?",
        (user_id,),
    ).fetchone()
```

Pass values as a separate tuple. Do not interpolate with f-strings, `%`, or string concatenation. For other databases, use that driver's placeholder syntax and parameter-binding API.

## Additional safeguards

1. Validate that an ID is an integer within the application's permitted range. Validation complements parameterization; it does not replace it.
2. Use a database account with only the permissions needed by the application.
3. Return generic error messages to users and log diagnostic details securely on the server.
4. Encode values for their output context, such as HTML, to address separate output-encoding risks.
5. Add regression tests for normal, missing, invalid, and SQL-looking inputs. Confirm that they cannot alter query structure or expose extra rows.
6. Review all query paths, including filters, sorting, search, and dynamic table/column selection. SQL identifiers generally cannot be bound as values; map any allowed dynamic identifier to a strict server-side allowlist.
