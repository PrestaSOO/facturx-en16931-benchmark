# BR-25 — How to Fix EN 16931 Error BR-25 (Invalid Invoice Line Item Name or Quantity)

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-153 (Item Name), BT-129 (Invoiced Quantity), BT-146 (Item Net Price)
- **Schematron Rule:** `Every invoice line (BG-25) must contain a non-empty Item Name (BT-153), a valid BilledQuantity with UN/ECE unitCode (e.g. C62), and a non-negative net price`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-25) | [Français](https://facturx.prestasoo.com/fr/errors/br-25) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-25)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-25 (and sibling line rules BR-22/23/27) fails when an e-commerce invoice line has an empty product/fee name (BT-153), a missing UN/ECE Rec 20 unitCode (such as C62), a zero quantity, or a negative item net price (BT-146).

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-25`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
