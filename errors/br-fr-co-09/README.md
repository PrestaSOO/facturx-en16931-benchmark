# BR-FR-CO-09 — How to Fix French Factur-X Error BR-FR-CO-09 (Already-Paid Invoice Due Date)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-23 (B2 / S2 / M2), BT-9 (DueDateDateTime), BT-113 (TotalPrepaidAmount)
- **Schematron Rule:** `When French BT-23 indicates an already-paid invoice (B2/S2/M2), DueDateDateTime (BT-9) must still be populated alongside TotalPrepaidAmount = GrandTotal`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-co-09) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-co-09) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-co-09)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-FR-CO-09_BT-23-3 fails on already-paid French e-commerce invoices (where BT-23 is B2, S2, or M2 and DuePayableAmount is 0.00) if DueDateDateTime (BT-9) was omitted.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-CO-09`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
