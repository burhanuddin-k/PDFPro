# PDFPro

A polished, responsive, iLovePDF-inspired PDF tools website starter. Built with plain HTML, CSS and JavaScript so it can run locally without a build step.

## Run locally

Open `index.html` in your browser. For best compatibility, run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Implemented tools

- Merge PDFs
- Split / extract selected pages
- Delete selected pages
- Rotate all, odd or even pages
- Reorder pages
- Images to PDF (JPG and PNG)
- PDF to text
- PDF to JPG / PNG
- Add text watermark and page numbers
- Stamp text on pages
- Edit PDF metadata
- Crop page margins
- Grayscale PDF
- Flatten / rasterize PDF
- Browser-side PDF rebuild/optimization attempt

Advanced features such as OCR, true Word conversion, password encryption/decryption, digital signatures, damaged-file repair, comparison and HTML-to-PDF are marked as coming soon where not implemented.

## Notes

- PDFPro has no server or upload backend; supported operations run in your browser.
- PDF.js, pdf-lib, jsPDF and Google Fonts load from third-party CDNs, so an internet connection is needed.
- Raster-based tools can increase file size, rasterize text, remove interactive features and use substantial memory. Keep originals and review output.
- Compress PDF is a basic browser-side raster rebuild, not a guaranteed lossless compressor.
- Before public launch, add a privacy policy, terms, sitemap.xml, robots.txt and cross-browser testing.

## Files

- `index.html` — page structure
- `styles.css` — responsive design
- `app.js` — tool listing and PDF operations
- `favicon.svg` — site icon
