# QuickToolsHub

**Everything You Need. One Place.**

QuickToolsHub is a clean, privacy-first online utility platform featuring **40 real browser-based tools** for images, PDFs, daily productivity tasks, and software development. Every operation runs locally inside your browser—files never leave your device and no backend server is required.

---

## Design & Architecture

- **Restrained Commercial SaaS Palette**: Pure `#FFFFFF` surfaces over `#FAFBFA` page ground, `#16834A` / `#105F36` emerald accents, `#202722` primary ink, `#69736C` secondary text, and `#E6EAE7` borders
- **Category Icon Colour Coding**: Green (`Image`), Red (`PDF`), Blue (`Daily`), Purple (`Developer`) using uniform 24×24 Lucide-style stroke icons
- **Single-Page Directory Navigation**: Compact white sticky header, search + popular shortcuts hero, category tabs + aligned directory search bar, 4-column desktop tool grid (`3` laptop, `2` tablet, `1` narrow mobile), `Common Questions` accordion, and structured white footer
- **100% Client-Side Engines**: Powered by HTML5 Canvas, Web Crypto (`crypto.getRandomValues`), PDF.js, PDF-lib, jsPDF, Mammoth, QRCode.js, JSZip, UPNG, Pako, and Terser

---

## All 40 Browser Tools

### Image Tools (10)
1. **Image Compressor** (`tools/image-compressor.html`) — Live thumbnail preview, quality/target-KB slider, batch ZIP
2. **Image Resizer** (`tools/image-resizer.html`) — Exact pixels, scale %, social presets, aspect lock
3. **JPG to PNG** (`tools/jpg-to-png.html`) — Lossless PNG conversion + ZIP download
4. **PNG to JPG** (`tools/png-to-jpg.html`) — Transparent background color fill & JPG quality
5. **WebP to JPG** (`tools/webp-to-jpg.html`) — Batch WebP to universal JPG export
6. **Image Cropper** (`tools/image-cropper.html`) — Interactive crop handles, aspect ratios, pixel coordinates
7. **Image to Base64** (`tools/image-to-base64.html`) — Data URI, Base64, HTML `<img>`, and CSS snippets
8. **Image to PDF** (`tools/image-to-pdf.html`) — Sortable multi-image PDF builder
9. **Background Remover** (`tools/background-remover.html`) — Smart flood-fill, eyedropper, feathering, refine brushes
10. **Image Rotator** (`tools/image-rotator.html`) — 90°/180°, custom angle slider, horizontal/vertical flip

### PDF Tools (10)
1. **Merge PDF** (`tools/merge-pdf.html`) — Reorder files, choose per-file page ranges, merge locally
2. **Split PDF** (`tools/split-pdf.html`) — Split every page, chunks, or custom ranges with ZIP download
3. **Compress PDF** (`tools/compress-pdf.html`) — Structural object optimization or image recompression
4. **JPG to PDF** (`tools/jpg-to-pdf.html`) — Convert JPG images to formatted PDF pages
5. **PDF to JPG** (`tools/pdf-to-jpg.html`) — Render PDF pages via PDF.js at 1x–3x resolution
6. **PDF to Word** (`tools/pdf-to-word.html`) — Extract headings and paragraphs into `.docx`
7. **Word to PDF** (`tools/word-to-pdf.html`) — Convert `.docx` or `.txt` files into paginated PDFs
8. **Rotate PDF** (`tools/rotate-pdf.html`) — Rotate individual or all PDF pages losslessly
9. **Extract PDF Pages** (`tools/extract-pdf-pages.html`) — Thumbnail selection, Odd/Even presets, range input
10. **Add Page Numbers** (`tools/add-page-numbers.html`) — Stamp vector page numbers with placement & cover skip

### Daily Tools (15)
1. **QR Code Generator** (`tools/qr-code-generator.html`) — URL, Wi-Fi, Email, Phone QR PNG export
2. **Password Generator** (`tools/password-generator.html`) — Cryptographic passwords & passphrases
3. **Word Counter** (`tools/word-counter.html`) — Words, sentences, paragraphs, reading time, density
4. **Character Counter** (`tools/character-counter.html`) — Characters, UTF-8 bytes, SEO/social/SMS meters
5. **Age Calculator** (`tools/age-calculator.html`) — Exact age breakdown & birthday countdown
6. **BMI Calculator** (`tools/bmi-calculator.html`) — Metric & Imperial BMI with category gauge
7. **GST Calculator** (`tools/gst-calculator.html`) — Inclusive/Exclusive GST with CGST/SGST breakdown
8. **Percentage Calculator** (`tools/percentage-calculator.html`) — Four-in-one percentage & markup solvers
9. **Scientific Calculator** (`tools/scientific-calculator.html`) — DEG/RAD trig, logs, memory, keyboard input, history
10. **Unit Converter** (`tools/unit-converter.html`) — Length, weight, temperature, storage, pressure & more
11. **Text Case Converter** (`tools/text-case-converter.html`) — Sentence, Title, camelCase, PascalCase, snake_case
12. **Remove Duplicate Lines** (`tools/remove-duplicate-lines.html`) — Deduplicate, trim, sort lines
13. **JSON Formatter** (`tools/json-formatter.html`) — Beautify, minify, validate, collapsible Tree View
14. **URL Encoder / Decoder** (`tools/url-encoder-decoder.html`) — Component/Full encode & query param table
15. **Timestamp Converter** (`tools/timestamp-converter.html`) — Live epoch clock & bidirectional date conversions

### Developer Tools (5)
1. **HTML Formatter** (`tools/html-formatter.html`) — Beautify or minify HTML markup
2. **CSS Minifier** (`tools/css-minifier.html`) — Safe CSS minifier (`calc()` & string safe) + beautifier
3. **JavaScript Minifier** (`tools/javascript-minifier.html`) — AST minification via Terser
4. **Base64 Encoder / Decoder** (`tools/base64-encoder-decoder.html`) — UTF-8 text and binary file Base64 codec
5. **UUID Generator** (`tools/uuid-generator.html`) — Cryptographic UUID v4 & sortable UUID v7 generator

---

## Running Locally

Serve the repository folder via any static web server (recommended so PDF.js Web Workers and ESM/static assets load over HTTP):

```bash
npx serve .
```

All 46 HTML pages (`index.html`, 40 `tools/*.html`, `about.html`, `contact.html`, `privacy-policy.html`, `terms-and-conditions.html`, `disclaimer.html`) are static files requiring zero build step or server runtime in production.
