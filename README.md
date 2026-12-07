# Card Maker

A simple gift-message card maker for **The Gulab Co**. Type or paste a customer's gift
message, pick a background, and print cards (6.67 × 4.55 in by default, or 7 × 5, 6 × 4 or a
custom size) on Letter paper with cut lines. Cards render at 300 DPI.

**Live app:** https://harnoor343-bot.github.io/card-maker/

Plain HTML, CSS and JavaScript — no build step. It runs on GitHub Pages, and you can also
open `index.html` directly on your computer.

## Using it

Every print is a **Letter (8.5 × 11 in) sheet** with as many cards as fit, each with its
own message and cut lines for a paper cutter.

1. Under **Card size**, tick the size you want:

   | Size | Cards per Letter sheet (landscape) |
   |---|---|
   | 6.67 × 4.55 in | 2 |
   | 7 × 5 in (greeting card) | 1 |
   | 6 × 4 in (postcard) | 2 |
   | Custom size (type width × height, up to 7.5 × 10 in) | as many as fit — e.g. 3.5 × 2 in gives 8 |

   **Orientation** switches between landscape and portrait cards.
2. Use the **Card 1, Card 2…** tabs to type or paste each message (line breaks are kept;
   long lines wrap automatically). **Every card always prints with its design**, even if
   its message is empty.
3. Choose a background, font, size, colour, alignment, position, text box width and line
   spacing. With **Same design for all cards** ticked, background, font, colour and
   alignment apply to every card; text size and position stay per card. Drag the text to
   move it. **Fit text** shrinks a long message so it fits.
4. Press **Print (Letter)** or **Download PDF**. The small sheet preview shows exactly what
   will print — click a card on it to edit that card.
   Use the **emoji block** above the message to add emojis: favourites are always shown,
   **All emojis** opens every emoji by category, and the search box finds any emoji by name.
5. Press **Clear all messages** to start the next sheet.

Your card size, last font, size, colour, background and calibration are remembered in this
browser.

## Printing and cutting

In the print dialog:

- **Paper: Letter**
- **Margins: None**
- **Scale: 100%** (or "Actual size" — *not* "Fit to page" / "Shrink to fit")
- **Background graphics: on** (Chrome: *More settings → Background graphics*)

When printing the downloaded PDF, use **Actual size / 100%** as well.

Cutting: the cut lines extend from every card edge out towards the paper edges. Line the
cutter blade up with a pair of lines and cut right across the sheet; do the vertical lines
first, then each horizontal line. The background runs 1/16 in past the lines (bleed), so a slightly-off
cut doesn't leave a white edge.

The cut lines are drawn as vector lines at exact positions, and the cards are centred on
the sheet with a 1/4 in gap between them. (For 6.67 × 4.55 in cards, card 1 starts
0.915 in from the left edge and 0.825 in from the top.)

### Print quality

- **Print** sends the message to the printer as real text, so it prints at the printer's
  full resolution (as sharp as text from Word).
- **Download PDF** puts the message on a 600 DPI layer over the background, which is
  near-identical when printed.
- Backgrounds print at their own resolution. The app warns you if a background image is
  under 200 DPI for the chosen card size; for sharp results use images of at least
  300 DPI (e.g. 2001 × 1365 px for a 6.67 × 4.55 in card).
- In the printer's own settings, choose **High / Best quality** and the right paper type
  (e.g. card stock / matte) — "Standard" or "Draft" quality looks soft on card stock.

### Calibrating your printer

Some printers shrink or shift the page slightly even at 100%. To fix that:

1. Open *Printing & cut-line calibration* and press **Print test sheet**.
2. Measure between the cut lines with a ruler (the test sheet prints what they should
   measure for the card size you've picked) and type what you measured into
   **Measured width / height**.
3. Measure from the left and top paper edges to the first cut lines (the expected
   distances are printed on the test sheet). If a line lands short, enter the difference in
   **Move right / Move down** (negative numbers move left / up).
4. Print the test sheet again to check. The calibration is saved in this browser, works
   for every card size, and is applied to Print and Download PDF.

## Adding new backgrounds

1. Make the image landscape, ideally **2001 × 1365 px** (any size works — images are
   cropped to fill the card, or stretched if you choose **Stretch**).
2. Upload it into the `backgrounds` folder on GitHub (*Add file → Upload files*).
3. Edit `backgrounds/backgrounds.json` and add one line for it:

```json
[
  { "file": "my-new-design.jpg", "name": "My new design", "category": "Birthday" },
  { "name": "Gulab Blush", "url": "https://cdn.shopify.com/.../gulab-card-bg-blush.jpg", "category": "Gulab Co" }
]
```

- `file` = the image's file name inside `backgrounds/`
- `name` = what shows under the thumbnail
- `url` (instead of `file`) = an image hosted somewhere else, such as Shopify Files
- `category` = which category button it appears under (Birthday, Anniversary, Love,
  Valentine's, Sorry, Mother's Day, Welcome, Holidays, Thank You, Gulab Co, Blank, Other —
  or any new name, which gets its own button). You can also set it later in the app.

Commit the change and refresh the app after about a minute.

The Gulab Co templates (Classic, Ivory, Blush, Peach, Lavender, Sage, Te Amo) currently
load straight from the store's Shopify Files. To keep them in this repo instead, download
each one from Shopify (*Content → Files*), upload them to `backgrounds/`, and change their
`url` entries to `file` entries.

## Sorting and removing gallery designs

The category buttons above the **Gallery** (All, Birthday, Love, Mother's Day…) show only
that category's designs. Each button shows how many designs it has, and the app remembers
your last choice.

To tidy the gallery, press **✎ Remove / sort designs** (next to the Gallery heading):

- **Remove** under a design takes it out of the gallery.
- The menu next to it changes its category (or **New category…** to make one).
- **Show removed** lists what you removed, each with a **Restore** button.
- **Undo changes** puts everything back the way it was.

Changes apply in your browser straight away. **Save to GitHub** makes them permanent for
everyone: it updates `backgrounds/backgrounds.json` and deletes the removed images from the
`backgrounds` folder, all in one commit. The first time, it asks for a GitHub token: create
one at github.com → Settings → Developer settings → **Fine-grained tokens**, give it access
to this repository only, with **Contents: Read and write**. The token is kept only in that
browser. The live site picks up the change after about a minute. (A deleted image can still
be recovered from the repo's history on GitHub.)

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
- `emoji-data.js` — the emoji list (1,849 emojis with search keywords) used by the emoji block
- `backgrounds/backgrounds.json` — the gallery list
- `backgrounds/` — gallery images
- `lib/jspdf.umd.min.js` — offline copy of jsPDF (the app loads jsPDF from cdnjs first)
