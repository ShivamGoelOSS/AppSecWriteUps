# Title: Exploiting API Endpoint Using Exposed Documentation

**Lab URL:** https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation

## Description

The application exposes its API documentation at a publicly accessible endpoint. The documentation reveals available API endpoints, including a user deletion endpoint. Since the API endpoints do not enforce proper authorization, an authenticated low-privilege user can invoke administrative API operations.

## Steps to Exploit

1. Log in with the provided credentials (`wiener:peter`).
2. Navigate to `/api` to discover the API documentation page.
3. Review the documentation and identify the user deletion endpoint.
4. Use the interactive documentation or craft a direct HTTP request to delete the target user.

## Proof of Concept

**API Documentation URL:**

```
https://TARGET.web-security-academy.net/api
```

**Delete user request:**

```
DELETE /api/user/carlos HTTP/1.1
Host: TARGET.web-security-academy.net
Cookie: session=YOUR_SESSION_TOKEN
```

The server processes the request and deletes user `carlos`.

## Impact

- Exposure of internal API structure and endpoints.
- Unauthorized access to administrative API operations.
- Deletion or modification of user accounts.
- Potential for full API abuse and data manipulation.

## Mitigation / Remediation

1. Restrict access to API documentation endpoints (require admin authentication or remove from production).
2. Implement proper authorization checks on all API endpoints.
3. Apply the principle of least privilege to API operations.
4. Use API gateway controls to enforce access policies.

## CVSS Score

**CVSS v3.1 Score: 8.8 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the API |
| Attack Complexity | Low | Documentation is publicly accessible |
| Privileges Required | Low | Attacker needs a valid low-privilege account |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact on the application |
| Confidentiality Impact | High | API structure and data exposed |
| Integrity Impact | High | Ability to delete user accounts |
| Availability Impact | High | User accounts can be permanently removed |
