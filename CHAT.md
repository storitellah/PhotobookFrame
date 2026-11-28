# Photobook Frame — build chat

A record of the conversation in which **Photobook Frame by [Storitellah](https://storitellah.com)** was reviewed, fixed and published with Claude Code (November 2026).
The user's messages are verbatim. Claude's replies are condensed, and behind-the-scenes tool output (file edits, test runs) is summarised.

---

## 1 · Request

> **User:** *(attached `photobook_frame_pro_1.html`)* Analyse this tool, create a GitHub repo to host the code, and name it Photobook Frame. Check for any bugs and fix them. Make the repo visually interesting in the README and host it on GitHub.io

### Claude

**Analysis.** The upload is a single 5.4 MB HTML file. About 5 MB of that is four sample photos embedded as base64. The rest is a three-column photobook editor built with Tailwind (Play CDN) and Lucide icons:

- a photo library with EXIF parsing (date, camera, exposure, GPS);
- a desk with rulers, draggable guides and magnetic snapping, holding the cover wrap or a double-page spread;
- an inspector with cover/spread templates, paper, book size, fonts, arrange controls, 14 film looks with 7 sliders, and EXIF date stamps;
- a spread timeline;
- PNG export of a spread and print-to-PDF of the whole book.

**Where it lives.** This session could only push to `storitellah/tools-by-storitellah`, so the tool first went in there as its own folder, `PhotobookFrame/`.

**Bug hunt.** The original was first committed unchanged. A headless-browser harness then loaded it with the CDNs served from local copies, and scripted repros confirmed these bugs:

1. Overlapping async renders: rapid slider input left 28 elements on the spread for 2 photos.
2. The margin slider re-added the story template's text boxes on every step (8 after a short drag) and dropped extra photos.
3. Switching cover templates swapped the front and back photos and deleted user text. Switching inside templates also deleted user text.
4. Holding Space to pan also "clicked" the last button pressed. The V/H/R shortcuts in the tooltips did nothing.
5. Double-click to edit text never worked, because the first click rebuilt the DOM.
6. Exported text was squeezed onto one line instead of wrapping, and ignored tracking.
7. The on-screen zoom origin differed from the export, so prints were cropped differently from the preview.
8. Custom backgrounds were stretched in exports.
9. Print came out at Letter size, about 110 dpi, with no font wait.
10. Text disappeared on dark paper.
11. Undecodable uploads were added as broken photos. Damaged EXIF made valid photos fail. A drop outside the drop box replaced the app with the file.
12. The render cache kept a JPEG for every slider position.
13. Date stamps baked in the fallback font. The Google Font loader didn't wait for the font or check that it existed.
14. Canvas filters are missing in Safari before 18, so looks did nothing there.
15. Rulers and snapping used a different custom-size clamp from the layout.
16. Smaller issues: the cover could be duplicated, the Looks tab kept stale photo data, the UTC date was used as the fallback, and there was no warning before leaving.

**Fixes.** All of the above were fixed and re-tested. Template-made items are now tagged (role and slot), so a re-layout keeps user content. Export text is laid out at design size, so wrapping and variable-font optical size match the screen. A pixel fallback for canvas filters matches Chrome to within 0.74/255 on average.

**Branding.** The app is now "Photobook Frame by Storitellah" with a link to storitellah.com. Exports (spread PNGs, the print/PDF and edited photos) carry a small "Photobook Frame by Storitellah · storitellah.com" credit. It's on by default and can be turned off under *Templates → Export*. The visible "Snapseed" labels became "Looks" and "Photo Studio". There's a favicon, a "Download the build chat" link, and this chat embedded in the page.

**README.** A banner graphic, badges, a feature grid, screenshots of the real app and its exports, usage steps, keyboard shortcuts and a table of the bugs fixed.

---

## 2 · Its own repository

> **User:** I want this to have its own independent repo at https://storitellah.github.io/PhotobookFrame/

### Claude

Creating repositories isn't possible from the session, so the user created an empty `storitellah/PhotobookFrame`. Claude moved the tool into it with the app at the root (`index.html`), so GitHub Pages serves it at `storitellah.github.io/PhotobookFrame/`. The README links point there, and `scripts/embed_chat.py` refreshes the embedded copy of this chat. A `.nojekyll` file makes Pages serve the files as they are.

---

## 3 · Generic sample text, everything editable

> **User:** For the preview, remove Luna and Lara texts and put something generic and also make all texts editable, including the back cover text that says Photobook Frame by Storitellah

### Claude

- **Generic sample text.** The sample book is now called "Our Year in Photos", and the back-cover line reads "A COLLECTION OF MOMENTS". Nothing mentions Luna & Lara any more, and the README screenshots were retaken to match.
- **Edit text on the page.** Clicking any text box opens its controls in **Arrange**. Double-clicking lets you type straight onto the spread: Enter adds a line, and Esc or a click elsewhere finishes.
- **Title stays in sync.** Editing the cover title on the spread also updates the book title in the header, so switching cover templates no longer brings the old title back.
- **Editable credit line.** The "Photobook Frame by Storitellah · storitellah.com" line on the back cover can now be edited. Clicking it opens a **Credit text** field under *Templates → Export* with a **Reset** button. Whatever you type there is used on the stage, in PNG and PDF exports and on edited photos. It stays on by default and can still be switched off.

The earlier regression scripts (render race, template merges, export, print, uploads) still pass, alongside new checks for inline editing, title sync and credit editing.

