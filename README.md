# Card Maker

A simple gift-message card maker for **The Gulab Co**. Type or paste a customer's gift
message, pick a background, and print it on a **6.67 × 4.55 in** card (rendered at
300 DPI = 2001 × 1365 px).

**Live app:** https://harnoor343-bot.github.io/card-maker/

Plain HTML, CSS and JavaScript — no build step. It runs on GitHub Pages, and you can also
open `index.html` directly on your computer.

## Using it

Every print is a **Letter (8.5 × 11 in) sheet with two cards** stacked on it, each exactly
6.67 × 4.55 in, with cut lines for a paper cutter.

1. Pick **Card 1 · top** and type or paste the first message (line breaks are kept; long
   lines wrap automatically).
2. Pick **Card 2 · bottom** and type the second message. **If card 2 has no message it is
   left blank** (nothing printed there). Untick "Leave card 2 blank if it has no message"
   under *Printing & cut-line calibration* if you'd rather print its background.
3. Choose a background, font, size, colour, alignment, position, text box width and line
   spacing. With **Same design for both cards** ticked, background, font, colour and
   alignment apply to both; size and position stay per card. Drag the text to move it.
   **Fit text** shrinks a long message so it fits.
4. Press **Print (Letter)** or **Download PDF**. The small sheet preview shows exactly what
   will print — click a card on it to edit that card.
5. Press **Clear both messages** to start the next pair.

Your last font, size, colour, background and calibration are remembered in this browser.

## Printing and cutting

In the print dialog:

- **Paper: Letter**
- **Margins: None**
- **Scale: 100%** (or "Actual size" — *not* "Fit to page" / "Shrink to fit")
- **Background graphics: on** (Chrome: *More settings → Background graphics*)

When printing the downloaded PDF, use **Actual size / 100%** as well.

Cutting: the cut lines extend from every card edge out towards the paper edges. Line the
cutter blade up with a pair of lines and cut; do the left and right sides first, then each
top and bottom line. The background runs 1/16 in past the lines (bleed), so a slightly-off
cut doesn't leave a white edge. There's a 1/4 in gap between the two cards.

The cut lines are drawn as vector lines at exact positions (card 1: 0.915 in from the left
edge and 0.825 in from the top; the cards are 6.67 in apart left-to-right and 4.55 in
top-to-bottom).

### Calibrating your printer

Some printers shrink or shift the page slightly even at 100%. To fix that:

1. Open *Printing & cut-line calibration* and press **Print test sheet**.
2. Measure between the cut lines with a ruler: left↔right should be 6.67 in and
   top↔bottom 4.55 in. Type what you measured into **Measured width / height**.
3. Measure from the left and top paper edges to the first cut lines (should be 23.2 mm and
   21.0 mm). If a line lands short, enter the difference in **Move right / Move down**
   (negative numbers move left / up).
4. Print the test sheet again to check. The calibration is saved in this browser and is
   applied to Print and Download PDF.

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
