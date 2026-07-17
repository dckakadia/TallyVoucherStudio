Project: TallyStudio

- Workspace root: `c:\Users\dcpc\Desktop\TallyStudio`
- Main app file: `TallyVoucherStudio.html`.
- Sample data: `sample_invoice_text.txt` contains raw PDF text extraction for supplier invoices.
- Purpose: parse supplier invoices, masters, purchase vouchers, and export vouchers as Tally-compatible XML.
- Frontend-only architecture: single-file HTML/JS app with browser file import and XML export.
- Dependencies: `pdf.js` for PDF text extraction, `xlsx` for Excel import.

Current focus and status:

- Working on supplier invoice workflow and parser robustness for pipe-delimited PDF text.
- Parsing is being updated to handle long `|`-separated lines instead of traditional row-separated text.
- Key functions to inspect/edit:
  - `handleInvoice(file)` loads PDF and extracts text lines.
  - `parseInvoices(lines, fileName)` tokenizes raw text and builds invoice objects.
  - `iResolve(inv)` converts parsed supplier invoice objects into voucher-ready data.
  - `buildInvoiceVouchers()` appends voucher objects to `state.batch`.
  - `pinvVoucherXML(v)` generates the final XML for purchase vouchers.
- State and lookup objects:
  - `state.batch` stores generated vouchers.
  - `state.itemMap` maps item names to item masters.
  - `state.partyMap` maps parties/ledgers to ledger names.
  - `state.ledgers` holds available ledger definitions.
  - `cfg()` returns company profile data for XML export.
- Recent parser improvements:
  - Added token normalization for `|` separators.
  - Added label recognition for invoice number, date, GSTIN, party name.
  - Improved item lookup using `resolveItemMap()` to normalize item names.

Known issues / next work:

- Validate `parseInvoices()` against the actual `sample_invoice_text.txt` content.
- Confirm extracted invoice fields include `no`, `date`, `party`, `gstin`, `items`, `taxable`, `cgst`, `sgst`, `roundOff`, and `total`.
- Verify export path through `buildInvoiceVouchers()` and `pinvVoucherXML()`.
- The current workflow may still miss party/GSTIN if they appear in unstructured token sequences.
