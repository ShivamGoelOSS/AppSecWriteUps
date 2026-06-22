# Title: Unprotected Admin Functionality Allowing Unauthorized Access

**Lab URL:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

## Description

The application has an administrative panel that is accessible without any authentication or authorization checks. The admin panel URL is disclosed in the `robots.txt` file, which is publicly accessible. Any user can navigate to the admin panel and perform privileged actions such as deleting user accounts.

## Steps to Exploit

1. Navigate to `/robots.txt` on the application.
2. Observe the `Disallow` directive revealing the admin panel path.
3. Navigate to the disclosed admin panel URL.
4. Observe that no authentication is required.
5. Click the delete link for user `carlos` to complete the exploit.

## Proof of Concept

**robots.txt content:**

```
User-agent: *
Disallow: /administrator-panel
```

**Direct access URL:**

```
https://TARGET.web-security-academy.net/administrator-panel
```

The admin panel loads without any login prompt, providing full administrative functionality.

## Impact

- Complete administrative access without authentication.
- Unauthorized deletion or modification of user accounts.
- Full compromise of application access controls.
- Violation of the principle of least privilege.

## Mitigation / Remediation

1. Implement proper authentication and authorization checks on all administrative endpoints.
2. Do not disclose sensitive URLs in `robots.txt` or other publicly accessible files.
3. Apply role-based access control (RBAC) to restrict admin functionality.
4. Log and monitor access to administrative endpoints.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely by browsing to the URL |
| Attack Complexity | Low | URL is disclosed in robots.txt |
| Privileges Required | None | No authentication required |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact on the application |
| Confidentiality Impact | High | Access to all admin data |
| Integrity Impact | High | Ability to delete/modify users |
| Availability Impact | High | User accounts can be permanently deleted |
