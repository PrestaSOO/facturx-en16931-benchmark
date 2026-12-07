# BR-61 — How to Fix EN 16931 Error BR-61 in Factur-X & ZUGFeRD

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-81 (Payment means type code), BT-84 (Payee IBANID), BG-17 (PayeePartyCreditorFinancialAccount)
- **Schematron Rule:** `If Payment means type code (BT-81) is 30 (Credit transfer) or 58 (SEPA credit transfer), Payee IBAN (BT-84) MUST be provided`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-61) | [Français](https://facturx.prestasoo.com/fr/errors/br-61) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-61)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-61 fails whenever Payment means type code (BT-81) is set to 30 (Credit transfer) or 58 (SEPA credit transfer) without including the seller's bank account IBAN in PayeePartyCreditorFinancialAccount / IBANID (BT-84).

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-61`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
