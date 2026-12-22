# PDFFields

Browser-local PDF engineering, redaction auditing, fillable forms, and QuickBooks `.QBO` accounting utilities. Every tool runs inside local browser RAM with zero file uploads to third-party servers.

Website: [https://www.pdffields.com](https://www.pdffields.com)

## Browser-Local Web Tools

| Category | Flagship Tools |
| --- | --- |
| PDF Forms & Tax Filings | [Fillable PDF Creator](https://www.pdffields.com/fillable-pdf), [Fillable Invoice PDF](https://www.pdffields.com/fillable-invoice-pdf), [Word to Fillable PDF](https://www.pdffields.com/word-to-fillable-pdf), [PDF to Web Form](https://www.pdffields.com/pdf-to-web-form), [Fill & Sign PDF](https://www.pdffields.com/fill-and-sign), [Fill W-9 PDF](https://www.pdffields.com/fill-w9-pdf) |
| Redaction, Compliance & Legal | [Remove JavaScript from PDF](https://www.pdffields.com/remove-javascript-from-pdf), [PDF Redaction Checker](https://www.pdffields.com/pdf-redaction-checker), [True Raster Redact PDF](https://www.pdffields.com/redact-pdf), [Redact Bank Statement PDF](https://www.pdffields.com/redact-bank-statement-pdf), [Bates Numbering PDF](https://www.pdffields.com/bates-numbering-pdf), [Flatten PDF](https://www.pdffields.com/flatten-pdf), [Remove Comments from PDF](https://www.pdffields.com/remove-comments-from-pdf), [Remove Links from PDF](https://www.pdffields.com/remove-links-from-pdf), [PDF Metadata Editor](https://www.pdffields.com/pdf-metadata-editor) |
| Accounting & Bank Statements | [PDF to QBO](https://www.pdffields.com/pdf-to-qbo), [CSV to QBO](https://www.pdffields.com/csv-to-qbo), [QIF to QBO](https://www.pdffields.com/qif-to-qbo), [QBO to CSV](https://www.pdffields.com/qbo-to-csv), [OFX to Excel](https://www.pdffields.com/ofx-to-excel), [QBO File Validator](https://www.pdffields.com/qbo-file-validator), [Bank Statement to Excel](https://www.pdffields.com/bank-statement-to-excel), [Extract Tables from PDF](https://www.pdffields.com/extract-tables-from-pdf), [PDF to Excel](https://www.pdffields.com/pdf-to-excel), [PDF to CSV](https://www.pdffields.com/pdf-to-csv) |
| Developer, Print & Core PDF Utilities | [Split PDF Pages in Half](https://www.pdffields.com/split-pdf-pages-in-half), [PDF to GIF](https://www.pdffields.com/pdf-to-gif), [Add Blank Page to PDF](https://www.pdffields.com/add-blank-page-to-pdf), [Add Margins to PDF](https://www.pdffields.com/add-margins-to-pdf), [PDF DPI Checker](https://www.pdffields.com/pdf-dpi-checker), [PDF to JSON & NDJSON](https://www.pdffields.com/pdf-to-json), [Deskew PDF](https://www.pdffields.com/deskew-pdf), [Compare PDF](https://www.pdffields.com/compare-pdf), [Compress PDF](https://www.pdffields.com/compress-pdf), [Merge PDF](https://www.pdffields.com/merge-pdf), [Split PDF](https://www.pdffields.com/split-pdf), [Unlock PDF](https://www.pdffields.com/unlock-pdf), [Protect PDF](https://www.pdffields.com/protect-pdf) |

## Open-Source MIT Audit CLIs (Zero Dependencies)

Zero-dependency Node.js (`>=18`) inspection and audit CLIs for CI pipelines, legal review, accounting workflows, and local security checks. Run directly with `node <repo>/cli.mjs <file>`.

| Repository | Purpose | Web Companion |
| --- | --- | --- |
| [`pdf-bank-statement-qbo-audit`](https://github.com/pdffields/pdf-bank-statement-qbo-audit) | Audit PDF bank statements for extractable text, running balances, and QBO import readiness | [PDF to QBO](https://www.pdffields.com/pdf-to-qbo) |
| [`qbo-ol222-encoding-fixer`](https://github.com/pdffields/qbo-ol222-encoding-fixer) | Detect and repair QuickBooks OL-222 invalid SGML entities, non-ASCII bytes, and broken tags | [Fix QuickBooks OL-222 Error](https://www.pdffields.com/fix-quickbooks-ol-222-error) |
| [`csv-qbo-preflight`](https://github.com/pdffields/csv-qbo-preflight) | Preflight bank CSV exports for dates, amounts, duplicates, and QuickBooks Web Connect compatibility | [CSV to QBO](https://www.pdffields.com/csv-to-qbo) |
| [`pdf-invoice-acroform-audit`](https://github.com/pdffields/pdf-invoice-acroform-audit) | Audit fillable invoice PDFs for AcroForm field completeness, calculation actions, and metadata leaks | [Fillable Invoice PDF](https://www.pdffields.com/fillable-invoice-pdf) |
| [`w9-pdf-audit`](https://github.com/pdffields/w9-pdf-audit) | Preflight IRS Form W-9 PDFs for TIN formatting, tax classification checkboxes, and signature readiness | [Fill W-9 PDF](https://www.pdffields.com/fill-w9-pdf) |
| [`pdf-table-excel-audit`](https://github.com/pdffields/pdf-table-excel-audit) | Audit tabular PDF statements for column alignment, numeric parsing, and Excel export fidelity | [PDF to Excel](https://www.pdffields.com/pdf-to-excel) |
| [`pdf-table-grid-audit`](https://github.com/pdffields/pdf-table-grid-audit) | Inspect ruled and borderless PDF table grids, row consistency, and formula-injection safety | [Extract Tables from PDF](https://www.pdffields.com/extract-tables-from-pdf) |
| [`excel-reconciliation-audit`](https://github.com/pdffields/excel-reconciliation-audit) | Verify opening balances, debits, credits, and closing balance reconciliation across Excel ledgers | [Bank Reconciliation Excel](https://www.pdffields.com/bank-reconciliation-excel) |
| [`qbo-to-csv-audit`](https://github.com/pdffields/qbo-to-csv-audit) | Parse QuickBooks `.QBO`/`.OFX` ledgers and audit transaction counts, dates, and CSV export integrity | [QBO to CSV](https://www.pdffields.com/qbo-to-csv) |
| [`pdf-redaction-audit`](https://github.com/pdffields/pdf-redaction-audit) | Detect hidden text underneath black redaction boxes and unflattened annotations | [PDF Redaction Checker](https://www.pdffields.com/pdf-redaction-checker) |
| [`qbo-ol222-validator`](https://github.com/pdffields/qbo-ol222-validator) | Validate QuickBooks Web Connect `.QBO` files against OL-222 and OFX/SGML rules | [QBO File Validator](https://www.pdffields.com/qbo-file-validator) |
| [`pdf-acroform-audit`](https://github.com/pdffields/pdf-acroform-audit) | Inspect AcroForm fields, XFA packets, widgets, and read-only states | [Fillable PDF Creator](https://www.pdffields.com/fillable-pdf) |
| [`pdf-bates-audit`](https://github.com/pdffields/pdf-bates-audit) | Verify Bates number sequence continuity, gaps, and duplicates across productions | [Bates Numbering PDF](https://www.pdffields.com/bates-numbering-pdf) |
| [`pdf-metadata-audit`](https://github.com/pdffields/pdf-metadata-audit) | Audit `/Info` dictionary tags, XMP XML packets, and incremental `%%EOF` revisions | [PDF Metadata Editor](https://www.pdffields.com/pdf-metadata-editor) |
| [`pdf-security-audit`](https://github.com/pdffields/pdf-security-audit) | Inspect encryption revision, cipher strength, and all 8 PDF permission flags | [Unlock PDF](https://www.pdffields.com/unlock-pdf) |
| [`pdf-xref-audit`](https://github.com/pdffields/pdf-xref-audit) | Inspect cross-reference tables, xref streams, object counts, and trailer chains | [Compare PDF](https://www.pdffields.com/compare-pdf) |
| [`pdf-page-geometry-audit`](https://github.com/pdffields/pdf-page-geometry-audit) | Audit MediaBox, CropBox, BleedBox, TrimBox, and rotation per page | [Crop PDF](https://www.pdffields.com/crop-pdf) |
| [`pdf-image-audit`](https://github.com/pdffields/pdf-image-audit) | Inventory embedded XObject images, resolutions, filters, and effective DPI | [Compress PDF](https://www.pdffields.com/compress-pdf) |
| [`pdf-color-audit`](https://github.com/pdffields/pdf-color-audit) | Audit DeviceRGB, DeviceCMYK, DeviceGray, and ICCBased color spaces | [PDF to Grayscale](https://www.pdffields.com/pdf-to-grayscale) |
| [`csv-formula-audit`](https://github.com/pdffields/csv-formula-audit) | Detect spreadsheet formula injection (`=`, `+`, `-`, `@`) in CSV exports | [PDF to CSV](https://www.pdffields.com/pdf-to-csv) |
| [`docx-metadata-audit`](https://github.com/pdffields/docx-metadata-audit) | Inspect Office Open XML `core.xml`, `app.xml`, comments, and tracked changes | [Word to PDF](https://www.pdffields.com/word-to-pdf) |
| [`xlsx-metadata-audit`](https://github.com/pdffields/xlsx-metadata-audit) | Audit Excel `.xlsx` workbook metadata, external links, and hidden sheets | [Excel to PDF](https://www.pdffields.com/excel-to-pdf) |
| [`html-tracker-audit`](https://github.com/pdffields/html-tracker-audit) | Scan HTML documents for third-party scripts, tracking pixels, and beacons | [HTML to PDF](https://www.pdffields.com/html-to-pdf) |

## Architecture Principles

- **Local Browser Execution**: Documents stay in browser RAM; no document bytes are uploaded during conversion, redaction, or inspection.
- **Single-Revision Clean Rebuilds**: Exported PDFs are rebuilt with a single `%%EOF` trailer, scrubbed `/Info` dictionaries, and deleted XMP `/Metadata` streams.
- **MIT Open-Source Audit Tooling**: Standalone zero-dependency CLI utilities verify document structure offline before files leave your machine.

## Contact

Support: [ezra@pdffields.com](mailto:ezra@pdffields.com)
