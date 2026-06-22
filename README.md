# PortSwigger Web Security Academy — Lab Writeups

This repository contains technical writeups for 24 PortSwigger Web Security Academy labs across 12 vulnerability categories.

Each writeup follows a standardized format: **Title → Description → Steps to Exploit → Proof of Concept → Impact → Mitigation/Remediation → CVSS Score & Justification**.

## Labs Covered

| # | Category | Lab | CVSS |
|---|---|---|---|
| 1 | SQL Injection | Retrieve hidden data | 5.3 (Medium) |
| 2 | SQL Injection | Login bypass | 7.5 (High) |
| 3 | SQL Injection | Oracle database version (UNION) | 5.3 (Medium) |
| 4 | XSS | Reflected XSS (nothing encoded) | 6.1 (Medium) |
| 5 | XSS | Stored XSS (nothing encoded) | 6.1 (Medium) |
| 6 | CSRF | No defenses | 6.5 (Medium) |
| 7 | CSRF | Token depends on request method | 6.5 (Medium) |
| 8 | CSRF | Token depends on being present | 6.5 (Medium) |
| 9 | XXE | Retrieve files | 7.5 (High) |
| 10 | XXE | Perform SSRF | 9.1 (Critical) |
| 11 | SSRF | Against localhost | 9.8 (Critical) |
| 12 | SSRF | Against backend system | 9.8 (Critical) |
| 13 | OS Command Injection | Simple | 9.8 (Critical) |
| 14 | OS Command Injection | Blind with time delays | 9.8 (Critical) |
| 15 | Access Control | Unprotected admin functionality | 9.8 (Critical) |
| 16 | Access Control | Unpredictable URL | 9.8 (Critical) |
| 17 | Authentication | 2FA simple bypass | 6.5 (Medium) |
| 18 | Authentication | Broken brute-force, IP block | 7.5 (High) |
| 19 | Business Logic | Client-side controls | 7.5 (High) |
| 20 | Business Logic | High-level logic flaw | 7.5 (High) |
| 21 | JWT | Unverified signature | 8.8 (High) |
| 22 | API Testing | Exploiting documentation | 8.8 (High) |
| 23 | API Testing | Server-side parameter pollution | 9.8 (Critical) |
| 24 | SSTI | Basic template injection | 9.8 (Critical) |
