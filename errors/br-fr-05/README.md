# BR-FR-05 — How to Fix French Factur-X Error BR-FR-05 (PMD, PMT, AAB)

- **Standard:** AFNOR XP Z12-012 (France 2026–2027)
- **Affected Business Terms:** BT-22 (IncludedNote Content), BT-21 (SubjectCode: PMD, PMT, AAB)
- **Schematron Rule:** `French B2B invoices MUST include three ram:IncludedNote blocks with SubjectCode PMD, PMT, and AAB (Code de commerce art. L441-9)`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-fr-05) | [Français](https://facturx.prestasoo.com/fr/errors/br-fr-05) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-fr-05)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
BR-FR-05 fails on French B2B Factur-X invoices when any of the three mandatory French Commercial Code (art. L441-9) notes is missing its exact UNCL 4451 SubjectCode: PMD (late payment penalties), PMT (€40 recovery fee), or AAB (early payment discount or its absence).

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-FR-05`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
