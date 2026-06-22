# Title: CSRF Token Validation Bypass via HTTP Method Change

**Lab URL:** https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method

## Description

The application's email change functionality uses a CSRF token for protection. However, the token is only validated when the request is submitted via the POST method. When the same request is submitted via GET, the server processes it without any CSRF token validation.

An attacker can exploit this by crafting a CSRF attack that submits the email change request as a GET request, bypassing the CSRF protection entirely.

## Steps to Exploit

1. Log in with the provided credentials (`wiener:peter`).
2. Navigate to the account page and change the email address.
3. Intercept the request in Burp Suite — observe it is a POST request with a `csrf` token.
4. Attempt to change the method to GET and remove the CSRF token — observe the server accepts it.
5. Go to the exploit server and create a payload that triggers a GET request.
6. Click **Deliver exploit to victim**.

## Proof of Concept

**Malicious HTML page:**

```html
<img src="https://TARGET.web-security-academy.net/my-account/change-email?email=attacker@evil.com">
```

The `<img>` tag triggers a GET request to the email change endpoint. Since the server does not validate CSRF tokens on GET requests, the email is changed.

## Impact

- Bypass of CSRF protection mechanisms.
- Unauthorized modification of user account settings.
- Account takeover via email change followed by password reset.
- Undermines the security of the CSRF token implementation.

## Mitigation / Remediation

1. Enforce CSRF token validation regardless of the HTTP method (GET, POST, PUT, etc.).
2. Restrict state-changing operations to POST/PUT/PATCH methods only.
3. Reject GET requests to state-changing endpoints.
4. Implement `SameSite` cookie attributes as defense in depth.

## CVSS Score

**CVSS v3.1 Score: 6.5 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:H/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely via a crafted web page |
| Attack Complexity | Low | Simple method change bypasses protection |
| Privileges Required | None | Attacker does not need an account |
| User Interaction | Required | Victim must visit the malicious page while logged in |
| Scope | Unchanged | Impact remains within the application |
| Confidentiality Impact | None | No data is disclosed |
| Integrity Impact | High | Victim's account email is changed without consent |
| Availability Impact | None | No service disruption |
