# Ki Sell Sheet — front & back

A self-contained, on-brand WYSIWYG editor for the **Ki front/back sell sheet**
(5 flavours: Tokyo Cola, Hokkaido Mint, Maple Coffee, Satsuma Citrus, Yuzu Mint).

Everything lives in a single `index.html` — no build step, no server, works offline.

## What it does
- **Edit every line of copy** live on the front and back pages (click text, or use the side panel). Per-field **text-size** slider too.
- **Swap & adjust every image**: the front hero photo, the back header photo (drag to reposition, scroll/slider to zoom), the **tin** and the **product stack** (replace, resize, move), and both **logos** (replace / resize / move).
- **Autosaves** to the browser (localStorage) — reopen and your edits are still there.
- **Export edits as JSON** to send back to Julia (`Export ▸ Export edits (JSON)`), and **Import** a JSON to load someone's changes. The JSON only stores what changed, so it stays small.
- **Export the design**: print-ready **PDF** (2 pages, US Letter), **PNG** (front + back, ~300 dpi), or a **standalone HTML** copy.

Brand fonts, colours and layout stay locked — only copy, image content/placement and text size are editable.

## Deploy to GitHub Pages
This folder is already Pages-ready (`index.html` + `.nojekyll`).

First create an **empty** repo at github.com/new (name it e.g. `ki-sell-sheet`, **don't** tick "Add a README"). Then copy this whole block — the `cd` on the first line is what matters:

```bash
cd "/Users/juliacompton/Documents/Claude/Projects/Ki Brand/06_Templates/Sell-Sheets/Letter-Studio"
git init
git add .
git commit -m "Ki Sell Sheet"
git branch -M main
git remote add origin https://github.com/jalulia/ki-sell-sheet.git
git push -u origin main
```
Then on GitHub: **Settings ▸ Pages ▸ Build and deployment ▸ Source: Deploy from a branch ▸ `main` / `root` ▸ Save.**

Your editor will be live at `https://jalulia.github.io/ki-sell-sheet/` within a minute or two.

> The `.nojekyll` file tells Pages to serve the files as-is (no Jekyll processing). The page is ~2 MB and fully self-contained, so nothing else is needed.

## Sharing for review
Send anyone the Pages URL. They edit in their browser, then `Export ▸ Export edits (JSON)` and email you the `.json`. You open the same URL and `Export ▸ Import edits (JSON)` to see exactly their version.
