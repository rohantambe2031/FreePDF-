# FreePDF — MVP 2

A responsive browser-based PDF editor starter.

## Current features
- PDF upload with a 50 MB per-file check
- PDF page previews
- Add text to a page
- Add PNG/JPEG image to a page
- Draw and place a signature
- Visually cover an area and place replacement text
- Merge PDFs
- Rotate pages
- Delete selected pages
- Extract selected pages
- Download modified PDF

## Run
Extract the ZIP and open `index.html` in a modern browser with internet access. The app loads PDF.js and pdf-lib from public CDNs.

## Important accuracy and product notes
- “Cover & replace text” paints a white rectangle over the selected area and places new text. It does NOT modify the original embedded text objects. It is a visual workaround and may not match the original font/layout.
- Adding text/images/signatures is overlay-based.
- OCR, true text-object editing, PDF-to-Word conversion, form filling, password workflows, advanced compression and redaction are not implemented.
- The 50 MB limit is a per-file UI check, not a guarantee that every 50 MB PDF can be processed on every device. Browser memory varies.
- Some encrypted, malformed or advanced PDFs may fail.
- Files are processed in the browser by this code; CDN scripts are downloaded from third parties. For a serious public launch, pin and self-host audited dependencies, test security/accessibility, and publish clear privacy/terms pages.
- Review every output before relying on it.
