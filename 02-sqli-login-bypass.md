# Title: SQL Injection in Login Form Allowing Authentication Bypass

**Lab URL:** https://portswigger.net/web-security/sql-injection/lab-login-bypass

## Description

The application is vulnerable to SQL Injection in the login functionality. The username field is incorporated directly into a backend SQL query without parameterization, allowing an attacker to bypass authentication and log in as any user, including the administrator.

The application executes the following query during login:

```sql
SELECT * FROM users WHERE username = 'INPUT_USER' AND password = 'INPUT_PASS'
```

By injecting SQL syntax into the username field and commenting out the password check, an attacker can authenticate as the `administrator` without knowing the password.

## Steps to Exploit

1. Navigate to the login page (`/login`).
2. Enter the following in the **username** field: `administrator'--`
3. Enter any arbitrary string in the **password** field (e.g., `anything`).
4. Click **Log in**.
5. Observe that the application authenticates the session as the `administrator` user.

## Proof of Concept

**Payload (username field):**

```
administrator'--
```

**Original Query:**

```sql
SELECT * FROM users WHERE username = 'administrator' AND password = 'anything'
```

**Modified Query:**

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'anything'
```

The `--` sequence comments out the remainder of the query, removing the password check entirely.

## Impact

- Complete authentication bypass.
- Unauthorized access to administrator accounts.
- Full compromise of application access controls.
- Potential for privilege escalation and data exfiltration.
- Loss of confidentiality, integrity, and trust in the application.

## Mitigation / Remediation

1. Use parameterized queries (prepared statements) for all database interactions.
2. Implement strict server-side input validation on login fields.
3. Apply the principle of least privilege to database accounts.
4. Implement multi-factor authentication as an additional security layer.

## CVSS Score

**CVSS v3.1 Score: 7.5 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the login form |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | None | No prior authentication needed |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact remains within the application |
| Confidentiality Impact | High | Full access to administrator account |
| Integrity Impact | None | No direct data modification in this exploit |
| Availability Impact | None | No service disruption observed |
