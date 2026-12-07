# BR-FR-13 — How to Fix French Factur-X Error BR-FR-13 (Seller Endpoint BT-34)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-34 (Seller electronic address), BT-34-1 (schemeID: 0225 / EM)
- **Schematron Rule:** `French invoices MUST declare the Seller electronic address (BT-34) in SellerTradeParty/URIUniversalCommunication/URIID with a valid EAS schemeID`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-13) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-13) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-13)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-FR-13 (reported by Mustangproject as BR-FR-13_BT-34) fails when the Seller electronic address (BT-34) is missing from SellerTradeParty / URIUniversalCommunication / URIID.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-13`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
