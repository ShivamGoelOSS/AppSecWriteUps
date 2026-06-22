# Title: Business Logic Flaw — Excessive Trust in Client-Side Price Controls

**Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls

## Description

The application trusts client-side data for pricing. When a product is added to the cart, the price is sent as a parameter in the HTTP request. The server does not re-validate this price against the actual product price stored in the database, allowing an attacker to purchase items at an arbitrary price.

## Steps to Exploit

1. Log in with the provided credentials (`wiener:peter`). The account has $100.00 store credit.
2. Navigate to the product page for the "Lightweight l33t leather jacket" (priced at $1337.00).
3. Click **Add to cart** and intercept the request in Burp Suite.
4. Observe the `price` parameter in the request body (e.g., `price=133700` representing $1337.00 in cents).
5. Modify the `price` parameter to a very low value (e.g., `price=1` for $0.01).
6. Forward the request.
7. Navigate to the cart and observe the jacket is listed at $0.01.
8. Click **Place order** to complete the purchase.

## Proof of Concept

**Original request:**

```
productId=1&redir=PRODUCT&quantity=1&price=133700
```

**Modified request:**

```
productId=1&redir=PRODUCT&quantity=1&price=1
```

The cart shows the leather jacket at $0.01, and the order is successfully placed.

## Impact

- Purchase of products at arbitrary attacker-controlled prices.
- Significant financial loss to the business.
- Complete bypass of pricing controls.
- Violation of business logic integrity.

## Mitigation / Remediation

1. Never trust client-side data for business-critical values such as prices.
2. Retrieve product prices from the server-side database when processing cart operations.
3. Validate all order totals server-side before processing payment.
4. Implement server-side integrity checks for all financial transactions.

## CVSS Score

**CVSS v3.1 Score: 7.5 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the web interface |
| Attack Complexity | Low | Simple parameter manipulation |
| Privileges Required | Low | Attacker needs a user account |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact on the application's business logic |
| Confidentiality Impact | None | No data disclosure |
| Integrity Impact | High | Financial transaction integrity is violated |
| Availability Impact | None | No service disruption |
