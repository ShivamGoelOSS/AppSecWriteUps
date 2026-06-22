# Title: Unprotected Admin Functionality with Unpredictable URL Disclosed in Client-Side Code

**Lab URL:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url

## Description

The application has an administrative panel at an unpredictable URL. While the URL is not easily guessable, the application leaks it in the client-side JavaScript source code. The admin panel itself has no authentication or authorization checks, relying entirely on the obscurity of the URL for security.

## Steps to Exploit

1. Navigate to the application's home page.
2. View the page source (right-click → View Page Source).
3. Search for JavaScript code that references an admin path.
4. Identify the leaked admin panel URL.
5. Navigate to the disclosed admin panel URL.
6. Delete user `carlos` to complete the exploit.

## Proof of Concept

**Leaked JavaScript in page source:**

```javascript
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-a1b2c3');
    adminPanelTag.innerText = 'Admin panel';
    topLinksTag.append(adminPanelTag);
}
```

**Direct access URL:**

```
https://TARGET.web-security-academy.net/admin-a1b2c3
```

The admin panel is fully accessible without authentication.

## Impact

- Information disclosure of sensitive admin URLs in client-side code.
- Complete administrative access without authentication.
- Unauthorized deletion or modification of user accounts.
- Demonstrates that security through obscurity is not a valid defense.

## Mitigation / Remediation

1. Implement server-side authentication and authorization on all admin endpoints.
2. Do not include sensitive URLs or admin logic in client-side JavaScript.
3. Apply role-based access control (RBAC) regardless of URL predictability.
4. Implement proper access control checks on every request to admin functionality.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely by inspecting page source |
| Attack Complexity | Low | Admin URL is leaked in JavaScript |
| Privileges Required | None | No authentication required |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact on the application |
| Confidentiality Impact | High | Access to all admin data |
| Integrity Impact | High | Ability to delete/modify users |
| Availability Impact | High | User accounts can be permanently deleted |
