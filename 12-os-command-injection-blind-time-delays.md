# Title: Blind OS Command Injection Using Time Delays

**Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays

## Description

The application is vulnerable to blind OS command injection in the feedback submission functionality. The `email` parameter is passed to a shell command on the server. Unlike standard command injection, the command output is not returned in the response. However, the vulnerability can be confirmed using time-based techniques by injecting a `sleep` command and observing a delay in the server's response.

## Steps to Exploit

1. Navigate to the feedback submission page.
2. Fill in the feedback form with any values.
3. Submit the form and intercept the request in Burp Suite.
4. Modify the `email` parameter to inject a time delay command.
5. Forward the request.
6. Observe that the response is delayed by approximately 10 seconds, confirming command execution.

## Proof of Concept

**Payload (email parameter):**

```
email=test@test.com||sleep+10||
```

The `||` operator ensures that `sleep 10` executes regardless of the preceding command's exit status. The server response is delayed by 10 seconds, confirming blind command injection.

**Alternative payload:**

```
email=test@test.com%0asleep+10%0a
```

## Impact

- Confirmed arbitrary command execution on the server (blind).
- Can be escalated to exfiltrate data via out-of-band channels (DNS, HTTP).
- Full compromise of the underlying operating system.
- Potential for reverse shell establishment.
- Complete loss of confidentiality, integrity, and availability.

## Mitigation / Remediation

1. Use language-specific APIs that do not invoke a shell.
2. Implement strict server-side input validation using an allowlist approach.
3. Sanitize special characters (`;`, `|`, `&`, `\n`, backticks) from user input.
4. Apply the principle of least privilege to the application's OS user.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the feedback form |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | None | No authentication needed |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact on the target server |
| Confidentiality Impact | High | Command execution enables data exfiltration |
| Integrity Impact | High | Arbitrary system modification possible |
| Availability Impact | High | Can cause denial of service or system disruption |
