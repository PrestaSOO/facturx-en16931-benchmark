# BR-FR-01 — How to Fix French Factur-X Error BR-FR-01 (Invoice Number Format & Length)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-1 (Invoice Number / ExchangedDocument ID)
- **Schematron Rule:** `BT-1 length must be <= 35 characters and contain only allowed identifier characters (no leading/trailing whitespace)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-01) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-01) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-01)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-FR-01 fails when the invoice number (BT-1 / ExchangedDocument/ID) exceeds the 35-character limit enforced by the French 2026–2027 reform (AFNOR XP Z12-012) or contains forbidden characters/spaces.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-01`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
