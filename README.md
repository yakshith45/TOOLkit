# QuickToolsHub

**Every Tool You Need, All in One Place.**

QuickToolsHub is a fast, bright, privacy-first online utility platform featuring **40 real browser-based tools** for PDFs, images, daily productivity tasks, and software development. Every file operation runs 100% locally inside the user's browser—files never leave the device and no backend server is required.

---

## Key Features

- **40 Working Browser Utilities** across 4 categories (Image, PDF, Daily, Developer)
- **Original Emerald & White SaaS Design** (`#FFFFFF` / `#F7F9F8` surfaces, `#16834A` / `#116638` emerald branding, `#E8F6ED` accents, and distinct category icon colors)
- **Zero Server Uploads**: All image compression, PDF merging/splitting/conversion, text analysis, and code minification happen locally via HTML5 Canvas, Web Crypto, and vendored JavaScript libraries
- **Instant Search & Navigation**: Desktop category dropdowns, `Ctrl+K` / `/` command-palette search modal, live horizontal category filter bar, popular tool shortcuts, and `localStorage` Recently Used Tools
- **Mobile-First Responsive Layout**:
  - Wide Desktop (`1280px+`, `1366×768`, `1440×900`, `1920×1080`): 4-column grid
  - Laptop (`1024px–1279px`): 3-column grid
  - Large Mobile & Tablet (`576px–1023px`, `768px`): 2-column grid
  - Mobile (`320px–575px`, `360px`, `375px`, `390px`, `430px`): 1-column grid, `44px+` touch targets, `16px` mobile inputs to avoid accidental zoom, and slide-down mobile navigation drawer
- **SEO & AdSense Ready**: Individual canonical tool URLs (`tools/<slug>.html`), JSON-LD (`WebSite`, `WebApplication`, `BreadcrumbList`, `FAQPage`), `sitemap.xml`, `robots.txt`, and non-intrusive `.ad-slot` placeholders

---

## Complete Tool Directory (40 Tools)

### Image Tools (10)
1. **Image Compressor** (`tools/image-compressor.html`) — Client-side JPG/WebP/PNG quantization + optional target KB
2. **Image Resizer** (`tools/image-resizer.html`) — Exact pixels, scale %, social presets, aspect lock, batch ZIP
3. **JPG to PNG** (`tools/jpg-to-png.html`) — Lossless PNG conversion + ZIP export
4. **PNG to JPG** (`tools/png-to-jpg.html`) — Custom transparency background fill and JPG quality
5. **WebP to JPG** (`tools/webp-to-jpg.html`) — Batch WebP to universal JPG conversion
6. **Image Cropper** (`tools/image-cropper.html`) — Interactive drag handles, aspect presets, exact X/Y/W/H coordinates
7. **Image to Base64** (`tools/image-to-base64.html`) — Data URI, raw Base64, HTML `<img>`, and CSS background snippets
8. **Image to PDF** (`tools/image-to-pdf.html`) — Multi-image sortable PDF creator with page size & margins
9. **Background Remover** (`tools/background-remover.html`) — Local edge flood-fill, color picker, feathering, and erase/restore brushes
10. **Image Rotator** (`tools/image-rotator.html`) — Quick ±90°/180°, custom angles, and horizontal/vertical flipping

### PDF Tools (10)
1. **Merge PDF** (`tools/merge-pdf.html`) — Reorder files, choose per-file page ranges, and merge locally
2. **Split PDF** (`tools/split-pdf.html`) — Split every page, fixed N-page chunks, or custom ranges with ZIP download
3. **Compress PDF** (`tools/compress-pdf.html`) — Balanced/maximum DPI image recompression or lossless structural optimization
4. **JPG to PDF** (`tools/jpg-to-pdf.html`) — Multi-image JPG to PDF converter with orientation & margin controls
5. **PDF to JPG** (`tools/pdf-to-jpg.html`) — Render PDF pages via PDF.js at 1x–3x DPI with individual or ZIP export
6. **PDF to Word** (`tools/pdf-to-word.html`) — Extract headings and paragraphs into a real `.docx` archive
7. **Word to PDF** (`tools/word-to-pdf.html`) — Convert `.docx` or `.txt` files into paginated PDFs with live editable preview
8. **Rotate PDF** (`tools/rotate-pdf.html`) — Preview thumbnails and rotate individual or all pages losslessly
9. **Extract PDF Pages** (`tools/extract-pdf-pages.html`) — Visual thumbnail selection, Odd/Even presets, or range input
10. **Add Page Numbers** (`tools/add-page-numbers.html`) — Vector page numbering with placement, format, color, and cover-page skip

### Daily Tools (15)
1. **QR Code Generator** (`tools/qr-code-generator.html`) — URL/Text, Wi-Fi, Email, Phone QR codes with PNG export
2. **Password Generator** (`tools/password-generator.html`) — Cryptographic `crypto.getRandomValues()` passwords & passphrases
3. **Word Counter** (`tools/word-counter.html`) — Words, characters, sentences, paragraphs, reading time, keyword density
4. **Character Counter** (`tools/character-counter.html`) — Characters, UTF-8 bytes, and SEO/social/SMS limit meters
5. **Age Calculator** (`tools/age-calculator.html`) — Exact age in years/months/days and next birthday countdown
6. **BMI Calculator** (`tools/bmi-calculator.html`) — Metric & Imperial BMI with visual category gauge
7. **GST Calculator** (`tools/gst-calculator.html`) — Exclusive/Inclusive GST with CGST + SGST split
8. **Percentage Calculator** (`tools/percentage-calculator.html`) — Four-in-one percentage, share, change, and discount/markup solvers
9. **Scientific Calculator** (`tools/scientific-calculator.html`) — DEG/RAD, trig, log/ln, factorial, memory, keyboard input, history
10. **Unit Converter** (`tools/unit-converter.html`) — Length, weight, temperature, area, volume, speed, time, storage, pressure, energy
11. **Text Case Converter** (`tools/text-case-converter.html`) — UPPER, lower, Title, Sentence, camelCase, PascalCase, snake_case, kebab-case
12. **Remove Duplicate Lines** (`tools/remove-duplicate-lines.html`) — Case-insensitive, trim, empty-line removal, and sorting
13. **JSON Formatter** (`tools/json-formatter.html`) — Beautify, minify, validate, key sorting, and collapsible Tree View
14. **URL Encoder / Decoder** (`tools/url-encoder-decoder.html`) — Component/Full URL encode/decode + live query parameter parser
15. **Timestamp Converter** (`tools/timestamp-converter.html`) — Live Unix epoch clock and bidirectional date/timestamp conversions

### Developer Tools (5)
1. **HTML Formatter** (`tools/html-formatter.html`) — Indentation-configurable HTML beautifier and minifier
2. **CSS Minifier** (`tools/css-minifier.html`) — String-, `url()`-, and `calc()`-safe CSS minifier and beautifier
3. **JavaScript Minifier** (`tools/javascript-minifier.html`) — AST-level JavaScript minification via Terser
4. **Base64 Encoder / Decoder** (`tools/base64-encoder-decoder.html`) — UTF-8 text and binary file encoding, standard or URL-safe
5. **UUID Generator** (`tools/uuid-generator.html`) — Bulk cryptographic UUID v4 & sortable UUID v7 generator + validator

---

## Project Structure

```text
TOOL/
├── index.html                  # Homepage (Hero, Category Filter Bar, 40-Tool Grid, Popular, Recent, FAQ)
├── about.html                  # About Us
├── contact.html                # Contact Us (client-side validation + mailto preparation)
├── privacy-policy.html         # Privacy Policy
├── terms-and-conditions.html   # Terms & Conditions
├── disclaimer.html             # Disclaimer
├── sitemap.xml                 # XML sitemap covering all 46 pages
├── robots.txt                  # Crawler directives
├── README.md                   # Project documentation
├── assets/
│   ├── css/styles.css          # Mobile-first Emerald & White SaaS stylesheet
│   ├── img/favicon.svg         # Original QuickToolsHub lightning icon
│   ├── js/
│   │   ├── tools-data.js       # Master registry of all 40 tools, steps, FAQs, keywords
│   │   ├── core.js             # Reusable dropzone, validation, status banner, download & ZIP helpers
│   │   ├── ui.js               # Header dropdowns, mobile drawer, Ctrl+K modal, search & filtering
│   │   ├── tool-init.js        # Individual tool page bootstrapper & recent tool recorder
│   │   ├── tools-image.js      # All 10 Image tool engines
│   │   ├── tools-pdf.js        # All 10 PDF tool engines
│   │   ├── tools-daily.js      # All 15 Daily tool engines
│   │   └── tools-dev.js        # All 5 Developer tool engines
│   └── vendor/                 # Locally vendored offline browser libraries
│       ├── pdf-lib.min.js
│       ├── pdf.min.js
│       ├── pdf.worker.min.js
│       ├── jspdf.umd.min.js
│       ├── qrcode.min.js
│       ├── jszip.min.js
│       ├── mammoth.browser.min.js
│       ├── html2canvas.min.js
│       ├── upng.js
│       ├── pako.min.js
│       └── terser.min.js
└── tools/                      # 40 SEO-friendly individual tool HTML pages
```

---

## Local Testing & Deployment

Serve the static folder with any HTTP server (no build step or backend required):

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`. Deploy directly to GitHub Pages, Cloudflare Pages, Netlify, Vercel, or any static host.
