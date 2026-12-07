# BR-CO-25 — How to Fix EN 16931 Error BR-CO-25 in Factur-X & ZUGFeRD

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-115 (DuePayableAmount), BT-9 (DueDateDateTime), BT-20 (PaymentTerms Description)
- **Schematron Rule:** `If DuePayableAmount (BT-115) > 0, then Payment Due Date (BT-9) OR Payment Terms (BT-20) MUST be present`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-co-25) | [Français](https://facturx.prestasoo.com/fr/errors/br-co-25) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-co-25)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-CO-25 triggers whenever the Amount due for payment (BT-115 / DuePayableAmount) is greater than zero, yet neither a Payment due date (BT-9) nor Payment terms text (BT-20) appears inside SpecifiedTradePaymentTerms.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-CO-25`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
