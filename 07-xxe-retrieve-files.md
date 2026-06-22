# Title: XML External Entity (XXE) Injection to Retrieve Server Files

**Lab URL:** https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files

## Description

The application is vulnerable to XML External Entity (XXE) injection in the "Check stock" functionality. The XML parser processes user-supplied XML input with external entity processing enabled, allowing an attacker to define external entities that reference local files on the server.

The stock check feature accepts XML input in the following format:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<stockCheck><productId>1</productId><storeId>1</storeId></stockCheck>
```

By injecting a malicious DTD with an external entity pointing to a local file, an attacker can read arbitrary files from the server's filesystem.

## Steps to Exploit

1. Navigate to any product page on the application.
2. Click **Check stock** and intercept the request in Burp Suite.
3. Observe the XML body in the request.
4. Modify the XML to include an external entity declaration referencing `/etc/passwd`.
5. Replace a data field with the entity reference.
6. Forward the request and observe the file contents in the response.

## Proof of Concept

**Payload:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY xxe SYSTEM "file:///etc/passwd"> ]>
<stockCheck><productId>&xxe;</productId><storeId>1</storeId></stockCheck>
```

The response contains the contents of `/etc/passwd`, confirming arbitrary file read.

## Impact

- Arbitrary file read on the server.
- Exposure of sensitive system files (e.g., `/etc/passwd`, configuration files).
- Potential disclosure of application source code and credentials.
- May be chained with SSRF for further internal network exploitation.
- Complete loss of confidentiality of server-side data.

## Mitigation / Remediation

1. Disable external entity processing and DTD processing in the XML parser.
2. Use less complex data formats such as JSON where possible.
3. Patch and upgrade XML parsing libraries to the latest versions.
4. Implement server-side input validation for XML content.

## CVSS Score

**CVSS v3.1 Score: 7.5 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the stock check feature |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | None | No authentication needed |
| User Interaction | None | No user action required |
| Scope | Unchanged | Impact remains within the server |
| Confidentiality Impact | High | Arbitrary file read on the server |
| Integrity Impact | None | No modification of data |
| Availability Impact | None | No service disruption observed |
