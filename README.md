# PDFFields Open-Source MIT CLIs

Zero-dependency Node.js command-line inspection, validation, and preflight utilities companion to **[PDFFields](https://www.pdffields.com)** (126+ browser-local PDF and QuickBooks/OFX/IIF utilities running 100% in browser RAM with zero file uploads).

## Published MIT Repositories (73 Live on GitHub, GitLab, Bitbucket, Codeberg & LibHunt)

| Repository | Companion Browser Tool | What It Audits |
| --- | --- | --- |
| [`amex-qbo-audit`](https://github.com/pdffields/amex-qbo-audit) | [/amex-statement-to-qbo](https://www.pdffields.com/amex-statement-to-qbo) | Zero-dependency Node.js CLI to validate American Express QuickBooks .qbo files for INTU.BID 3101, CREDITCARDMSGSRSV1/CCSTMTRS structure, inverted credit card charge signs, OL-222 issues, and duplicate FITIDs. |
| [`avif-pdf-audit`](https://github.com/pdffields/avif-pdf-audit) | [/](https://www.pdffields.com) | Zero-dependency CLI to inspect AVIF ISO BMFF containers (ftyp brand, ispe dimensions, pixel bomb bounds, EXIF/ICC metadata) before PDF compilation. |
| [`bank-statement-excel-audit`](https://github.com/pdffields/bank-statement-excel-audit) | [/](https://www.pdffields.com) |  |
| [`base64-pdf-inspect`](https://github.com/pdffields/base64-pdf-inspect) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to decode Base64, Base64url, and data-URI PDF strings and verify %PDF header, %%EOF trailer, page count, and SHA-256 hash offline. |
| [`bmp-pdf-inspect`](https://github.com/pdffields/bmp-pdf-inspect) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to inspect Windows BMP bitmap headers (dimensions, bit depth, DPI, compression, and pixel byte size) before compiling lossless PDF pages. |
| [`bofa-qbo-audit`](https://github.com/pdffields/bofa-qbo-audit) | [/bank-of-america-statement-to-qbo](https://www.pdffields.com/bank-of-america-statement-to-qbo) | Zero-dependency Node.js CLI to audit Bank of America QuickBooks .qbo files for INTU.BID 5959, OL-222 illegal characters, duplicate FITIDs, date normalization, and exact BigInt cent totals. |
| [`capital-one-qbo-audit`](https://github.com/pdffields/capital-one-qbo-audit) | [/capital-one-statement-to-qbo](https://www.pdffields.com/capital-one-statement-to-qbo) | Zero-dependency Node.js CLI to validate Capital One QuickBooks .qbo Web Connect files for INTU.BID 1009, OL-222 compliance, duplicate FITIDs, unescaped XML entities, and exact BigInt cent totals. |
| [`cbz-comic-pdf-audit`](https://github.com/pdffields/cbz-comic-pdf-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit CBZ comic book archives for page order, image formats, aspect ratios, hidden macOS junk files, and ComicInfo.xml metadata bef... |
| [`chase-qbo-audit`](https://github.com/pdffields/chase-qbo-audit) | [/chase-statement-to-qbo](https://www.pdffields.com/chase-statement-to-qbo) | Zero-dependency Node.js CLI to validate Chase QuickBooks .qbo Web Connect files for INTU.BID 10898, OL-222/OL-332 compliance, duplicate FITIDs, unescaped XML entities, and BigInt cent balance accuracy. |
| [`citibank-qbo-audit`](https://github.com/pdffields/citibank-qbo-audit) | [/citibank-statement-to-qbo](https://www.pdffields.com/citibank-statement-to-qbo) | Zero-dependency Node.js CLI to validate Citibank QuickBooks .qbo Web Connect files for INTU.BID 24909, OL-222 compliance, duplicate FITIDs, unescaped XML entities, and exact BigInt cent totals. |
| [`csv-formula-audit`](https://github.com/pdffields/csv-formula-audit) | [/pdf-to-csv](https://www.pdffields.com/pdf-to-csv) | Zero-dependency CLI & Node.js library auditing CSV/TSV OWASP CWE-1236 formula injection & accounting hygiene. |
| [`csv-iif-audit`](https://github.com/pdffields/csv-iif-audit) | [/](https://www.pdffields.com) |  |
| [`csv-ofx-audit`](https://github.com/pdffields/csv-ofx-audit) | [/](https://www.pdffields.com) |  |
| [`csv-pdf-layout-audit`](https://github.com/pdffields/csv-pdf-layout-audit) | [/csv-to-pdf](https://www.pdffields.com/csv-to-pdf) | Zero-dependency Node.js CLI to audit RFC 4180 CSV and TSV files for ragged columns, unclosed quotes, formula risks, and portrait vs landscape PDF table page fit. |
| [`csv-qbo-preflight`](https://github.com/pdffields/csv-qbo-preflight) | [/](https://www.pdffields.com) |  |
| [`docx-form-fields-audit`](https://github.com/pdffields/docx-form-fields-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit Word (.docx) files for legacy form fields, content controls, and fillable PDF readiness locally. |
| [`docx-metadata-audit`](https://github.com/pdffields/docx-metadata-audit) | [/word-to-pdf](https://www.pdffields.com/word-to-pdf) | Zero-dependency CLI & Node.js library auditing Word (.docx) OOXML metadata, comments & deleted tracked changes. |
| [`dxf-cad-pdf-audit`](https://github.com/pdffields/dxf-cad-pdf-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to inspect ASCII AutoCAD DXF drawings for CAD version, drawing units, layers, vector entities (LINE/ARC/CIRCLE/LWPOLYLINE/TEXT), and b... |
| [`eml-provenance-audit`](https://github.com/pdffields/eml-provenance-audit) | [/](https://www.pdffields.com) | Zero-dependency CLI to inspect RFC 5322 .eml email files for SPF/DKIM/DMARC provenance headers, remote tracking pixels, active script tags, and attachment manifes... |
| [`epub-security-audit`](https://github.com/pdffields/epub-security-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI and library to audit EPUB 2.0/3.0 eBooks locally for DRM encryption, embedded XHTML scripts, iframes, inline event handlers, external... |
| [`excel-qbo-audit`](https://github.com/pdffields/excel-qbo-audit) | [/](https://www.pdffields.com) |  |
| [`excel-reconciliation-audit`](https://github.com/pdffields/excel-reconciliation-audit) | [/](https://www.pdffields.com) |  |
| [`html-tracker-audit`](https://github.com/pdffields/html-tracker-audit) | [/html-to-pdf](https://www.pdffields.com/html-to-pdf) | Zero-dependency CLI & Node.js library auditing local HTML invoices & saved emails for remote tracking pixels, <script> tags, iframes & XSS handlers. |
| [`image-print-dpi-audit`](https://github.com/pdffields/image-print-dpi-audit) | [/](https://www.pdffields.com) |  |
| [`json-report-pdf-audit`](https://github.com/pdffields/json-report-pdf-audit) | [/](https://www.pdffields.com) |  |
| [`markdown-pdf-lint`](https://github.com/pdffields/markdown-pdf-lint) | [/](https://www.pdffields.com) |  |
| [`msg-outlook-pdf-audit`](https://github.com/pdffields/msg-outlook-pdf-audit) | [/](https://www.pdffields.com) |  |
| [`odt-privacy-pdf-audit`](https://github.com/pdffields/odt-privacy-pdf-audit) | [/](https://www.pdffields.com) |  |
| [`ofx-qfx-bank-audit`](https://github.com/pdffields/ofx-qfx-bank-audit) | [/](https://www.pdffields.com) |  |
| [`ofx-to-excel-audit`](https://github.com/pdffields/ofx-to-excel-audit) | [/](https://www.pdffields.com) | Zero-dependency MIT Node.js CLI to parse OFX 1.02 SGML and OFX 2.x XML bank, credit card, and investment feeds locally. |
| [`pdf-acroform-audit`](https://github.com/pdffields/pdf-acroform-audit) | [/fillable-pdf](https://www.pdffields.com/fillable-pdf) | Zero-dependency Node.js CLI to audit PDF AcroForm fields (/FT /Tx /Btn /Ch /Sig), detect dynamic Adobe XFA forms that fail in Chrome/Safari/Edge, check /NeedAppea... |
| [`pdf-annotation-flatten-audit`](https://github.com/pdffields/pdf-annotation-flatten-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-annotations-audit`](https://github.com/pdffields/pdf-annotations-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF ISO 32000-1 markup annotations (/Highlight, /Text, /FreeText, /Ink) and reviewer metadata locally. |
| [`pdf-bank-statement-qbo-audit`](https://github.com/pdffields/pdf-bank-statement-qbo-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-bates-audit`](https://github.com/pdffields/pdf-bates-audit) | [/bates-numbering-pdf](https://www.pdffields.com/bates-numbering-pdf) | Zero-dependency Node.js CLI for legal discovery teams to verify sequential Bates numbering ranges, catch skipped numbers or duplicate Bates stamps, and detect uns... |
| [`pdf-blank-page-detector-audit`](https://github.com/pdffields/pdf-blank-page-detector-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to detect structurally blank or near-empty PDF pages locally (missing /Contents streams, tiny content operators, page count audit). |
| [`pdf-blank-pages-audit`](https://github.com/pdffields/pdf-blank-pages-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF page parity, duplex backing sheets, and booklet multiple-of-4 padding locally. |
| [`pdf-booklet-impose-plan`](https://github.com/pdffields/pdf-booklet-impose-plan) | [/](https://www.pdffields.com) |  |
| [`pdf-color-audit`](https://github.com/pdffields/pdf-color-audit) | [/pdf-to-grayscale](https://www.pdffields.com/pdf-to-grayscale) | Zero-dependency CLI & Node.js library auditing PDF /ColorSpace declarations & drawing operators to detect copier color-click triggers. |
| [`pdf-comments-audit`](https://github.com/pdffields/pdf-comments-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF review comments, sticky notes, highlights, redlines, and author metadata locally. |
| [`pdf-dpi-checker-audit`](https://github.com/pdffields/pdf-dpi-checker-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-duplicate-pages-audit`](https://github.com/pdffields/pdf-duplicate-pages-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to preflight PDFs before duplicating or interleaving pages: checks page counts, duplicate content streams, AcroForm field name collisi... |
| [`pdf-image-audit`](https://github.com/pdffields/pdf-image-audit) | [/extract-images-from-pdf](https://www.pdffields.com/extract-images-from-pdf) | Zero-dependency CLI & Node.js library auditing PDF embedded /XObject /Image streams (/DCTDecode JPEG, /FlateDecode PNG, /SMask alpha & >40MP bomb risk). |
| [`pdf-invoice-acroform-audit`](https://github.com/pdffields/pdf-invoice-acroform-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-javascript-audit`](https://github.com/pdffields/pdf-javascript-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF files for embedded /JavaScript, /JS, /OpenAction, /AA, and /Launch active-content triggers locally. |
| [`pdf-json-schema-audit`](https://github.com/pdffields/pdf-json-schema-audit) | [/](https://www.pdffields.com) | Zero-dependency CLI to inspect PDF documents for structured JSON extraction readiness, page geometry, and text layers locally. |
| [`pdf-margin-gutter-audit`](https://github.com/pdffields/pdf-margin-gutter-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF page margins, MediaBox/CropBox geometry, /Rotate, and print binding gutters locally. |
| [`pdf-metadata-audit`](https://github.com/pdffields/pdf-metadata-audit) | [/remove-pdf-metadata](https://www.pdffields.com/remove-pdf-metadata) | Zero-dependency CLI to audit PDF /Info dictionaries, XMP streams, and %%EOF incremental revisions locally |
| [`pdf-metadata-xmp-audit`](https://github.com/pdffields/pdf-metadata-xmp-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-page-geometry-audit`](https://github.com/pdffields/pdf-page-geometry-audit) | [/rotate-pdf](https://www.pdffields.com/rotate-pdf) | Zero-dependency CLI & Node.js library auditing PDF /MediaBox, /CropBox, /TrimBox, /Rotate & duplex orientation. |
| [`pdf-page-order-plan`](https://github.com/pdffields/pdf-page-order-plan) | [/](https://www.pdffields.com) |  |
| [`pdf-pagination-audit`](https://github.com/pdffields/pdf-pagination-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-paper-size-audit`](https://github.com/pdffields/pdf-paper-size-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-redaction-audit`](https://github.com/pdffields/pdf-redaction-audit) | [/pdf-redaction-checker](https://www.pdffields.com/pdf-redaction-checker) | Zero-dependency static forensic PDF redaction leak auditor for /Redact marks, %%EOF revisions, and /Info & XMP PII metadata |
| [`pdf-redaction-verify`](https://github.com/pdffields/pdf-redaction-verify) | [/redact-pdf](https://www.pdffields.com/redact-pdf) | Zero-dependency Node.js CLI to inspect PDFs for risky redaction artifacts: unapplied /Redact annotations, multiple %%EOF incremental revisions, surviving /Info and XMP metadata, and raw sensitive patterns. |
| [`pdf-security-audit`](https://github.com/pdffields/pdf-security-audit) | [/protect-pdf](https://www.pdffields.com/protect-pdf) | Zero-dependency CLI to inspect PDF /Encrypt dictionaries and ISO 32000-1 /P permission bitmasks locally |
| [`pdf-table-excel-audit`](https://github.com/pdffields/pdf-table-excel-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-table-grid-audit`](https://github.com/pdffields/pdf-table-grid-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-ua-accessibility-audit`](https://github.com/pdffields/pdf-ua-accessibility-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-watermark-audit`](https://github.com/pdffields/pdf-watermark-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-web-form-readiness-audit`](https://github.com/pdffields/pdf-web-form-readiness-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF forms before publishing as shareable online fillable web forms locally. |
| [`pdf-webp-audit`](https://github.com/pdffields/pdf-webp-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit RIFF WebP exports (VP8, VP8L, VP8X dimensions, alpha flags, ICCP/EXIF/XMP metadata chunks) and PDF page raster budgets locally. |
| [`pdf-xref-audit`](https://github.com/pdffields/pdf-xref-audit) | [/repair-pdf](https://www.pdffields.com/repair-pdf) | Zero-dependency CLI & Node.js library auditing PDF cross-reference tables, startxref offsets, incremental %%EOF shadow revisions & corrupted trailers. |
| [`pnc-qbo-audit`](https://github.com/pdffields/pnc-qbo-audit) | [/pnc-statement-to-qbo](https://www.pdffields.com/pnc-statement-to-qbo) | Zero-dependency Node.js CLI to validate PNC Bank QuickBooks .qbo Web Connect files for INTU.BID 6209, OL-222 compliance, duplicate FITIDs, unescaped XML entities, and exact BigInt cent totals. |
| [`qbo-excel-audit`](https://github.com/pdffields/qbo-excel-audit) | [/qbo-to-excel](https://www.pdffields.com/qbo-to-excel) | Zero-dependency Node.js CLI to audit QuickBooks .qbo and .ofx bank statements for INTU.BID validity, duplicate FITIDs, BigInt cent totals, and Excel formula injection before spreadsheet conversion. |
| [`qbo-ol222-encoding-fixer`](https://github.com/pdffields/qbo-ol222-encoding-fixer) | [/](https://www.pdffields.com) |  |
| [`qbo-ol222-validator`](https://github.com/pdffields/qbo-ol222-validator) | [/qbo-file-validator](https://www.pdffields.com/qbo-file-validator) | Zero-dependency QuickBooks .QBO, Quicken .QFX, and bank .OFX validator & Error OL-222 / OL-332 auto-repair CLI |
| [`qbo-to-csv-audit`](https://github.com/pdffields/qbo-to-csv-audit) | [/](https://www.pdffields.com) |  |
| [`qif-to-qbo-audit`](https://github.com/pdffields/qif-to-qbo-audit) | [/](https://www.pdffields.com) | Zero-dependency MIT Node.js CLI to parse Quicken .QIF bank and credit card ledgers and audit dates, signs, and balances locally. |
| [`redact-bank-statement-audit`](https://github.com/pdffields/redact-bank-statement-audit) | [/](https://www.pdffields.com) |  |
| [`w9-pdf-audit`](https://github.com/pdffields/w9-pdf-audit) | [/](https://www.pdffields.com) |  |
| [`wells-fargo-qbo-audit`](https://github.com/pdffields/wells-fargo-qbo-audit) | [/wells-fargo-statement-to-qbo](https://www.pdffields.com/wells-fargo-statement-to-qbo) | Zero-dependency Node.js CLI to validate Wells Fargo QuickBooks .qbo Web Connect files for INTU.BID 3000, OL-222 compliance, duplicate FITIDs, unescaped XML entities, and exact BigInt cent totals. |
| [`xlsx-metadata-audit`](https://github.com/pdffields/xlsx-metadata-audit) | [/excel-to-pdf](https://www.pdffields.com/excel-to-pdf) | Zero-dependency CLI & Node.js library auditing Excel (.xlsx) metadata, hidden/veryHidden sheets & cell comments. |

## Usage

Clone any repository and run directly with Node.js (zero `npm install` required):

```bash
git clone https://github.com/pdffields/<repo-name>.git
cd <repo-name>
node cli.mjs <input-file>
npm test
```

## License

All repositories are released under the MIT License.
