# Title: Reflected Cross-Site Scripting (XSS) in Search Functionality with No Encoding

**Lab URL:** https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded

## Description

The application is vulnerable to Reflected Cross-Site Scripting (XSS) in the search functionality. User-supplied input in the search query parameter is reflected directly into the HTML response without any encoding or sanitization.

When a user submits a search term, the application renders it back in the page within an HTML context:

```html
<h1>0 search results for 'USER_INPUT'</h1>
```

Since no output encoding is applied, an attacker can inject arbitrary HTML and JavaScript that will execute in the victim's browser.

## Steps to Exploit

1. Navigate to the application's home page.
2. Locate the search functionality.
3. Enter the following payload in the search box: `<script>alert(1)</script>`
4. Submit the search.
5. Observe that the browser executes the injected JavaScript, displaying an alert popup.

## Proof of Concept

**Payload:**

```html
<script>alert(1)</script>
```

**Reflected HTML:**

```html
<h1>0 search results for '<script>alert(1)</script>'</h1>
```

The browser parses the injected `<script>` tag and executes the JavaScript code.

## Impact

- Execution of arbitrary JavaScript in the victim's browser.
- Session hijacking through cookie theft.
- Phishing attacks via injected content.
- Defacement of the web page for targeted users.
- Potential for further exploitation such as keylogging or credential harvesting.

## Mitigation / Remediation

1. HTML-encode all user-supplied input before reflecting it in the response.
2. Implement Content Security Policy (CSP) headers to restrict script execution.
3. Use context-aware output encoding (HTML, JavaScript, URL, CSS).
4. Validate and sanitize all input on the server side.

## CVSS Score

**CVSS v3.1 Score: 6.1 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely via a crafted URL |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | None | No authentication needed |
| User Interaction | Required | Victim must click a malicious link |
| Scope | Changed | JavaScript executes in the victim's browser context |
| Confidentiality Impact | Low | Potential cookie/session data theft |
| Integrity Impact | Low | Page content can be modified |
| Availability Impact | None | No service disruption |
