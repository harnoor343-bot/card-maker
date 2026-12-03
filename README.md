# Card Maker

A simple gift-message card maker for **The Gulab Co**. Type or paste a customer's gift
message, pick a background, and print it on a **6.67 × 4.55 in** card (rendered at
300 DPI = 2001 × 1365 px).

**Live app:** https://harnoor343-bot.github.io/card-maker/

Plain HTML, CSS and JavaScript — no build step. It runs on GitHub Pages, and you can also
open `index.html` directly on your computer.

## Using it

1. Type or paste the message (line breaks are kept; long lines wrap automatically).
2. Pick a background: built-in, gallery, or **Upload background** for a one-off image.
3. Choose font, size, colour, alignment, position, text box width and line spacing.
   You can also drag the text on the card. **Fit text** shrinks a long message so it fits.
4. Press **Print** or **Download PDF**.
5. Press **Clear message** to start the next card.

Your last font, size, colour and background are remembered in this browser.

## Printing at the correct size

The page tells the browser the paper is exactly 6.67 × 4.55 in with no margins, and
only the card is printed. In the print dialog:

- **Margins: None**
- **Scale: 100%** (or "Actual size" — *not* "Fit to page" / "Shrink to fit")
- **Background graphics: on** (Chrome: *More settings → Background graphics*)
- Paper size: Chrome uses the card size automatically. If your printer driver asks,
  create a custom paper size of 6.67 × 4.55 in (landscape) and load the card stock.

**Download PDF** saves a PDF that is exactly 6.67 × 4.55 in. When printing that PDF,
use **Actual size / 100%** as well.

### Letter paper + cut marks (for a paper cutter)

Under the preview, set **Paper** to **Letter + cut marks**. Print and Download PDF then use
a normal 8.5 × 11 in sheet with the card centred and cut lines extending from each edge.
Line up the paper cutter's blade with each pair of lines and cut all four sides.

- The background runs 1/16 in past the cut lines (bleed), so a slightly-off cut doesn't
  leave a white edge.
- The cut lines stop 1/4 in from the paper edge so normal printers can print them.
- Still print at **Scale 100% / Actual size** — "Fit to page" would shrink the card.

The app remembers which paper you used last.

## Adding new backgrounds

1. Make the image landscape, ideally **2001 × 1365 px** (any size works — images are
   cropped to fill the card, or stretched if you choose **Stretch**).
2. Upload it into the `backgrounds` folder on GitHub (*Add file → Upload files*).
3. Edit `backgrounds/backgrounds.json` and add one line for it:

```json
[
  { "file": "my-new-design.jpg", "name": "My new design" },
  { "name": "Gulab Blush", "url": "https://cdn.shopify.com/.../gulab-card-bg-blush.jpg" }
]
```

- `file` = the image's file name inside `backgrounds/`
- `name` = what shows under the thumbnail
- `url` (instead of `file`) = an image hosted somewhere else, such as Shopify Files

Commit the change and refresh the app after about a minute.

The Gulab Co templates (Classic, Ivory, Blush, Peach, Lavender, Sage, Te Amo) currently
load straight from the store's Shopify Files. To keep them in this repo instead, download
each one from Shopify (*Content → Files*), upload them to `backgrounds/`, and change their
`url` entries to `file` entries.

## Built-in backgrounds

Plain white, cream with a gold double border, pink-to-blue gradient, light green with
leafy dots, and navy with a gold border. They are drawn by the app itself, so they always
work, even offline.

## Working offline

Opening `index.html` from your computer works for the built-in backgrounds and your own
uploads. Google Fonts, the gallery list and the Shopify templates need an internet
connection (and the gallery needs the online GitHub Pages version). The PDF tool falls back
to the copy in `lib/` if the CDN is unreachable.

## Files

- `index.html` — the whole app
- `backgrounds/backgrounds.json` — the gallery list
- `backgrounds/` — gallery images
- `lib/jspdf.umd.min.js` — offline copy of jsPDF (the app loads jsPDF from cdnjs first)
