<div align="center">
<h1>📑 PDF TOC Studio 📚</h1>

<p>
A modern, privacy-first, 100% client-side web app to automatically detect Tables of Contents in OCR-processed PDFs, inject clickable TOC links and Adobe Acrobat-compatible bookmarks, edit the hierarchy live with undo/redo, and split books into chapters as a ZIP archive—without any server uploads.
</p>

<div align="center">
  <a href="http://paypal.me/R0mb0">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/R0mb0/Support_the_dev_badge/blob/main/Badge/SVG/Support_the_dev_badge_Dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://github.com/R0mb0/Support_the_dev_badge/blob/main/Badge/SVG/Support_the_dev_badge_Light.svg">
      <img alt="Saved you time? Support the dev" src="https://github.com/R0mb0/Support_the_dev_badge/blob/main/Badge/SVG/Support_the_dev_badge_Default.svg">
    </picture>
  </a>
</div>

---

[![Codacy Badge](https://app.codacy.com/project/badge/Grade/00cb2d53230c45ae845a6931998bb895)](https://app.codacy.com/gh/R0mb0/Pdf_toc_studio/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)
[![pages-build-deployment](https://github.com/R0mb0/Pdf_toc_studio/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/R0mb0/Pdf_toc_studio/actions/workflows/pages/pages-build-deployment)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/R0mb0/Pdf_toc_studio)
[![Open Source Love svg3](https://badges.frapsoft.com/os/v3/open-source.svg?v=103)](https://github.com/R0mb0/Pdf_toc_studio)
[![MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/license/mit)
[![Donate](https://img.shields.io/badge/PayPal-Donate%20to%20Author-blue.svg)](http://paypal.me/R0mb0)

<h2><a href="https://r0mb0.github.io/Pdf_toc_studio/">👉 Click here to test the app! 👈</a></h2>

</div>

[![01.png](https://github.com/R0mb0/Pdf_toc_studio/blob/main/Readme_imgs/01.png)](https://r0mb0.github.io/Pdf_toc_studio/)
[![02.png](https://github.com/R0mb0/Pdf_toc_studio/blob/main/Readme_imgs/02.png)](https://r0mb0.github.io/Pdf_toc_studio/)

<hr>

<h2>🚀 Features</h2>
<ul>
<li><strong>100% Local Processing</strong>: OCR text scanning, PDF outline injection, clickable link generation, and chapter splitting run entirely inside your browser. Your PDFs never leave your device!</li>
<li><strong>Smart OCR TOC Detection</strong>: Powered by <code>pdf.js</code>, automatically locates the Table of Contents pages, extracts titles and page numbers, and infers chapter/subchapter hierarchy levels with a live progress bar for large documents.</li>
<li><strong>Clickable TOC Links &amp; Adobe-Compatible Bookmarks</strong>: Uses <code>pdf-lib</code> to embed real hierarchical PDF <code>/Outlines</code> (ready for Adobe Acrobat Reader's bookmark navigation and split tools) plus clickable internal <code>/Link</code> annotations directly over the TOC entries.</li>
<li><strong>Real-Time Auto-Rebuilding Preview</strong>: Inspect your updated document immediately in the left-hand PDF preview pane—every manual change automatically rebuilds the PDF on the fly.</li>
<li><strong>Advanced Manual TOC Editor</strong>: Fine-tune every entry with inline title and page editing, chapter/subchapter indentation, item reordering, global <strong>Page Offset</strong> calibration (to align printed book numbers with actual PDF pages), and a clickable-links toggle.</li>
<li><strong>Persistent Undo / Redo &amp; Reset</strong>: Full history navigation (<code>Ctrl+Z</code> / <code>Ctrl+Y</code>) backed by <code>localStorage</code> so you can step backward and forward through edits, plus a one-click reset button to return to the initial state.</li>
<li><strong>One-Click Chapter Splitter (ZIP Export)</strong>: Split your PDF automatically by top-level chapters or all sections and download the resulting files neatly packaged in a single <code>.zip</code> archive via <code>JSZip</code>.</li>
<li><strong>Built-In Sample Book &amp; Adaptive 3D UI</strong>: Test the entire workflow instantly with a built-in sample PDF, wrapped in a responsive, tactile 3D interface for both desktop and mobile with automatic and manual Dark/Light themes.</li>
</ul>

<h2>🛠️ How it works</h2>
<ol>
<li>Drag and drop an <strong>OCR-processed PDF</strong> onto the upload area, click to browse from your device, or launch the built-in <strong>Sample Book PDF</strong> to test immediately.</li>
<li>Wait a moment while the app scans the document (tracked by a progress bar) and extracts the detected <strong>Table of Contents</strong>.</li>
<li>Review the live PDF preview on the left and use the <strong>TOC Editor</strong> panel on the right to adjust titles, page numbers, indentation levels, or the global <strong>Page Offset</strong>—the PDF rebuilds automatically after every change.</li>
<li>Use the <strong>Undo / Redo</strong> controls if you want to revert or reapply any edit, or hit <strong>Reset</strong> to start fresh.</li>
<li>Click <strong>Download PDF</strong> to save the enhanced document with clickable TOC links and Adobe-ready bookmarks, or use the <strong>Split Chapters</strong> tool to export individual chapters as a <code>.zip</code> file.</li>
</ol>

<h2>🏆 What makes it special?</h2>
<ul>
<li><strong>Zero-Backend, Single-File Architecture</strong>: Pure HTML, CSS, and JavaScript powered by <code>pdf.js</code>, <code>pdf-lib</code>, and <code>JSZip</code>—no installers, no cloud servers, and no upload size limits.</li>
<li><strong>Dual Workflow Compatibility</strong>: Either split your book directly inside the browser into a ZIP archive, or export a bookmark-enriched PDF ready for Adobe Acrobat Reader and other professional PDF tools.</li>
</ul>

<h2>💡 Why use this tool?</h2>
<ul>
<li><strong>Absolute Privacy</strong>: Scanned books, manuals, study materials, and confidential documents stay strictly on your machine with zero network transmission.</li>
<li><strong>Turn Raw OCR Scans into Navigable eBooks</strong>: Ideal for students, researchers, and archivists who want clickable Tables of Contents, proper PDF bookmarks, and clean chapter splits without bloated desktop software.</li>
</ul>

<h2>⚡ Getting Started</h2>

<h3>Online</h3>
<p>Simply visit the <a href="https://r0mb0.github.io/Pdf_toc_studio/">Live Demo hosted on GitHub Pages</a>.</p>

<h3>Local Installation</h3>
<p>Running this tool locally is quick and easy:</p>
<ol>
<li><strong>Clone this repository</strong> or download <code>index.html</code>.</li>
<li><em>(Optional, for 100% offline use)</em> Download <code>pdf.min.js</code>, <code>pdf.worker.min.js</code>, <code>pdf-lib.min.js</code>, and <code>jszip.min.js</code> into a local <code>libs/</code> folder and update the script paths and <code>workerSrc</code> in <code>index.html</code>.</li>
<li>Serve the folder over <code>localhost</code> using a local web server (such as VS Code's <strong>Live Server</strong> or <code>python3 -m http.server 8000</code>)—required by modern browsers to load the local PDF.js Web Worker without CORS restrictions.</li>
<li>Open the local URL in your browser and start organizing your PDFs!</li>
</ol>

<a href="https://github.com/R0mb0/Crafted_with_AI">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://github.com/R0mb0/Crafted_with_AI/blob/main/Badge/SVG/CraftedWithAIDark.svg">
<source media="(prefers-color-scheme: light)" srcset="https://github.com/R0mb0/Crafted_with_AI/blob/main/Badge/SVG/NotMadeByAILight.svg">
<img alt="Crafted with AI" src="https://github.com/R0mb0/Crafted_with_AI/blob/main/Badge/SVG/NotMadeByAIDefault.svg">
</picture>
</a>
