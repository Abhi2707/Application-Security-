# Faculty Portal Security Report

Student project that finds and fixes web vulnerabilities in a PHP faculty availability portal.

The project scans a faculty availability portal with Vega and OWASP ZAP, then patches some of the problems found. It was a B.Tech major project at JK Lakshmipat University in 2019.

## Vulnerabilities covered

1. Password field with autocomplete enabled
2. Session cookie without the `HttpOnly` flag
3. Session cookie without the `Secure` flag
4. HTTP TRACE support enabled
5. Persistent cross-site scripting (XSS)

The full method, scan results and fixes are in [`Application_security.docx`](Application_security.docx).

## Tech stack

PHP, MySQL, HTML and CSS

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP server.
2. Copy this folder into the web root as `faculty-security` (for XAMPP, `htdocs/faculty-security`).
3. Start Apache and open `http://localhost/faculty-security/login.php`.
4. Create the database:

```sql
CREATE DATABASE teacher;
USE teacher;
CREATE TABLE login_patch (
  Teacher_ID   INT PRIMARY KEY,
  Teacher_Name VARCHAR(100),
  PASSWORD     VARCHAR(100),
  data         VARCHAR(255)
);
```

The repository has no SQL file. This table is worked out from the queries in the code, so adjust the column types if you need to.

5. Update `connection.php` if your MySQL settings differ from the XAMPP defaults.

## Known issues

- `login.php` has a stray `3` after `session_start();`, which causes a PHP syntax error. Remove it before running the project.
- The code is still not safe to put online. Passwords are stored as plain text and user input goes directly into SQL queries.
