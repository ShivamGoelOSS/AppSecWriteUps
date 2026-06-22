# Title: Stored Cross-Site Scripting (XSS) in Blog Comment Functionality with No Encoding

**Lab URL:** https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded

## Description

The application is vulnerable to Stored Cross-Site Scripting (XSS) in the blog comment functionality. User-supplied input in the comment body is stored in the database and rendered directly into the HTML response without any encoding or sanitization.

When a comment is posted, it is persistently stored and displayed to every user who views the blog post. Since no output encoding is applied, an attacker can inject arbitrary JavaScript that executes automatically for all visitors.

## Steps to Exploit

1. Navigate to any blog post on the application.
2. Scroll down to the comment section.
3. Fill in the comment form with the following values:
   - **Comment:** `<script>alert(1)</script>`
   - **Name:** Any value
   - **Email:** `test@test.com`
   - **Website:** (leave blank)
4. Click **Post Comment**.
5. Observe that the page reloads and the injected script executes, displaying an alert popup.
6. Navigate away and return to the blog post to confirm the script executes on every page load.

## Proof of Concept

**Payload (Comment field):**

```html
<script>alert(1)</script>
```

**Stored HTML rendered on the blog post:**

```html
<p><script>alert(1)</script></p>
```

## Impact

- Persistent execution of arbitrary JavaScript for all users viewing the blog post.
- Session hijacking and cookie theft at scale.
- Phishing attacks through injected fake login forms.
- Potential worm-like propagation if the script auto-posts comments.
- Defacement of the web page for all visitors.
- Greater severity than reflected XSS due to persistence.

## Mitigation / Remediation

1. HTML-encode all user-supplied input before storing and rendering it.
2. Implement Content Security Policy (CSP) headers to restrict script execution.
3. Use context-aware output encoding (HTML, JavaScript, URL, CSS).
4. Sanitize input on the server side using an allowlist approach.

## CVSS Score

**CVSS v3.1 Score: 6.1 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:L/I:L/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely by posting a comment |
| Attack Complexity | Low | No special conditions required |
| Privileges Required | Low | Attacker needs ability to post comments |
| User Interaction | None | Payload executes automatically on page load |
| Scope | Changed | JavaScript executes in other users' browser contexts |
| Confidentiality Impact | Low | Potential cookie/session data theft |
| Integrity Impact | Low | Page content can be modified for all viewers |
| Availability Impact | None | No service disruption |
