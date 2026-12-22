# PDFFields Open-Source MIT CLI Suite

Zero-dependency, local-first Node.js CLIs for auditing PDF security, redaction leaks, AcroForm fields, accessibility, print geometry, and bank accounting files (`.QBO`, `.OFX`, `.QFX`, `.QIF`, `.CSV`, `.XLSX`) directly on your own machine with **0 KB uploaded**.

Prefer a visual browser-local workbench (runs entirely inside browser RAM, 0 KB uploaded)? Visit **[pdffields.com](https://www.pdffields.com/)** (117+ browser-local PDF & financial tools).

## Live MIT CLI Tools (33 Repositories)

| CLI Repository | What It Audits Locally | Browser-Local Companion |
| --- | --- | --- |
| [`csv-formula-audit`](https://github.com/pdffields/csv-formula-audit) | Zero-dependency CLI & Node.js library auditing CSV/TSV OWASP CWE-1236 formula injection & accounting hygiene. | [`pdffields.com/pdf-to-csv`](https://www.pdffields.com/pdf-to-csv) |
| [`csv-qbo-preflight`](https://github.com/pdffields/csv-qbo-preflight) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`docx-form-fields-audit`](https://github.com/pdffields/docx-form-fields-audit) | Zero-dependency Node.js CLI to audit Word (.docx) files for legacy form fields, content controls, and fillable PDF readiness locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`docx-metadata-audit`](https://github.com/pdffields/docx-metadata-audit) | Zero-dependency CLI & Node.js library auditing Word (.docx) OOXML metadata, comments & deleted tracked changes. | [`pdffields.com/word-to-pdf`](https://www.pdffields.com/word-to-pdf) |
| [`excel-reconciliation-audit`](https://github.com/pdffields/excel-reconciliation-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`html-tracker-audit`](https://github.com/pdffields/html-tracker-audit) | Zero-dependency CLI & Node.js library auditing local HTML invoices & saved emails for remote tracking pixels, <script> tags, iframes & XSS handlers. | [`pdffields.com/html-to-pdf`](https://www.pdffields.com/html-to-pdf) |
| [`ofx-to-excel-audit`](https://github.com/pdffields/ofx-to-excel-audit) | Zero-dependency MIT Node.js CLI to parse OFX 1.02 SGML and OFX 2.x XML bank, credit card, and investment feeds locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-acroform-audit`](https://github.com/pdffields/pdf-acroform-audit) | Zero-dependency Node.js CLI to audit PDF AcroForm fields (/FT /Tx /Btn /Ch /Sig), detect dynamic Adobe XFA forms that fail in Chrome/Safari/Edge, check /NeedAppearances, and verify whether signed forms are properly flattened locally. Companion to https://www.pdffields.com/fillable-pdf and https://www.pdffields.com/flatten-pdf. | [`pdffields.com/fillable-pdf`](https://www.pdffields.com/fillable-pdf) |
| [`pdf-annotations-audit`](https://github.com/pdffields/pdf-annotations-audit) | Zero-dependency Node.js CLI to audit PDF ISO 32000-1 markup annotations (/Highlight, /Text, /FreeText, /Ink) and reviewer metadata locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-bank-statement-qbo-audit`](https://github.com/pdffields/pdf-bank-statement-qbo-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-bates-audit`](https://github.com/pdffields/pdf-bates-audit) | Zero-dependency Node.js CLI for legal discovery teams to verify sequential Bates numbering ranges, catch skipped numbers or duplicate Bates stamps, and detect unstripped PDF /Author /Producer metadata or multi-revision %%EOF history before opposing-counsel production. Companion to https://www.pdffields.com/bates-numbering-pdf. | [`pdffields.com/bates-numbering-pdf`](https://www.pdffields.com/bates-numbering-pdf) |
| [`pdf-blank-pages-audit`](https://github.com/pdffields/pdf-blank-pages-audit) | Zero-dependency Node.js CLI to audit PDF page parity, duplex backing sheets, and booklet multiple-of-4 padding locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-color-audit`](https://github.com/pdffields/pdf-color-audit) | Zero-dependency CLI & Node.js library auditing PDF /ColorSpace declarations & drawing operators to detect copier color-click triggers. | [`pdffields.com/pdf-to-grayscale`](https://www.pdffields.com/pdf-to-grayscale) |
| [`pdf-comments-audit`](https://github.com/pdffields/pdf-comments-audit) | Zero-dependency Node.js CLI to audit PDF review comments, sticky notes, highlights, redlines, and author metadata locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-image-audit`](https://github.com/pdffields/pdf-image-audit) | Zero-dependency CLI & Node.js library auditing PDF embedded /XObject /Image streams (/DCTDecode JPEG, /FlateDecode PNG, /SMask alpha & >40MP bomb risk). | [`pdffields.com/extract-images-from-pdf`](https://www.pdffields.com/extract-images-from-pdf) |
| [`pdf-invoice-acroform-audit`](https://github.com/pdffields/pdf-invoice-acroform-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-javascript-audit`](https://github.com/pdffields/pdf-javascript-audit) | Zero-dependency Node.js CLI to audit PDF files for embedded /JavaScript, /JS, /OpenAction, /AA, and /Launch active-content triggers locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-json-schema-audit`](https://github.com/pdffields/pdf-json-schema-audit) | Zero-dependency CLI to inspect PDF documents for structured JSON extraction readiness, page geometry, and text layers locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-margin-gutter-audit`](https://github.com/pdffields/pdf-margin-gutter-audit) | Zero-dependency Node.js CLI to audit PDF page margins, MediaBox/CropBox geometry, /Rotate, and print binding gutters locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-metadata-audit`](https://github.com/pdffields/pdf-metadata-audit) | Zero-dependency CLI to audit PDF /Info dictionaries, XMP streams, and %%EOF incremental revisions locally | [`pdffields.com/remove-pdf-metadata`](https://www.pdffields.com/remove-pdf-metadata) |
| [`pdf-page-geometry-audit`](https://github.com/pdffields/pdf-page-geometry-audit) | Zero-dependency CLI & Node.js library auditing PDF /MediaBox, /CropBox, /TrimBox, /Rotate & duplex orientation. | [`pdffields.com/rotate-pdf`](https://www.pdffields.com/rotate-pdf) |
| [`pdf-redaction-audit`](https://github.com/pdffields/pdf-redaction-audit) | Zero-dependency static forensic PDF redaction leak auditor for /Redact marks, %%EOF revisions, and /Info & XMP PII metadata | [`pdffields.com/pdf-redaction-checker`](https://www.pdffields.com/pdf-redaction-checker) |
| [`pdf-security-audit`](https://github.com/pdffields/pdf-security-audit) | Zero-dependency CLI to inspect PDF /Encrypt dictionaries and ISO 32000-1 /P permission bitmasks locally | [`pdffields.com/protect-pdf`](https://www.pdffields.com/protect-pdf) |
| [`pdf-table-excel-audit`](https://github.com/pdffields/pdf-table-excel-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-table-grid-audit`](https://github.com/pdffields/pdf-table-grid-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-web-form-readiness-audit`](https://github.com/pdffields/pdf-web-form-readiness-audit) | Zero-dependency Node.js CLI to audit PDF forms before publishing as shareable online fillable web forms locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`pdf-xref-audit`](https://github.com/pdffields/pdf-xref-audit) | Zero-dependency CLI & Node.js library auditing PDF cross-reference tables, startxref offsets, incremental %%EOF shadow revisions & corrupted trailers. | [`pdffields.com/repair-pdf`](https://www.pdffields.com/repair-pdf) |
| [`qbo-ol222-encoding-fixer`](https://github.com/pdffields/qbo-ol222-encoding-fixer) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`qbo-ol222-validator`](https://github.com/pdffields/qbo-ol222-validator) | Zero-dependency QuickBooks .QBO, Quicken .QFX, and bank .OFX validator & Error OL-222 / OL-332 auto-repair CLI | [`pdffields.com/qbo-file-validator`](https://www.pdffields.com/qbo-file-validator) |
| [`qbo-to-csv-audit`](https://github.com/pdffields/qbo-to-csv-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`qif-to-qbo-audit`](https://github.com/pdffields/qif-to-qbo-audit) | Zero-dependency MIT Node.js CLI to parse Quicken .QIF bank and credit card ledgers and audit dates, signs, and balances locally. | [`pdffields.com/`](https://www.pdffields.com/) |
| [`w9-pdf-audit`](https://github.com/pdffields/w9-pdf-audit) |  | [`pdffields.com/`](https://www.pdffields.com/) |
| [`xlsx-metadata-audit`](https://github.com/pdffields/xlsx-metadata-audit) | Zero-dependency CLI & Node.js library auditing Excel (.xlsx) metadata, hidden/veryHidden sheets & cell comments. | [`pdffields.com/excel-to-pdf`](https://www.pdffields.com/excel-to-pdf) |

## Quick Usage

Every CLI is pure ESM Node.js with zero runtime dependencies and MIT license:

```bash
git clone https://github.com/pdffields/pdf-javascript-audit.git
cd pdf-javascript-audit
node cli.mjs sample.pdf --json
```

## Links

- Web Suite: [https://www.pdffields.com/](https://www.pdffields.com/)
- Support: `ezra@pdffields.com`
