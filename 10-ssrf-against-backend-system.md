# Title: Server-Side Request Forgery (SSRF) Against a Back-End System

**Lab URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system

## Description

The application is vulnerable to SSRF in the stock check functionality. The server can be used to scan and access internal back-end systems that are not directly reachable from the internet. An admin interface exists on an internal host in the `192.168.0.X` range on port 8080.

## Steps to Exploit

1. Navigate to any product page and click **Check stock**.
2. Intercept the request in Burp Suite.
3. Use Burp Intruder to brute-force the last octet of the IP address:
   - Set the `stockApi` parameter to: `http://192.168.0.§1§:8080/admin`
   - Configure a numeric payload from 1 to 255.
4. Run the attack and identify the IP that returns a `200 OK` response (e.g., `192.168.0.28`).
5. Send a request with `stockApi=http://192.168.0.28:8080/admin/delete?username=carlos`.
6. Observe that the user `carlos` is deleted.

## Proof of Concept

**Payload 1 — Scan internal network (Intruder):**

```
stockApi=http://192.168.0.§1§:8080/admin
```

**Payload 2 — Delete user (after discovering the IP):**

```
stockApi=http://192.168.0.28:8080/admin/delete?username=carlos
```

## Impact

- Discovery and access to internal back-end systems.
- Unauthorized access to administrative interfaces on internal hosts.
- Bypass of network segmentation and firewall rules.
- Unauthorized deletion or modification of user accounts.

## Mitigation / Remediation

1. Implement an allowlist of permitted URLs/domains for server-side requests.
2. Block requests to private/internal IP ranges.
3. Apply network segmentation to isolate internal services.
4. Use authentication on all internal administrative interfaces.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the stock check feature |
| Attack Complexity | Low | Simple brute-force of IP range |
| Privileges Required | None | No authentication needed |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact on internal back-end systems |
| Confidentiality Impact | High | Access to internal admin panel |
| Integrity Impact | High | Ability to delete users |
| Availability Impact | High | User accounts can be permanently deleted |
