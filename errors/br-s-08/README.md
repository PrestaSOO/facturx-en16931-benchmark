# BR-S-08 — How to Fix EN 16931 Error BR-S-08 (Standard VAT Basis Mismatch)

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-116 (BasisAmount), BT-131 (LineTotalAmount), BT-92 (Document Allowance)
- **Schematron Rule:** `For each Standard-rated (S) VAT breakdown, BasisAmount (BT-116) = sum(LineNetAmount with same rate) - allowances + charges`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-s-08) | [Français](https://facturx.prestasoo.com/fr/errors/br-s-08) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-s-08)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-S-08 fails when the taxable basis (BT-116 / BasisAmount) in a Standard-rated (Category S) VAT breakdown does not equal the sum of all Category S line net amounts at that exact rate minus document-level allowances plus document-level charges.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-S-08`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
