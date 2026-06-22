# Title: Two-Factor Authentication (2FA) Simple Bypass via Direct Navigation

**Lab URL:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass

## Description

The application implements two-factor authentication (2FA) but fails to enforce it properly. After entering valid credentials on the first login page, the server sets a fully authenticated session before the user completes the 2FA step. An attacker who knows the victim's credentials can bypass the 2FA verification page by simply navigating directly to a post-login page.

## Steps to Exploit

1. Log in with the victim's credentials: `carlos:montoya`.
2. The application redirects to the 2FA verification page (`/login2`).
3. Do **not** enter the verification code.
4. Manually navigate to `/my-account` in the browser's address bar.
5. Observe that the application displays the account page for `carlos`, bypassing 2FA.

## Proof of Concept

**Step 1:** POST to `/login` with `username=carlos&password=montoya` → Redirects to `/login2`

**Step 2:** Instead of submitting the 2FA code, navigate directly to:

```
https://TARGET.web-security-academy.net/my-account
```

The application grants full access without 2FA verification.

## Impact

- Complete bypass of two-factor authentication.
- Unauthorized access to user accounts if credentials are compromised.
- Renders the 2FA security control ineffective.
- Violation of defense-in-depth principles.

## Mitigation / Remediation

1. Do not fully authenticate the session until both factors are verified.
2. Use a server-side state flag to track 2FA completion status.
3. Enforce 2FA verification on every request until the process is complete.
4. Invalidate partial authentication sessions after a timeout period.

## CVSS Score

**CVSS v3.1 Score: 6.5 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the web interface |
| Attack Complexity | Low | Simple URL navigation bypasses 2FA |
| Privileges Required | Low | Attacker needs valid credentials (first factor) |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact remains within the application |
| Confidentiality Impact | High | Full access to the victim's account |
| Integrity Impact | None | No data modification demonstrated |
| Availability Impact | None | No service disruption |
