# Title: Server-Side Parameter Pollution in Password Reset Query String

**Lab URL:** https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string

## Description

The application is vulnerable to server-side parameter pollution in the password reset functionality. When a user submits a password reset request, the `username` parameter is incorporated into a server-side API request. By injecting additional query string parameters using URL-encoded delimiters (`%26` for `&` and `%23` for `#`), an attacker can manipulate the internal API request to leak sensitive data such as password reset tokens.

## Steps to Exploit

1. Navigate to the **Forgot password** page.
2. Submit `administrator` as the username and intercept the request in Burp Suite.
3. Inject a URL-encoded truncation character to probe the API:
   ```
   username=administrator%23
   ```
4. Observe the error response to understand the server-side API parameter structure.
5. Inject an additional parameter to override the response field:
   ```
   username=administrator%26field=token
   ```
6. The response leaks the password reset token.
7. Use the leaked token to reset the administrator's password.
8. Log in as `administrator` and delete user `carlos`.

## Proof of Concept

**Payload to leak reset token:**

```
username=administrator%26field=token
```

This injects `&field=token` into the server-side API request, causing the server to return the password reset token instead of the default response.

**Password reset using leaked token:**

```
/forgot-password?reset_token=LEAKED_TOKEN&new-password=hacked
```

## Impact

- Leakage of password reset tokens.
- Account takeover of any user, including administrators.
- Bypass of authentication controls.
- Full application compromise via admin access.

## Mitigation / Remediation

1. Validate and sanitize all user inputs before incorporating them into server-side API requests.
2. URL-encode or reject special characters (`&`, `#`, `=`) in user input.
3. Use parameterized API calls instead of string concatenation.
4. Implement rate limiting on password reset functionality.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the password reset form |
| Attack Complexity | Low | Simple parameter injection |
| Privileges Required | None | No authentication needed |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact on the application |
| Confidentiality Impact | High | Password reset tokens leaked |
| Integrity Impact | High | Administrator password can be reset |
| Availability Impact | High | Admin can delete users after takeover |
