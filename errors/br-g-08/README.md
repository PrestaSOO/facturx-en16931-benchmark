# BR-G-08 — How to Fix EN 16931 Error BR-G-08 (Export Outside EU — Category G)

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-118 (CategoryCode = G), BT-31 (Seller VAT ID), BT-121 (VATEX-EU-G)
- **Schematron Rule:** `Export outside the EU (Category G, 0%) requires Seller VAT ID (BT-31), exact BasisAmount (BT-116), and VATEX-EU-G exemption reason`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-g-08) | [Français](https://facturx.prestasoo.com/fr/errors/br-g-08) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-g-08)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
Category G (Free export item, tax not charged — 0% for buyers in CH, UK, US, CA, etc.) fails validation when BasisAmount mismatches Category G lines, Seller VAT ID (BT-31) is missing, or ExemptionReasonCode VATEX-EU-G is omitted.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-G-08`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
