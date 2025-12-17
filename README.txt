CLEAR PATH TAKEOFF — MVP v5 (FIX: Open PDF does nothing)

Why it happened:
- PDF.js is loaded via an ES module (pdf.min.mjs). That module loads asynchronously.
- The old app.js touched pdfjsLib immediately, which could crash the script before event handlers attached.

Fix:
- app.js now only references window.pdfjsLib at the moment you load a PDF, and shows a toast if it's still loading.

Deploy:
- Replace files in your GitHub Pages repo root with these.
- Hard refresh (Cmd+Shift+R) on Mac.
