# PDFA-XMP-FX — How to Fix Factur-X / ZUGFeRD XMP Metadata & Attachment Errors

- **Standard:** ISO 19005-3 (PDF/A-3 & Factur-X XMP)
- **Affected Business Terms:** fx:DocumentFileName (factur-x.xml), fx:ConformanceLevel (EN 16931), pdfaExtension:schemas
- **Schematron Rule:** `PDF/A-3 XMP metadata must declare the Factur-X / ZUGFeRD pdfaExtension schema, DocumentFileName='factur-x.xml', and exact ConformanceLevel`
- **Full Fix Guides:** [English](https://facturx.prestasoo.com/errors/pdfa-xmp-facturx) | [Français](https://facturx.prestasoo.com/fr/errors/pdfa-xmp-facturx) | [Deutsch](https://facturx.prestasoo.com/de/errors/pdfa-xmp-facturx)
- **Free Online Validator (Mustangproject 2.26, RAM-only):** https://facturx.prestasoo.com/free-validator

## Summary
Accounting software and Mustangproject fail to recognize an embedded XML invoice if the attachment is not named exactly 'factur-x.xml', if fx:ConformanceLevel lacks the required space ('EN 16931'), or if the pdfaExtension XMP schema is missing.

## Files in this folder
- `broken.txt` — Failing snippet that triggers `PDFA-XMP-FX`
- `fixed.txt` — Compliant snippet passing Mustangproject / EN 16931
