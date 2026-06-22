# Title: Broken Brute-Force Protection via IP Block Reset on Successful Login

**Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block

## Description

The application implements brute-force protection by blocking an IP address after a number of consecutive failed login attempts. However, the failed attempt counter resets upon a successful login. An attacker can exploit this by interleaving valid login attempts (using known credentials) with brute-force guesses for the target account, preventing the lockout from triggering.

## Steps to Exploit

1. Confirm that the application locks out the IP after 3 consecutive failed attempts.
2. Prepare a credential list that alternates between a known valid login (`wiener:peter`) and password guesses for `carlos`:
   ```
   wiener:peter
   carlos:123456
   wiener:peter
   carlos:password
   wiener:peter
   carlos:12345678
   ...
   ```
3. Use Burp Intruder in Pitchfork mode with two payload sets (usernames and passwords).
4. Run the attack.
5. Identify the request for `carlos` that returns a `302` redirect (successful login).
6. Log in with the discovered password.

## Proof of Concept

**Attack structure (alternating requests):**

```
POST /login  username=wiener&password=peter        → 302 (success, resets counter)
POST /login  username=carlos&password=123456       → 200 (failed, counter=1)
POST /login  username=wiener&password=peter        → 302 (success, resets counter)
POST /login  username=carlos&password=password     → 200 (failed, counter=1)
...
POST /login  username=carlos&password=<CORRECT>    → 302 (success!)
```

The counter never reaches 3 consecutive failures because valid logins reset it.

## Impact

- Bypass of brute-force protection mechanisms.
- Credential discovery for target user accounts.
- Unauthorized access to user accounts.
- Undermines the effectiveness of rate limiting and lockout controls.

## Mitigation / Remediation

1. Track failed login attempts per account, not per IP or session.
2. Do not reset the failed attempt counter on successful logins from the same IP.
3. Implement CAPTCHAs after a threshold of failed attempts.
4. Use exponential backoff for rate limiting.

## CVSS Score

**CVSS v3.1 Score: 7.5 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the login form |
| Attack Complexity | Low | Simple alternation of credentials bypasses protection |
| Privileges Required | None | Attacker needs a valid low-privilege account |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact remains within the application |
| Confidentiality Impact | High | Discovery of user credentials |
| Integrity Impact | None | No direct data modification |
| Availability Impact | None | No service disruption |
