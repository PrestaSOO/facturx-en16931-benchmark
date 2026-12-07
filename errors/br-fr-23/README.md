# BR-FR-23 — How to Fix Missing French BT-23 Operation Category Code (B1 / S1 / M1 / B2)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-23 (BusinessProcessSpecifiedDocumentContextParameter), B1 / S1 / M1 / B2 / S2 / M2
- **Schematron Rule:** `French B2B Factur-X invoices must declare a valid French billing framework code in BT-23 (B1/S1/M1 or B2/S2/M2)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-23) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-23) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-23)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
Under France's 2026–2027 e-invoicing reform (AFNOR XP Z12-012), French B2B Factur-X invoices must declare the transaction category & payment status in BT-23 (B1 = goods, S1 = services, M1 = mixed; or B2/S2/M2 when already paid).

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-23`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
