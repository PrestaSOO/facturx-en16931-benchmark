# PDFA-3B-ICC — How to Fix PDF/A-3b Validation Failure (Missing sRGB OutputIntent & Fonts)

- **Standard:** ISO 19005-3 (PDF/A-3 & Factur-X XMP)
- **Affected Business Terms:** ISO 19005-3 §6.2.4 (OutputIntent), sRGB ICC Profile, Embedded Fonts
- **Schematron Rule:** `A valid Factur-X / ZUGFeRD PDF must conform to ISO 19005-3 (PDF/A-3b or 3u) with embedded fonts and a DeviceRGB / sRGB OutputIntent`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/pdfa-output-intent) | [Français](https://facturx.prestasoo.com/fr/errors/pdfa-output-intent) | [Deutsch](https://facturx.prestasoo.com/de/errors/pdfa-output-intent)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
Even when factur-x.xml is 100% valid EN 16931, Mustangproject and veraPDF reject the PDF container if it is a plain PDF 1.7 file (from TCPDF, Dompdf, mPDF, or raw Chrome print) lacking an ISO 19005-3 sRGB OutputIntent and embedded fonts.

## Files in this folder
- `broken.txt` — Failing snippet that triggers `PDFA-3B-ICC`
- `fixed.txt` — Compliant snippet passing Mustangproject / EN 16931
