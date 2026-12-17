# Novel Splitter

Novel Splitter turns a plain-text novel into editable chapters in your browser.
It detects common English and Chinese headings, supports custom regular
expressions, and exports a ZIP of text chapters or a themed EPUB 3 book.

[Open Novel Splitter](https://s4daharu.github.io/Novel-Splitter/)

## Split and export a novel

1. Choose a `.txt` manuscript. Start with auto-detected encoding or choose
   UTF-8, GBK, or Big5 if the preview looks wrong.
2. Pick a chapter heading pattern and review the matches. Cleanup rules remove
   matching text before splitting, so keep a copy of your original.
3. Select **Process & Edit Chapters**. Review, reorder, or edit the chapters,
   then choose **Download ZIP** or **Download EPUB**. Title, author, cover image,
   and theme are optional EPUB settings.

The browser can save your working session locally. Export finished work before
clearing site data or moving to another device. No Gemini key is needed.
ZIP and EPUB exports depend on the JSZip script loaded from a CDN.

## Run locally

With Node.js and npm installed:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite. Run `npm run build` to produce `dist/`.
The [GitHub Pages workflow](.github/workflows/deploy.yml) builds and deploys
the site from `main`.

No license file is included in this repository.
