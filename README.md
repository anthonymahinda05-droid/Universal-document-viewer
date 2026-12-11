# Universal Document Viewer PWA

A personal-use, static PWA starter. It includes a web manifest, icons, service worker, PDF.js rendering, bounded zoom (50%-400%), PDF page count and navigation, last-read page memory, auto-hiding reader controls, full-screen mode, images, TXT/CSV, DOCX, XLSX/XLSM, and a text-focused PPTX preview.

## Honest format limitations
- PDF: rendered with PDF.js. Standard PDF annotations are shown where supported; the source PDF is not modified. Annotation visibility depends on how the PDF/WPS file was authored.
- DOCX: Mammoth HTML preview; complex formatting may differ.
- XLSX/XLSM: worksheet tables; macros are not run and formulas are not recalculated.
- PPTX: extracts slide text; it does not reproduce exact slide layout, charts, images, fonts, transitions or animations.
- Old DOC/XLS/PPT, password-protected files, and uncommon formats are not supported. Convert them to PDF or modern Office formats.
- Large PDFs can be limited by phone memory/browser performance.
- PDF.js loads from a CDN; DOCX/XLSX/PPTX readers are loaded from CDNs on first use. A first-time offline open of those formats may not work until the libraries have been cached.
- Browser/PWA file-handler support varies. The file picker is the reliable fallback.

## Get a real URL for PWABuilder
PWABuilder needs a publicly reachable HTTPS website URL. This ZIP or a ChatGPT download link is not that URL.

1. Create a GitHub repository named `universal-document-viewer`.
2. Upload the *contents* of this folder to the repository root.
3. In GitHub repository Settings → Pages, publish from the `main` branch and `/ (root)`.
4. Wait until GitHub Pages shows the published HTTPS address. It will resemble `https://YOUR-USERNAME.github.io/universal-document-viewer/`.
5. Open and test that exact address on your phone. Then paste it into https://www.pwabuilder.com/.
6. Review PWABuilder's report and generate an Android package. Test the APK before relying on it.

Do not guess the URL: use the exact published address shown by GitHub Pages. Opening index.html directly as a file does not enable PWA installation or service workers.
