# BR-CO-14 — How to Fix EN 16931 Error BR-CO-14 in Factur-X & ZUGFeRD

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-110 (TaxTotalAmount), BT-117 (VAT category tax amount), BG-23 (ApplicableTradeTax)
- **Schematron Rule:** `TaxTotalAmount (BT-110) = Σ ApplicableTradeTax/CalculatedAmount (BT-117)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-co-14) | [Français](https://facturx.prestasoo.com/fr/errors/br-co-14) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-co-14)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-CO-14 fails when the document-level Invoice total VAT amount (BT-110 / TaxTotalAmount) does not equal the exact sum of every VAT breakdown's CalculatedAmount (BT-117) across BG-23.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-CO-14`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
