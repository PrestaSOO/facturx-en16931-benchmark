# BR-E-08 — How to Fix EN 16931 Error BR-E-08 / BR-E-10 (VAT Exempt — Category E)

- **Standard:** EN 16931-1 (CII D22B)
- **Affected Business Terms:** BT-118 (CategoryCode = E), BT-120 (ExemptionReason), BT-116 (BasisAmount)
- **Schematron Rule:** `VAT-exempt supply (Category E, 0%) requires exact BasisAmount (BT-116) and a mandatory ExemptionReason (BT-120) such as Art. 293 B du CGI or § 19 UStG`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/br-e-08) | [Français](https://facturx.prestasoo.com/fr/errors/br-e-08) | [Deutsch](https://facturx.prestasoo.com/de/errors/br-e-08)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
Category E (VAT exempt, 0% — used by French micro-entreprises under Art. 293 B du CGI and German Kleinunternehmer under § 19 UStG) fails validation when BasisAmount (BT-116) mismatches Category E lines or when the mandatory ExemptionReason (BT-120) is omitted.

## Files in this folder
- `broken.xml` — Failing snippet that triggers `BR-E-08`
- `fixed.xml` — Compliant snippet passing Mustangproject / EN 16931
