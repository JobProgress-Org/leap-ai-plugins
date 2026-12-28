# Layouts and design (2.0): covers, footers, links, shapes, watermarks, form pages

Purpose: the tested page designs and visual techniques for Document Builder 2.0, from the standard cover page to pinned footers, clickable company info, corner shapes and image watermarks.

Brand colors here mean the ones confirmed with the user in setup question 2: **primary** (darkest brand color: headings, bands), **accent** (second brand color: strips, borders) and **neutral** (a light tint: boxes).

## Standard cover page (any proposal or contract when the user sent no sample cover)

Don't invent a different design. Top to bottom, all centered:

1. **Top bands:** a 12px primary strip, then a 4px accent strip.
2. **Logo, top center:** `leap-image` with `max-height:110px; max-width:240px; width:auto; margin:0 auto` (upload the logo file).
3. **Template name:** a small eyebrow text block (11px, accent, letter-spacing 0.5px, for example "RESIDENTIAL • REROOF"), then a heading with the template's name (34px, bold, primary, for example "Shingle Roof Proposal"), then a short 2px × 140px neutral divider bar centered under it.
4. **Prepared-for band, above the photo:** a section with a primary background, `padding:12px 16px` and `border-bottom:4px solid <accent>`, holding "PREPARED FOR" (10px, light tint, letter-spacing 1px), smart field `CUSTOMER_NAME` (20px, bold, white, uppercase) and smart field `JOB_FADDRESS` (12px, bold, white, uppercase), all centered.
5. **Dynamic Image of the home:** full width, `height:400px`, directly under the band. The rep picks or uploads the house photo when sending.
6. **Representative box, below the photo:** a section with a light neutral background (for example `#f4f2e8`), `padding:16px 24px` and `border-left:6px solid <accent>`, holding a small label "YOUR <COMPANY> REPRESENTATIVE" (9px, gray, letter-spacing 0.5px), then smart fields `CUSTOMER_REP` (18px, bold, primary), `CUSTOMER_REP_PHONE` and `CUSTOMER_REP_EMAIL` (12px, dark gray), all centered.
7. **Optional pinned footer:** a primary band with a 4px accent top border and white text with the company name and license number (static text).

Spacing: logo section `padding:26px 50px 0`; band and photo section `padding:22px 50px 0`; rep section `padding:22px 50px 0`. It ends about 910px, leaving room for the footer. For a contract, change the heading (for example "Roofing Contract") and keep everything else.

## Quote-style cover (only when the user's sample looks like this)

About 18% header: a 2-column row with the logo image (150px tall) left and a badge placeholder right, 192px section. About 49%: a Dynamic Image of the house, 520px. About 32%: an info band, 335px, holding a 2-column row: left is PROPOSAL (28px, brand color), `DATE`, a tagline, a short accent bar, `COMPANY_EMAIL`, `COMPANY_PHONE`; right has a 3px brand-color left border, `CUSTOMER_NAME` (22px, uppercase), `JOB_ADDRESS`, then City, State ZIP. Put any diagonal shapes on the band's background. Total about 1047px, which fits. Reuse the logo already uploaded in this template rather than uploading it again. Use only taglines the user's own material supports; don't copy the sample's.

## Checklist and form pages (many short labeled lines)

- Build each line as its own compact `leap-section` (`padding:3px 10px; min-height:0`) holding the line's label, smart fields, checkboxes (`L.cb`) and fill-ins. One section per line is easy to measure and keeps a 28-line form page well under the height limit.
- Light-colored rounded bars (`background-color`, `border-radius:6px`, bold 12px text) work well as sub-headings.
- A logo can sit inside a colored header band with `position:absolute; right; top` on the image while the band holds the title text; it renders correctly in Preview.

## Pinned footer (bottom of every page)

- A section with `position:absolute; left:0; right:0; bottom:34px; width:auto` sits at the page bottom, where the built-in footer sits (`L.footer`). **Confirm it in Preview** on each page.
- `L.footer` makes white, bold text by default. For a light footer (pale band, dark text, like many samples) pass a text color and `bold:false`.
- Add it **last** on every page. Keep the page's flowing content ending at or below about **1020** (`L.bottoms()`), so it never runs under the footer.
- Tell the user the footer was checked in Preview, and suggest they confirm it in a sent PDF.
- If the sample's footer can't be reproduced at the bottom, **leave it off and say so**. Never ship a footer floating mid-page.

## Links (clickable company info)

HTML anchors work in any text block; use `L.links.*`:
- phone: `<a href="tel:+15555550142">(555) 555-0142</a>`
- email: `<a href="mailto:office@example.com">office@example.com</a>`
- office address → directions: `<a href="https://www.google.com/maps/search/?api=1&query=…">address</a>`

On colored bands, pass the band's text color (for example `'#ffffff'`) so links aren't default blue. Bold wrapped around a link may not carry into the job document; it still reads fine at a large size.

## Diagonal shapes and corner triangles

- **Triangles are section backgrounds.** There is no shape tool, so draw them with a CSS gradient: `'background-image':'linear-gradient(to bottom right, #1F3A5F 50%, rgba(255,255,255,0) 50%)'` gives a top-left triangle; swapping the colors (`transparent 50%, color 50%`) gives a bottom-right one. Several layers go in one section with comma-separated `background-image`, `background-size`, `background-position` and `background-repeat: no-repeat`. They render in Preview; check a sent PDF the first time.
- **Shapes behind content:** put them on the section's background, then set `background-color:transparent` on every row, column and text block inside it (a 2-column row defaults to white, which hides the shapes).
- **Corner triangles on a page:** append an empty `leap-section` to the page with `position:absolute`, `top:0;left:0` (or `bottom:0;right:0`), a width, `min-height` (with `height:auto`), `z-index:0`, transparent background color and the gradient. It takes no space in the flow. Sizes that clear the text: top-left about 90×100, bottom-right about 110×125.
- **Builder vs Preview:** in the builder an absolute section is positioned from the page edge, but in Preview from the content area, and anything outside that area is clipped. So `top:0;left:0` looks like the paper corner in the builder but sits at the margin corner in Preview; negative offsets get clipped. Always judge in Preview, and keep a top-left triangle clear of the logo and first line of text.
- Styling the page itself (the wrapper) does nothing, so page-level backgrounds aren't possible.
- **Letting the user resize them:** Leap sections only have handles on the left, right and bottom edges, and the height handle writes `min-height`. So give decorations `min-height` and `height:auto`, or height changes won't stick. **Don't give decorations `pointer-events:none`**, or the user can't click to select them. A bottom-anchored triangle grows upward when its bottom handle is dragged down, and grows left when its left handle is dragged left.
- **Warn the user not to drag them** with the move button: a drag removed a triangle and set off a reflow across the template. If one goes missing, recreate it instead of hunting for it.

## Watermark (faded logo behind content)

- **Page Design ▸ Watermark is text only**: a diagonal text with Intensity, color, Size, Single/Tiled layout and a per-page "Show Watermark" toggle. Use it for "DRAFT" or a company name, not a logo.
- **Image watermark technique** (code in `editor-scripting.md`; tested on a job: cells over it stay editable and adding rows doesn't move it). Tell the user it's a workaround built with styles, not a builder feature, so it's worth re-checking after major Leap updates.
- **Anchor it from the top, never the bottom.** On a job the "+ Add Row" button sits inside the table's section, so a bottom anchor pushes the logo down under the summary rows, which have their own background and hide it. Body rows start about 22px lower in the builder than in Preview and on a job, so pick a `top` and `height` that fall inside the body rows in all three. For 8 rows of about 26px: `top:76px`, `height:155px`.
- **Uploading or replacing its image:** clicking it in the builder selects the table cell on top of it, so the user can't select it by clicking. Claude selects it (`L.ed.select(window.WM)`), the right panel shows **Replace Image**, and the upload goes as in `builder-2-editor.md` (Images). If the user wants to replace it later, they need Claude to select it for them. Until an image is uploaded, a faint placeholder shows on jobs.
