# BR-AE-08 — How to Fix EN 16931 Error BR-AE-08 (VAT Reverse Charge — Category AE)

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-118 (CategoryCode = AE), BT-116 (BasisAmount), BT-121 (VATEX-EU-AE)
- **Schematron Rule:** `Reverse Charge (Category AE, 0%) requires Seller VAT ID, Buyer VAT ID, exact BasisAmount, and ExemptionReason/Code VATEX-EU-AE`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-ae-08) | [Français](https://facturx.prestasoo.com/fr/errors/br-ae-08) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-ae-08)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-AE-08 fails when a Reverse Charge (Category AE) VAT breakdown does not match the net sum of AE lines minus allowances, or when mandatory Reverse Charge metadata (Seller VAT ID, Buyer VAT ID, VATEX-EU-AE) is missing.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-AE-08`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
