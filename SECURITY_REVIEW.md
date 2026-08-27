# CodeAlpha Secure Coding Review

## Application
Flask Login Application

## Security Findings

### 1. Plaintext Password Storage
**Risk:** High

Initially, passwords were stored directly in the application code.

**Remediation:**
Passwords are now stored using Werkzeug password hashing with
`generate_password_hash()` and verified using `check_password_hash()`.

---

### 2. SQL Injection
**Risk:** High

Directly constructing SQL queries with user input can lead to SQL Injection.

**Remediation:**
Parameterized SQL queries are used with `?` placeholders.

Example:

    SELECT * FROM users WHERE username = ?

User input is passed separately as a parameter.

---

### 3. Debug Mode
**Risk:** Medium

Flask debug mode can expose sensitive debugging information.

**Remediation:**
The application is configured with:

    app.run(debug=False)

---

## Security Testing

- Valid login tested successfully.
- Invalid password tested successfully.
- Password hash verified in SQLite database.
- SQL Injection test performed.
- Parameterized query confirmed.

## Conclusion

The Flask login application was reviewed and security improvements
were implemented for password storage, SQL Injection prevention,
and debug configuration.
