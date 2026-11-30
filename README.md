# Multi-PDF Find & Replace

Find and replace text across many PDFs at once, for example when a company changes its name. Everything runs offline in one HTML file (about 9 MB, because the OCR engine and English model are included). Nothing is uploaded.

## Use it

1. Go to https://instantsolverlab.github.io/multi-pdf-find-replace/ or download `index.html` and open it in Chrome, Edge, Firefox or Safari. Once it's open, no internet connection is needed.
2. Add PDFs or a whole folder. Subfolders are included.
3. Enter what to find and what to replace it with. You can add as many pairs as you need, or import a CSV list.
4. Click **Find matches** and review every match. A preview shows where each one is on the page. Untick any you want to keep.
5. Click **Replace**. Download the new copies as a ZIP or save them to a folder. Your originals are never modified.

## What it changes

- **Page text**, including headers and footers that are reused across pages
- **Comments**: the text, subject and author, plus how they look on the page
- **Form fields**: values, defaults, choices and tooltips, plus how they look on the page
- **Bookmarks**
- **Document properties**: title, author, subject, keywords and XMP metadata
- **File names** (on by default)
- **Text in images** (optional, OCR): scanned pages, pictures and graphics
- **Images**: swap any picture for a new one wherever it appears

Matching options: whole words, match case, keep the capitalisation pattern (ACME→GLOBEX, acme→globex) and regular expressions with `$1` groups. Typographic and straight quotes are treated as the same character.

## How it works

The tool reads each page's content stream and decodes every glyph through the font's encoding and ToUnicode map. It then matches your search against the reconstructed text. Each matched glyph is removed from the stream, and the new text is written in the same position, at the same size and in the same colour. The output is real, selectable text, not an overlay.

- **Fonts**: The document's own font is used when it contains every letter needed. Otherwise the tool uses the closest standard font (Helvetica, Times or Courier, with matching weight and slant) or a TTF/OTF file you supply.
- **Layout**: By default, the rest of the line moves to make room for the new text. If the line would run into neighbouring text, the new words are condensed slightly with horizontal scaling. Other modes keep everything in place or let the text flow freely.
- **Text in images**: Images are read with Tesseract (via tesseract-wasm), which runs inside the file with its English model built in. You can load other `.traineddata` language files. For each match, the old letters are found from their actual ink and painted out from the surrounding colours. The new words are then drawn in the measured size, weight and colour, and the rest of the line moves over to make room when there is space. If the scan already has a hidden OCR text layer, that layer is updated too. Each edited image is read again to check the old wording has gone. Matches with low OCR confidence are flagged and left unticked.
- **Image swap**: Pick an image from your PDFs, or provide a copy of it, then choose the new image. The tool finds every copy by fingerprint, so lightly recompressed versions also match. It puts the new image in the same space, keeping its proportions (centred, left or right) or stretched to fit. PNG transparency is kept.
- **Verification**: Every output file is reopened with PDF.js, which is a separate PDF reader, and searched again. Any old wording that is still present is reported.

## Limits

- Text drawn as vector shapes (outlined lettering) can't be found.
- Text in images is redrawn in a standard sans-serif or serif font, or your own font file. On clean scans it blends in well, but on busy backgrounds the patch can show. Always review the preview.
- OCR adds about 1 second per scanned page.
- Password-protected PDFs are skipped.
- Vertical and CJK-encoded fonts are only partly supported.
- Signed PDFs can be changed, but changing them invalidates the signature.
- PDFs have no paragraphs, so text is never re-wrapped onto another line.

## Licence

MIT. The file includes these libraries:
- [PDF.js](https://github.com/mozilla/pdf.js), Apache 2.0
- [pdf-lib](https://github.com/Hopding/pdf-lib), MIT
- [fontkit](https://github.com/Hopding/fontkit), MIT
- [tesseract-wasm](https://github.com/robertknight/tesseract-wasm), BSD-2-Clause, and [Tesseract](https://github.com/tesseract-ocr/tesseract) with its English model, Apache 2.0

The engine and interface code inside the HTML file are unminified, so the file is its own source.
