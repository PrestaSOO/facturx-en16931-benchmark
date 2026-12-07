# BR-CO-13 — How to Fix EN 16931 Error BR-CO-13 in Factur-X & ZUGFeRD

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-109 (TaxBasisTotalAmount), BT-106 (LineTotalAmount), BT-107 (AllowanceTotalAmount), BT-108 (ChargeTotalAmount)
- **Schematron Rule:** `TaxBasisTotalAmount (BT-109) = LineTotalAmount (BT-106) - AllowanceTotalAmount (BT-107) + ChargeTotalAmount (BT-108)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-co-13) | [Français](https://facturx.prestasoo.com/fr/errors/br-co-13) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-co-13)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-CO-13 fails when Invoice total without VAT (BT-109 / TaxBasisTotalAmount) does not equal LineTotalAmount (BT-106) minus document-level allowances (BT-107) plus document-level charges (BT-108).

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-CO-13`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
