# BR-FR-12 — How to Fix French Factur-X Error BR-FR-12 (Buyer Endpoint BT-49)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-49 (Buyer electronic address), BT-49-1 (schemeID: 0225 / EM)
- **Schematron Rule:** `French B2B invoices MUST declare the Buyer electronic address (BT-49) in BuyerTradeParty/URIUniversalCommunication/URIID with a valid EAS schemeID`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-12) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-12) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-12)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-FR-12 (reported by Mustangproject as BR-FR-12_BT-49) fails when the Buyer electronic address (BT-49) is missing from BuyerTradeParty / URIUniversalCommunication / URIID.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-12`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
