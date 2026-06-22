# Title: Business Logic Flaw — High-Level Logic Vulnerability via Negative Quantity

**Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level

## Description

The application does not validate that the quantity of items added to the cart is a positive number. By adding items with negative quantities, an attacker can generate a negative subtotal (effectively a credit) that offsets the price of expensive items, allowing them to be purchased for a fraction of the actual cost.

## Steps to Exploit

1. Log in with the provided credentials (`wiener:peter`). The account has $100.00 store credit.
2. Add the "Lightweight l33t leather jacket" to the cart (quantity: 1, price: $1337.00).
3. Add a different product with a **negative quantity** (e.g., `-30`) to generate a negative subtotal.
4. Intercept the request in Burp Suite and confirm the negative quantity is accepted.
5. Adjust quantities until the total cart price is positive but under $100.00.
6. Click **Place order** to complete the purchase.

## Proof of Concept

**Request to add negative quantity:**

```
productId=2&redir=PRODUCT&quantity=-30
```

**Cart summary after manipulation:**

| Product | Quantity | Price |
|---|---|---|
| Leather Jacket | 1 | $1337.00 |
| Other Product | -30 | -$1260.00 |
| **Total** | | **$77.00** |

The order is placed successfully for $77.00, well within the $100.00 store credit.

## Impact

- Purchase of expensive products for minimal cost.
- Significant financial loss to the business.
- Complete bypass of pricing and quantity validation.
- Exploitation of business logic assumptions about user input.

## Mitigation / Remediation

1. Validate that all quantity values are positive integers on the server side.
2. Reject requests with zero or negative quantities.
3. Validate total cart value before processing the order.
4. Implement server-side checks at every step of the purchase workflow.

## CVSS Score

**CVSS v3.1 Score: 7.5 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`

### CVSS Justification

| Metric | Value | Rationale |
|---|---|---|
| Attack Vector | Network | Exploitable remotely through the web interface |
| Attack Complexity | Low | Simple negative quantity manipulation |
| Privileges Required | Low | Attacker needs a user account |
| User Interaction | None | No victim interaction required |
| Scope | Unchanged | Impact on the application's business logic |
| Confidentiality Impact | None | No data disclosure |
| Integrity Impact | High | Financial transaction integrity is violated |
| Availability Impact | None | No service disruption |
