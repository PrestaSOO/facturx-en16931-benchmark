# BR-K-08 — How to Fix EN 16931 Error BR-K-08 (Intra-Community Supply Category K)

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-118 (CategoryCode = K), BT-31 (Seller VAT ID), BT-48 (Buyer VAT ID), BT-121 (VATEX-EU-IC)
- **Schematron Rule:** `Intra-Community supply (Category K, 0%) requires Seller EU VAT ID, Buyer EU VAT ID, and exemption reason/code (VATEX-EU-IC)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-k-08) | [Français](https://facturx.prestasoo.com/fr/errors/br-k-08) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-k-08)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
Category K (VAT exempt for EEA intra-Community supply of goods, 0%) fails Schematron validation if the taxable basis mismatches Category K lines, or if Seller VAT ID (BT-31), Buyer EU VAT ID (BT-48), or ExemptionReasonCode (VATEX-EU-IC) is missing.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-K-08`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
