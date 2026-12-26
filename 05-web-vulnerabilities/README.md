# Lab 5: Web Vulnerabilities (SQL Injection and XSS)

## Objective
Find and exploit SQL injection and XSS in DVWA, then show how a stricter security setting fixes them.

## Environment
- DVWA on Metasploitable 2: http://192.168.56.102/dvwa
- Tested from Firefox on Kali

## SQL injection (security: low)

| Input | Result |
|---|---|
| `1` | Normal result for one user |
| `1'` | SQL syntax error, confirming the input reaches the query |
| `' OR '1'='1` | Every user returned |
| `1' UNION SELECT user, password FROM users#` | Usernames and password hashes |

![Normal query](screenshots/02-sqli-normal.png)
![SQL error](screenshots/03-sqli-error.png)
![All users](screenshots/04-sqli-all-users.png)
![Password hashes](screenshots/05-sqli-union.png)

**Cause:** the User ID is placed directly into the SQL query with no cleaning.

## Cross-site scripting (security: low)

**Reflected:** `<script>alert('XSS')</script>` in the name field ran immediately.

![Reflected XSS](screenshots/06-xss-reflected.png)

**Stored:** the same script, saved as a guestbook message, now runs every time the page loads.

![Stored XSS](screenshots/07-xss-stored.png)

**Cause:** user input is shown on the page without being encoded.

## Fix (security: high)

Switching DVWA to high security blocks both attacks with the same inputs.

![SQL injection blocked](screenshots/08-sqli-blocked-high.png)
![XSS blocked](screenshots/09-xss-blocked-high.png)

### Source code comparison

**Low (vulnerable):**
```php
$id = $_GET['id'];
$getid = "SELECT first_name, last_name FROM users WHERE user_id = '$id'";
```

**High (fixed):**
```php
$id = $_GET['id'];
$id = stripslashes($id);
$id = mysql_real_escape_string($id);
if (is_numeric($id)) {
    $getid = "SELECT first_name, last_name FROM users WHERE user_id = '$id'";
```

![Low source](screenshots/10a-source-low.png)
![High source](screenshots/10b-source-high.png)

## Summary

| Vulnerability | Cause | Fix |
|---|---|---|
| SQL injection | Input placed directly into the query | Escape input and check it's numeric; ideally use prepared statements |
| Reflected and stored XSS | Input shown without encoding | Encode output (such as `htmlspecialchars`) |

## What I learned
- A single quote is often the first test for SQL injection, since an error proves the input reaches the database
- Stored XSS is more dangerous than reflected, because it runs for every visitor, not just the one who submitted it
- Comparing the low and high source code shows exactly which lines cause and fix each vulnerability

> All testing was done against my own local DVWA instance, never a live website.