# Title: Server-Side Request Forgery (SSRF) Against the Local Server

**Lab URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost

## Description

The application is vulnerable to Server-Side Request Forgery (SSRF) in the stock check functionality. The `stockApi` parameter accepts a full URL that the server fetches on behalf of the user. An attacker can manipulate this parameter to make the server issue requests to internal services, including the admin panel running on `localhost`.

The legitimate request sends:

```
stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=1&storeId=1
```

By replacing this with `http://localhost/admin`, the attacker can access the administrative interface and perform privileged actions such as deleting users.

## Steps to Exploit

1. Navigate to any product page and click **Check stock**.
2. Intercept the request in Burp Suite.
3. Replace the `stockApi` parameter value with `http://localhost/admin`.
4. Forward the request and observe the admin panel HTML in the response.
5. Identify the user deletion URL in the response.
6. Send a second request with `stockApi=http://localhost/admin/delete?username=carlos`.
7. Observe that the user `carlos` is deleted.

## Proof of Concept

**Payload 1 — Access admin panel:**

```
stockApi=http://localhost/admin
```

**Payload 2 — Delete user:**

```
stockApi=http://localhost/admin/delete?username=carlos
```

## Impact

- Access to internal administrative interfaces.
- Unauthorized deletion or modification of user accounts.
- Bypass of network-level access controls.
- Potential for full application compromise through admin functionality.

## Mitigation / Remediation

1. Implement an allowlist of permitted URLs/domains for server-side requests.
2. Block requests to private/internal IP ranges (127.0.0.1, 10.x.x.x, 172.16-31.x.x, 192.168.x.x).
3. Disable unnecessary URL schemes (file://, gopher://, dict://).
4. Apply network segmentation to isolate internal services.

## CVSS Score

**CVSS v3.1 Score: 9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the stock check feature |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | None | No authentication needed |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact on the target server |
| Confidentiality Impact | High | Access to admin panel and internal data |
| Integrity Impact | High | Ability to delete users via admin panel |
| Availability Impact | High | User accounts can be permanently deleted |
