# BR-FR-10 — How to Fix French Factur-X Error BR-FR-10 (Missing / Invalid SIREN)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-30 (Seller Legal ID / SIREN), BT-47 (Buyer Legal ID / SIREN)
- **Schematron Rule:** `French Seller (and French B2B Buyer) must carry a valid 9-digit SIREN (schemeID='0002') passing Luhn checksum`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-10) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-10) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-10)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-FR-10 fails when a French seller (BT-30) or French B2B buyer (BT-47) is missing a valid 9-digit SIREN under ISO 6523 schemeID='0002', or when the SIREN fails the Luhn checksum or disagrees with the French VAT number.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-10`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
