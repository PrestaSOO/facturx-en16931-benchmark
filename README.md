# Factur-X, ZUGFeRD 2.3 & EN 16931 Open Error Reference + 2026 E-Commerce Benchmark

Open technical reference and empirical December 2026 compliance dataset published by **PrestaSOO ([DocuCompliance](https://facturx.prestasoo.com/free-validator))**.

- **Free Online Factur-X / ZUGFeRD Validator (Mustangproject 2.26 + veraPDF, RAM-only, 0 storage):** https://facturx.prestasoo.com/free-validator
- **Free Factur-X / ZUGFeRD PDF/A-3b Invoice Generator:** https://facturx.prestasoo.com/free-generator
- **2026 E-Commerce Benchmark (EN / FR / DE):** [EN](https://facturx.prestasoo.com/benchmark) · [FR](https://facturx.prestasoo.com/fr/benchmark) · [DE](https://facturx.prestasoo.com/de/benchmark)
- **Full 21-Error Reference Hub (EN / FR / DE):** [EN](https://facturx.prestasoo.com/errors) · [FR](https://facturx.prestasoo.com/fr/errors) · [DE](https://facturx.prestasoo.com/de/errors)

---

## 2026 E-Commerce Compliance Benchmark Summary (December 2026)

Tested using **Mustangproject CLI 2.26.0 + veraPDF (ISO 19005-3)** against default exports from **PrestaShop 8.2.9 / 9.2.1**, **WooCommerce 11.3.1 (HPOS)**, and **Shopify (Admin API 2026-10)**:

- **Native pass rate:** **0 / 3 platforms (0%)** emit valid ISO 19005-3 PDF/A-3b with embedded EN 16931 `factur-x.xml` out of the box.
- **Machine-readable datasets:** [JSON](./benchmark/2026-ecommerce-facturx-benchmark.json) · [CSV](./benchmark/2026-ecommerce-facturx-benchmark.csv)

| Criterion | PrestaShop 8/9 (Native) | WooCommerce 11 HPOS (Native) | Shopify (Native) | DocuCompliance |
| --- | --- | --- | --- | --- |
| ISO 19005-3 PDF/A-3b Container (veraPDF) | Fail (TCPDF outputs PDF 1.7, no sRGB ICC) | None (no built-in PDF generator) | Fail (HTML/browser PDF 1.7) | Pass (PDF/A-3b + sRGB OutputIntent) |
| Embedded factur-x.xml + XMP ConformanceLevel | Missing | Missing | Missing | Pass (CII D22B EN 16931 + XMP) |
| EN 16931 Rounding & Totals (BR-CO-10..25) | At risk (order_details.tax_rate = 0.000 legacy rows) | At risk (negative fee_lines, cent drift) | At risk (discount_allocations double-subtraction) | Validated 0-error before delivery |
| France 2026–2027 XP Z12-012 (SIREN, BT-23, PMD/PMT/AAB) | Missing | Missing (fragmented VAT/SIREN meta keys) | Missing (no native SIREN / EU VAT fields) | Pass (Auto-enforced for FR sellers) |
| Germany ZUGFeRD 2.3 / EN 16931 (B2B Mandate) | Missing | Missing | Missing | Pass (Mustangproject 2.26 verified) |
| Gap-Free Sequential Numbering | Partial (order vs invoice gaps on cancellation) | Fail (WordPress post IDs have gaps) | Fail (order #1001 is not a tax invoice series) | Pass (Strict PostgreSQL serializable sequence) |
| 1-Click EN 16931 Credit Notes (TypeCode 381) | Visual PDF slip only (no CII 381 XML) | None natively | Refund receipt only (no 381 XML) | Pass (Positive amounts + BT-25 reference) |
| 10-Year Accountant Export (ZIP + SHA-256) | Manual PDF export only | Requires custom scripts/plugins | Manual CSV only | Pass (PDF/A-3b + XML + CSV + SHA-256) |

---

## 21 EN 16931, AFNOR XP Z12-012 & PDF/A-3 Validation Errors (Broken vs. Fixed)

Machine-readable index: [errors/index.json](./errors/index.json)

| Code | Standard | Category | Broken vs Fixed | Full Guide (EN / FR / DE) |
| --- | --- | --- | --- | --- |
| `BR-CO-15` | EN 16931-1 (CII D22B) | arithmetic | [Folder](./errors/br-co-15) | [EN](https://facturx.prestasoo.com/errors/br-co-15) · [FR](https://facturx.prestasoo.com/fr/errors/br-co-15) · [DE](https://facturx.prestasoo.com/de/errors/br-co-15) |
| `BR-CO-10` | EN 16931-1 (CII D22B) | arithmetic | [Folder](./errors/br-co-10) | [EN](https://facturx.prestasoo.com/errors/br-co-10) · [FR](https://facturx.prestasoo.com/fr/errors/br-co-10) · [DE](https://facturx.prestasoo.com/de/errors/br-co-10) |
| `BR-CO-13` | EN 16931-1 (CII D22B) | arithmetic | [Folder](./errors/br-co-13) | [EN](https://facturx.prestasoo.com/errors/br-co-13) · [FR](https://facturx.prestasoo.com/fr/errors/br-co-13) · [DE](https://facturx.prestasoo.com/de/errors/br-co-13) |
| `BR-CO-14` | EN 16931-1 (CII D22B) | arithmetic | [Folder](./errors/br-co-14) | [EN](https://facturx.prestasoo.com/errors/br-co-14) · [FR](https://facturx.prestasoo.com/fr/errors/br-co-14) · [DE](https://facturx.prestasoo.com/de/errors/br-co-14) |
| `BR-CO-25` | EN 16931-1 (CII D22B) | payment | [Folder](./errors/br-co-25) | [EN](https://facturx.prestasoo.com/errors/br-co-25) · [FR](https://facturx.prestasoo.com/fr/errors/br-co-25) · [DE](https://facturx.prestasoo.com/de/errors/br-co-25) |
| `BR-FR-05` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-05) | [EN](https://facturx.prestasoo.com/errors/br-fr-05) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-05) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-05) |
| `BR-FR-12` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-12) | [EN](https://facturx.prestasoo.com/errors/br-fr-12) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-12) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-12) |
| `BR-FR-13` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-13) | [EN](https://facturx.prestasoo.com/errors/br-fr-13) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-13) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-13) |
| `BR-61` | EN 16931-1 (CII D22B) | payment | [Folder](./errors/br-61) | [EN](https://facturx.prestasoo.com/errors/br-61) · [FR](https://facturx.prestasoo.com/fr/errors/br-61) · [DE](https://facturx.prestasoo.com/de/errors/br-61) |
| `BR-S-08` | EN 16931-1 (CII D22B) | vat | [Folder](./errors/br-s-08) | [EN](https://facturx.prestasoo.com/errors/br-s-08) · [FR](https://facturx.prestasoo.com/fr/errors/br-s-08) · [DE](https://facturx.prestasoo.com/de/errors/br-s-08) |
| `BR-K-08` | EN 16931-1 (CII D22B) | vat | [Folder](./errors/br-k-08) | [EN](https://facturx.prestasoo.com/errors/br-k-08) · [FR](https://facturx.prestasoo.com/fr/errors/br-k-08) · [DE](https://facturx.prestasoo.com/de/errors/br-k-08) |
| `BR-AE-08` | EN 16931-1 (CII D22B) | vat | [Folder](./errors/br-ae-08) | [EN](https://facturx.prestasoo.com/errors/br-ae-08) · [FR](https://facturx.prestasoo.com/fr/errors/br-ae-08) · [DE](https://facturx.prestasoo.com/de/errors/br-ae-08) |
| `BR-E-08` | EN 16931-1 (CII D22B) | vat | [Folder](./errors/br-e-08) | [EN](https://facturx.prestasoo.com/errors/br-e-08) · [FR](https://facturx.prestasoo.com/fr/errors/br-e-08) · [DE](https://facturx.prestasoo.com/de/errors/br-e-08) |
| `BR-G-08` | EN 16931-1 (CII D22B) | vat | [Folder](./errors/br-g-08) | [EN](https://facturx.prestasoo.com/errors/br-g-08) · [FR](https://facturx.prestasoo.com/fr/errors/br-g-08) · [DE](https://facturx.prestasoo.com/de/errors/br-g-08) |
| `BR-FR-01` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-01) | [EN](https://facturx.prestasoo.com/errors/br-fr-01) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-01) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-01) |
| `BR-FR-10` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-10) | [EN](https://facturx.prestasoo.com/errors/br-fr-10) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-10) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-10) |
| `BR-FR-CO-09` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-co-09) | [EN](https://facturx.prestasoo.com/errors/br-fr-co-09) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-co-09) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-co-09) |
| `BR-FR-23` | AFNOR XP Z12-012 (France 2026–2027) | french | [Folder](./errors/br-fr-23) | [EN](https://facturx.prestasoo.com/errors/br-fr-23) · [FR](https://facturx.prestasoo.com/fr/errors/br-fr-23) · [DE](https://facturx.prestasoo.com/de/errors/br-fr-23) |
| `PDFA-3B-ICC` | ISO 19005-3 (PDF/A-3 & Factur-X XMP) | pdfa | [Folder](./errors/pdfa-output-intent) | [EN](https://facturx.prestasoo.com/errors/pdfa-output-intent) · [FR](https://facturx.prestasoo.com/fr/errors/pdfa-output-intent) · [DE](https://facturx.prestasoo.com/de/errors/pdfa-output-intent) |
| `PDFA-XMP-FX` | ISO 19005-3 (PDF/A-3 & Factur-X XMP) | pdfa | [Folder](./errors/pdfa-xmp-facturx) | [EN](https://facturx.prestasoo.com/errors/pdfa-xmp-facturx) · [FR](https://facturx.prestasoo.com/fr/errors/pdfa-xmp-facturx) · [DE](https://facturx.prestasoo.com/de/errors/pdfa-xmp-facturx) |
| `BR-25` | EN 16931-1 (CII D22B) | arithmetic | [Folder](./errors/br-25) | [EN](https://facturx.prestasoo.com/errors/br-25) · [FR](https://facturx.prestasoo.com/fr/errors/br-25) · [DE](https://facturx.prestasoo.com/de/errors/br-25) |

---

## License & Attribution

Published under **CC-BY-4.0** by [PrestaSOO](https://www.prestasoo.com/) — please cite `https://facturx.prestasoo.com/benchmark` or `https://facturx.prestasoo.com/errors` when reusing this benchmark dataset or XML fixtures.

*Disclaimer: DocuCompliance is a technical document formatting, validation, and e-commerce synchronization tool — not a government-certified French Plateforme Agréée (PA / PDP) and not a tax advisor.*
