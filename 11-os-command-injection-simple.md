# Title: OS Command Injection in Product Stock Check Functionality

**Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-simple

## Description

The application is vulnerable to OS command injection in the product stock check functionality. The `storeId` parameter is passed directly to a shell command on the server without any sanitization or validation. An attacker can inject arbitrary OS commands using shell metacharacters such as the pipe (`|`) operator.

## Steps to Exploit

1. Navigate to any product page on the application.
2. Click **Check stock** and intercept the request in Burp Suite.
3. Locate the `storeId` parameter in the POST body.
4. Append a command injection payload using the pipe operator: `1|whoami`
5. Forward the request.
6. Observe that the response contains the output of the `whoami` command.

## Proof of Concept

**Payload:**

```
productId=1&storeId=1|whoami
```

**Response contains:**

```
peter-cXaK91
```

This confirms that the injected command was executed on the server.

## Impact

- Arbitrary command execution on the server.
- Full compromise of the underlying operating system.
- Data exfiltration and credential theft.
- Lateral movement to other systems on the network.
- Complete loss of confidentiality, integrity, and availability.

## Mitigation / Remediation

1. Use language-specific APIs that do not invoke a shell (e.g., `subprocess.run()` with a list argument in Python).
2. Implement strict server-side input validation using an allowlist of permitted characters.
3. Apply the principle of least privilege to the application's OS user.
4. Implement application-level firewalls and monitoring for command injection patterns.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through a web request |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | None | No authentication needed |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact on the target server |
| Confidentiality Impact | High | Arbitrary file read and data access |
| Integrity Impact | High | Arbitrary file write and system modification |
| Availability Impact | High | System processes can be terminated |
