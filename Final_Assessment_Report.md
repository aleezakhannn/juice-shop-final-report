# Final Assessment Report: OWASP Juice Shop Security Review

**Target:** OWASP Juice Shop (fictional training application), run in an isolated local VirtualBox lab
**Assessment dates:** 24 November - 10 December 2026
**Scope:** Own lab only, no external targets, synthetic data (see `vuln-lab-scope`)

## 1. Assessment Process

1. Mapped the application's attack surface (input fields and endpoints), rating each by risk.
2. Manually tested the highest-risk areas and verified 3 real vulnerabilities with evidence.
3. Mapped each verified vulnerability to the ISO/IEC 27001 Annex A control it relates to.
4. Edited the application's source code to fix 2 of the 3 vulnerabilities, then re-tested each exploit.

## 2. Findings, Control Mapping, and Remediation Status

| # | Finding | Type | Severity | ISO 27001 Control | Status |
|---|---|---|---|---|---|
| 1 | Login bypass via unsanitized query | SQL Injection | Critical | A.8.28 Secure coding | **Fixed** |
| 2 | Script execution via search box | Reflected XSS | High | A.8.28 Secure coding | Open |
| 3 | Script execution via search URL | DOM-Based XSS | High | A.8.26 Application security requirements | **Fixed** |

All 3 findings also relate to A.8.29 (Security testing in development and acceptance), since none were caught before release.

## 3. Remediation Detail

**Fixed — SQL Injection in Login:** the login query was rebuilt using parameterized replacements instead of string interpolation, so user input can no longer alter the SQL statement's structure. Re-tested with `' OR 1=1--`: login now fails as expected.

**Fixed — DOM-Based XSS in Search URL:** the search component's explicit sanitizer bypass (`bypassSecurityTrustHtml`) was removed, restoring Angular's default output encoding. Re-tested with the iframe payload in the URL: no longer executes.

**Open — Reflected XSS in Search Box:** not remediated in this round. The search field still reflects user input into the page without full sanitization when submitted through the on-page search box, as opposed to the URL parameter path, which is now fixed.

## 4. Recommendations

1. Apply the same sanitization fix to the search box submission path to close the remaining reflected XSS.
2. Build input validation and output encoding checks into the development process (A.8.28, A.8.29), so similar issues are caught before release.
3. Review the codebase for other uses of `bypassSecurityTrustHtml`; one additional instance was noted in product review rendering but was out of scope here.
4. Repeat this assessment periodically or after significant code changes.

## 5. Related Repositories

- [juice-shop-attack-surface](https://github.com/aleezakhannn/juice-shop-attack-surface): attack surface map
- [juice-shop-verified-findings](https://github.com/aleezakhannn/juice-shop-verified-findings): verified vulnerabilities with evidence
- [juice-shop-iso27001-risk-register](https://github.com/aleezakhannn/juice-shop-iso27001-risk-register): full control mapping with explanations
- [juice-shop-remediation](https://github.com/aleezakhannn/juice-shop-remediation): code changes and before/after evidence

## 6. Scope and Limitations

This assessment covered only the input areas identified as high-risk during attack surface mapping. It is not an exhaustive security audit. All testing was manual; no automated scanning tools were used. All activity was confined to an isolated local lab with synthetic data, per the Scope of Work in `vuln-lab-scope`.