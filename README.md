# Guide Builder

Guide Builder is a super simple, free tool for creating step-by-step slideshow guides. Paste a screenshot, drag a highlight box to the right spot, and add a popup to explain each step, with an animated cursor click showing exactly where to go. Export your guides as a single HTML slideshow that opens in any browser, or as a PDF procedure ready to print. No sign-up, no install, and nothing leaves your browser.

**Try it:** open `index.html` for an introduction, or go straight to `guide-builder.html`.

## Features

- **Highlight boxes and spotlight** to point at the right parts of a screenshot, with more than one box per slide if needed, in a choice of colours with a default you can set
- **Animated cursor clicks and popups** that talk people through each step
- **Zoom**: slides can zoom in on the highlighted area, and viewers can click any screenshot to enlarge it, zoom and pan
- **Drag and drop or paste** screenshots straight in
- **Works on any screen size**, from phones to ultrawide monitors
- **Tags** (e.g. which software or task a step is in), editable and colour-coded
- **Several guides in one slideshow**, with an optional step list, categories on the menu page and your own logo
- **Export** a single standalone HTML slideshow that opens in any browser, offline
- **Export PDF** to print a guide as a procedure, or save it as a PDF
- **Import** an exported slideshow to carry on editing it

## How to use

1. Open `guide-builder.html` in a desktop browser.
2. Use **Manage guides** to name your guides and add descriptions.
3. Click **+ Add slide**, then paste a screenshot with `Ctrl` + `V` (on Windows, `Win` + `Shift` + `S` takes one) or drag an image file onto the page.
4. Drag the highlight box, cursor and popup into place, then write the title, description and popup text.
5. **Preview slideshow** to check it, then **Export slideshow** or **Export PDF**.

## Where your work is saved

Everything runs in your browser. Nothing is uploaded anywhere. Work autosaves in the browser's own storage (IndexedDB), so it stays on that computer and in that browser only. Export regularly to keep a backup, and use **Import** to carry on editing later or on another computer.

## Hosting

There's no build step and no server code. Upload `index.html` and `guide-builder.html` to any web host, or turn on **GitHub Pages** for this repository (Settings → Pages → deploy from the `main` branch).
