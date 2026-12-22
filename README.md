# PDFFields Open-Source MIT CLIs

Zero-dependency Node.js command-line inspection, validation, and preflight utilities companion to **[PDFFields](https://www.pdffields.com)** (119+ browser-local PDF and QuickBooks/OFX/IIF utilities running 100% in browser RAM with zero file uploads).

## Published MIT Repositories (43 Live on GitHub, GitLab, Bitbucket, Codeberg & LibHunt)

| Repository | Companion Browser Tool | What It Audits |
| --- | --- | --- |
| [`csv-formula-audit`](https://github.com/pdffields/csv-formula-audit) | [/pdf-to-csv](https://www.pdffields.com/pdf-to-csv) | Zero-dependency CLI & Node.js library auditing CSV/TSV OWASP CWE-1236 formula injection & accounting hygiene. |
| [`csv-iif-audit`](https://github.com/pdffields/csv-iif-audit) | [/](https://www.pdffields.com) |  |
| [`csv-ofx-audit`](https://github.com/pdffields/csv-ofx-audit) | [/](https://www.pdffields.com) |  |
| [`csv-qbo-preflight`](https://github.com/pdffields/csv-qbo-preflight) | [/](https://www.pdffields.com) |  |
| [`docx-form-fields-audit`](https://github.com/pdffields/docx-form-fields-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit Word (.docx) files for legacy form fields, content controls, and fillable PDF readiness locally. |
| [`docx-metadata-audit`](https://github.com/pdffields/docx-metadata-audit) | [/word-to-pdf](https://www.pdffields.com/word-to-pdf) | Zero-dependency CLI & Node.js library auditing Word (.docx) OOXML metadata, comments & deleted tracked changes. |
| [`excel-reconciliation-audit`](https://github.com/pdffields/excel-reconciliation-audit) | [/](https://www.pdffields.com) |  |
| [`html-tracker-audit`](https://github.com/pdffields/html-tracker-audit) | [/html-to-pdf](https://www.pdffields.com/html-to-pdf) | Zero-dependency CLI & Node.js library auditing local HTML invoices & saved emails for remote tracking pixels, <script> tags, iframes & XSS handlers. |
| [`ofx-to-excel-audit`](https://github.com/pdffields/ofx-to-excel-audit) | [/](https://www.pdffields.com) | Zero-dependency MIT Node.js CLI to parse OFX 1.02 SGML and OFX 2.x XML bank, credit card, and investment feeds locally. |
| [`pdf-acroform-audit`](https://github.com/pdffields/pdf-acroform-audit) | [/fillable-pdf](https://www.pdffields.com/fillable-pdf) | Zero-dependency Node.js CLI to audit PDF AcroForm fields (/FT /Tx /Btn /Ch /Sig), detect dynamic Adobe XFA forms that fail in Chrome/Safari/Edge, check /NeedAppearances, and verify whether signed forms are properly flattened locally. Companion to https://www.pdffields.com/fillable-pdf and https://www.pdffields.com/flatten-pdf. |
| [`pdf-annotations-audit`](https://github.com/pdffields/pdf-annotations-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF ISO 32000-1 markup annotations (/Highlight, /Text, /FreeText, /Ink) and reviewer metadata locally. |
| [`pdf-bank-statement-qbo-audit`](https://github.com/pdffields/pdf-bank-statement-qbo-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-bates-audit`](https://github.com/pdffields/pdf-bates-audit) | [/bates-numbering-pdf](https://www.pdffields.com/bates-numbering-pdf) | Zero-dependency Node.js CLI for legal discovery teams to verify sequential Bates numbering ranges, catch skipped numbers or duplicate Bates stamps, and detect unstripped PDF /Author /Producer metadata or multi-revision %%EOF history before opposing-counsel production. Companion to https://www.pdffields.com/bates-numbering-pdf. |
| [`pdf-blank-pages-audit`](https://github.com/pdffields/pdf-blank-pages-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF page parity, duplex backing sheets, and booklet multiple-of-4 padding locally. |
| [`pdf-booklet-impose-plan`](https://github.com/pdffields/pdf-booklet-impose-plan) | [/](https://www.pdffields.com) |  |
| [`pdf-color-audit`](https://github.com/pdffields/pdf-color-audit) | [/pdf-to-grayscale](https://www.pdffields.com/pdf-to-grayscale) | Zero-dependency CLI & Node.js library auditing PDF /ColorSpace declarations & drawing operators to detect copier color-click triggers. |
| [`pdf-comments-audit`](https://github.com/pdffields/pdf-comments-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF review comments, sticky notes, highlights, redlines, and author metadata locally. |
| [`pdf-dpi-checker-audit`](https://github.com/pdffields/pdf-dpi-checker-audit) | [/](https://www.pdffields.com) |  |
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
| [`pdf-security-audit`](https://github.com/pdffields/pdf-security-audit) | [/protect-pdf](https://www.pdffields.com/protect-pdf) | Zero-dependency CLI to inspect PDF /Encrypt dictionaries and ISO 32000-1 /P permission bitmasks locally |
| [`pdf-table-excel-audit`](https://github.com/pdffields/pdf-table-excel-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-table-grid-audit`](https://github.com/pdffields/pdf-table-grid-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-ua-accessibility-audit`](https://github.com/pdffields/pdf-ua-accessibility-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-watermark-audit`](https://github.com/pdffields/pdf-watermark-audit) | [/](https://www.pdffields.com) |  |
| [`pdf-web-form-readiness-audit`](https://github.com/pdffields/pdf-web-form-readiness-audit) | [/](https://www.pdffields.com) | Zero-dependency Node.js CLI to audit PDF forms before publishing as shareable online fillable web forms locally. |
| [`pdf-xref-audit`](https://github.com/pdffields/pdf-xref-audit) | [/repair-pdf](https://www.pdffields.com/repair-pdf) | Zero-dependency CLI & Node.js library auditing PDF cross-reference tables, startxref offsets, incremental %%EOF shadow revisions & corrupted trailers. |
| [`qbo-ol222-encoding-fixer`](https://github.com/pdffields/qbo-ol222-encoding-fixer) | [/](https://www.pdffields.com) |  |
| [`qbo-ol222-validator`](https://github.com/pdffields/qbo-ol222-validator) | [/qbo-file-validator](https://www.pdffields.com/qbo-file-validator) | Zero-dependency QuickBooks .QBO, Quicken .QFX, and bank .OFX validator & Error OL-222 / OL-332 auto-repair CLI |
| [`qbo-to-csv-audit`](https://github.com/pdffields/qbo-to-csv-audit) | [/](https://www.pdffields.com) |  |
| [`qif-to-qbo-audit`](https://github.com/pdffields/qif-to-qbo-audit) | [/](https://www.pdffields.com) | Zero-dependency MIT Node.js CLI to parse Quicken .QIF bank and credit card ledgers and audit dates, signs, and balances locally. |
| [`w9-pdf-audit`](https://github.com/pdffields/w9-pdf-audit) | [/](https://www.pdffields.com) |  |
| [`xlsx-metadata-audit`](https://github.com/pdffields/xlsx-metadata-audit) | [/excel-to-pdf](https://www.pdffields.com/excel-to-pdf) | Zero-dependency CLI & Node.js library auditing Excel (.xlsx) metadata, hidden/veryHidden sheets & cell comments. |

## Mirrors & Package Archives

- GitHub: https://github.com/pdffields
- GitLab: https://gitlab.com/pdffields
- Bitbucket: https://bitbucket.org/pdffields/
- Codeberg: https://codeberg.org/pdffields
- SourceForge: https://sourceforge.net/u/pdffields/profile/

All repositories are released under the **MIT License** with zero runtime dependencies (`node cli.mjs` / `npm test`).
