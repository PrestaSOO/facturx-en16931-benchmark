# BR-CO-10 — How to Fix EN 16931 Error BR-CO-10 in Factur-X & ZUGFeRD

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-106 (LineTotalAmount), BT-131 (Invoice line net amount)
- **Schematron Rule:** `Header LineTotalAmount (BT-106) = Σ Line LineTotalAmount (BT-131)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-co-10) | [Français](https://facturx.prestasoo.com/fr/errors/br-co-10) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-co-10)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-CO-10 fails whenever the document-level Sum of Invoice line net amount (BT-106) does not strictly equal the sum of every individual line's LineTotalAmount (BT-131).

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-CO-10`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
