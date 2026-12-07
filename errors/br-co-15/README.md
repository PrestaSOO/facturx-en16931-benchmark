# BR-CO-15 — How to Fix EN 16931 Error BR-CO-15 in Factur-X & ZUGFeRD

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-112 (GrandTotalAmount), BT-109 (TaxBasisTotalAmount), BT-110 (TaxTotalAmount)
- **Schematron Rule:** `GrandTotalAmount (BT-112) = TaxBasisTotalAmount (BT-109) + TaxTotalAmount (BT-110)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-co-15) | [Français](https://facturx.prestasoo.com/fr/errors/br-co-15) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-co-15)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-CO-15 fails when Invoice total with VAT (BT-112 / GrandTotalAmount) does not equal Invoice total without VAT (BT-109 / TaxBasisTotalAmount) plus Invoice total VAT amount (BT-110 / TaxTotalAmount) to the exact cent.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-CO-15`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
