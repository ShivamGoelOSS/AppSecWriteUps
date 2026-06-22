# Title: JWT Authentication Bypass via Unverified Signature

**Lab URL:** https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-unverified-signature

## Description

The application uses JSON Web Tokens (JWT) for session management but does not verify the JWT signature on the server side. This allows an attacker to modify the token payload — specifically the `sub` (subject) claim — to impersonate any user, including the administrator, without invalidating the token.

## Steps to Exploit

1. Log in with the provided credentials (`wiener:peter`).
2. Inspect the session cookie — it contains a JWT.
3. Decode the JWT using Burp Suite's JWT editor or jwt.io.
4. Modify the `sub` claim from `wiener` to `administrator`.
5. Re-encode the JWT (the signature can remain unchanged since it is not verified).
6. Replace the session cookie with the modified JWT.
7. Navigate to `/admin`.
8. Delete user `carlos` to complete the exploit.

## Proof of Concept

**Original JWT payload:**

```json
{
  "iss": "portswigger",
  "sub": "wiener",
  "exp": 1234567890
}
```

**Modified JWT payload:**

```json
{
  "iss": "portswigger",
  "sub": "administrator",
  "exp": 1234567890
}
```

The server accepts the modified token without validating the signature, granting administrator access.

## Impact

- Complete authentication bypass via JWT manipulation.
- Privilege escalation to administrator.
- Unauthorized access to admin functionality.
- Ability to perform any action as any user.
- Complete compromise of the application's access control.

## Mitigation / Remediation

1. Always verify JWT signatures on the server side using a trusted library.
2. Use strong, randomly generated secret keys for HMAC-based JWTs.
3. Reject tokens with missing or invalid signatures.
4. Implement token expiration and refresh mechanisms.

## CVSS Score

**CVSS v3.1 Score: 8.8 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely by modifying the JWT cookie |
| Attack Complexity | Low | Simple token modification |
| Privileges Required | Low | Attacker needs a valid low-privilege account |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact on the application |
| Confidentiality Impact | High | Full access to admin data |
| Integrity Impact | High | Ability to delete users |
| Availability Impact | High | User accounts can be permanently deleted |
