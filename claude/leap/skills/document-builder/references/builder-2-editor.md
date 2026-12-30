# Document Builder 2.0: components, page rules and the build loop

Purpose: what each 2.0 building block does, which one to use for each piece of a sample, the page rules that drive the plan, and the per-page build loop. Code lives in `editor-scripting.md`.

## Getting there

Open **Settings ▸ Templates ▸ Documents 2.0** and click **Start Building**. It opens the **Documents** tab (filter: Custom Templates / Leap Library). To start a new template, click **Create New** ("Create New Document Template") and choose **Start A Custom Document** (from scratch) or **Customize A Leap Template** (browse the Leap Library). Existing templates are listed on the hub; to change one, follow safety rule 3: a Draft → its card's **⋮ ▸ Edit**, then ask to Save As a working copy; an Active template → build a new Draft that recreates it, never Save As. Use the app's menus to get there rather than typing a web address: addresses differ between Leap environments. A brand-new builder may open a **"New to the document builder?"** prompt; click **Maybe Later**. Work in the user's open tab.

## Components (block id → component type)

| Build tool | Right-panel settings | Homeowner can fill in? |
|---|---|---|
| Text Block (`text-block` → `leap-text-block`) | Font Size, **Allow customer interaction**, Allow rep editing, typography, background, borders | **Yes** when Allow customer interaction is on |
| Form Field (`form-field`) | Adds a label block (`data-field-role:label`) and a value block (`data-field-role:value`). The value block has **Allow customer interaction** and Allow rep editing; attributes include `data-required` and `data-rep-required` | **Yes** on the value block |
| Checkbox (`checkbox`) | Font Size, Checked by default, **Allow customer interaction**, Allow rep editing | **Yes** |
| Dropdown (`leap-dropdown`) | Label, Options (at least one), **Allow customer interaction**, Allow rep editing | **Yes** |
| Table (`leap-table`) | Rep can add/remove rows. **Table Settings**: per column Type (Text, Number, Dropdown, Checkbox, Formula, Include), **Customer can interact**, Rep can edit; Summary Rows | **Yes, per column** |
| Selection and Signing (`auth-widget`) | Pricing & Options, Upgrades, Signing, Section Labels | **Yes**: picks options and upgrades, signs |
| Signature / Initials | Signer Role, **Required at signing** | The chosen signer |
| 2-Party Block (`two-party-block` → `leap-column-row`) | Two-column row of text blocks | Each text block can allow it |
| List | Font Size, Allow rep editing | No, rep only |
| Heading | Font Size | No |
| Image | Image URL, Replace Image, Alt Text | No |
| Dynamic Image | Advanced ▸ Delete | No; the rep picks the photo |
| Image Gallery | Layout, Gap, captions, Bulk Upload Images | No |
| Job Photo Gallery | Section Title, Layout, captions | No; the rep picks photos |
| Company Logo, Divider, Line Break, Header, Footer | Few or no settings | No |
| Add PDF (Static Content) | Inserts PDF pages | No |
| Worksheet Pricing (`worksheet`) | Connected Worksheet (assigned on the job); Configure Worksheet: **Inherit** (the worksheet's own settings, recommended) or **Manual** (columns: Type, Item Name, Description, Unit, Quantity, Price, Line Total; totals: Subtotal, Tax, Discount, Processing Fee, Total, Tier Total) | No |

Block ids: `section, column-1, column-2, column-3, column-3-7, custom-layout, divider, line-break, image, dynamic-image, gallery, job-gallery, heading, text-block, list, signature, initials, company-logo, document-header, document-footer, worksheet, auth-widget, dropdown, table, form-field, checkbox, two-party-block`.

**Theme panel:** Brand Color; Heading font and color; Text, List and Captions font and color. (There is no other color in Theme.) **Page Design panel:** Frame (None plus 7 styles), **Accent Color** (colors the page frame only; nothing changes with Frame = None), Watermark (text only). **Smart Fields:** about 140, the same family of codes as 1.0's Filled Property list.

## Pick the right component for each piece of the sample

| Sample shows… | Use |
|---|---|
| Homeowner, job, rep or insurance data that changes per job | **Smart field** (`leap-smart-field`). Search the list first; there are many (Smart fields, below). |
| **Company info that doesn't change** (company name, office phone, email, address, "Licensed, Bonded and Insured", payee address) | **Static text** in a text block, **not** smart fields. Make phone, email and address links if asked (`layouts-and-design.md`, Links). |
| A blank line the **rep** fills per job | Value text block with rep editing on (`L.fill`) |
| A blank line the **homeowner** fills while signing | Value text block with customer input on (`L.fill(..., {cust:true})`) |
| A choice **only the rep** makes (for example drip edge color, Y/N options) | **Dropdown** with rep editing on and customer interaction **off** |
| A choice the homeowner makes | Dropdown with customer interaction on |
| A grid with headers (trades, materials, project description lines) | **Table** (`tables-and-pricing.md`) |
| A large free-text area (description of work) | Rep-editable text block with a border and `min-height` |
| Signature lines | **Signature** with a signer role (`selection-and-signing.md`). It **already includes a Signature Date**; don't add a separate "Date" next to it. |
| "Print name" lines and name lines for people on the job | **Smart field**, never a blank line: homeowner `CUSTOMER_NAME`, rep `CUSTOMER_REP`, Job Rep / Estimator (also used for a foreman) `JOB_ESTIMATOR_FULL_NAME`. A "Contractor" line is the company itself: static text. |
| Initials | `leap-initials` |
| Line items with prices from the job's worksheet / estimate | **Worksheet Pricing** (own page) |
| A fixed price list the rep fills in (quantity × unit price = total, with a grand total), such as a QC or change-order sheet | **Table** with Number and Formula columns plus a summary row. It can share a page with other content. |
| Total / Deposit / Balance boxes under a price list | **Table summary rows**. They render under the table, not beside the signature; tell the user. |
| A faded logo behind the content | **Image watermark** (`layouts-and-design.md`). Page Design ▸ Watermark is text only. |
| Pick-an-option + sign + deposit | **Selection and Signing** (locks its page) |

### Layout rules for information lines
- **Homeowner info** can share a line (name + date, city/state/zip + email), or stack in the same column.
- **Rep info goes on its own line.** Never "Homeowner printed name … Rep …" on one row.
- Format **City, State ZIP** with a comma after the city and a space before the ZIP (`L.csz`).
- **Center every signature box within its column** (`L.sig`).

## Images

| Image is… | Use | Why |
|---|---|---|
| **Different on every job** (the homeowner's house on the cover) | **Dynamic Image** (`leap-dynamic-image`) | The rep picks the job's photo when sending. **The default for a cover house photo.** |
| Several job photos (inspection findings, before/after) | **Job Gallery** (`leap-job-gallery`) | The rep selects photos at send time. |
| The same on every job (badges, color swatches, graphics) | **Image** (`leap-image`) or **Image Gallery** (`leap-gallery`) | Uploaded once in the template. |

### The company logo: prefer the Image tool

The **Image** tool can be resized freely (dragged in the builder, or a set width and height). The **Company Logo** tool is harder to size: its `<img>` is generated inside the component, so it only responds to a page CSS rule.

| What's provided | Use | Notes |
|---|---|---|
| A logo file, custom artwork, a header banner, a logo plus mascot or tagline, a co-branded version, or a design where the logo's size matters | **Image** (`leap-image`), **the default** | Full-width banner: `width:100%; height:auto; display:block`. Smaller logo: set `width` or `max-height`/`max-width`, centered with `margin:0 auto; display:block`. |
| The user wants the logo saved in their Leap account to pull in automatically (one template shared by several branches, or a logo that changes often) | **Company Logo** (`leap-company-logo`) | Stays current if the account logo changes. Size it with the page CSS rule in `editor-scripting.md`. Check the account logo is current first; old logos get pulled in. |
| Unclear | **Image**, and say in the hand-off it can be swapped to Company Logo | |

Always cap the logo's height so an uploaded file can't push the page over its limit. Tell the user which one you used.

**Uploading an image for the user** (they attached the file in chat): select the image component (`L.ed.select(comp)`), click **Replace Image** in the right panel, find the upload panel's file input, use the Chrome file-upload tool with the attachment, wait for the thumbnail, then click **Save** in the upload panel. The image's URL lands in the component's `src`. If you can't upload it, tell the user to double-click the placeholder and upload the file (once per page where it appears). For the same image on several pages, see `editor-scripting.md`.

**Badge or logo placeholder:** a `leap-image` with an alt text such as "Manufacturer badge (double-click to upload)" and a fixed box (for example `width:260px;height:70px;object-fit:contain`) shows a small click-to-add placeholder. In Preview it looks smaller than its box until a real file is uploaded.

## Builder rules that drive the page plan

| Rule | Consequence |
|---|---|
| **Pages have a fixed height** (about 1123px in editor coordinates). With a pinned footer, flowing content must end at or below about **1020**; without one, about **1080** (measured from the wrapper's top). | Plan content per page and measure after every page (the build loop below). A one-page sample with a full terms block is tight: plan smaller terms text (about 11px) and fewer, shorter table rows up front. |
| **Overflow reflows automatically.** Components that don't fit move to the *start of the next page* (creating pages as needed), which can cascade and split text or sections into odd wrappers. Reflow can also push one item out of its column into the page body. | Never leave a page overflowing. **Content moved by reflow loses its styling** (its CSS stays with the old page). Don't try to move it back: clear and delete the overflow pages, tighten the page, and rebuild (ask first; `troubleshooting.md`). Heights can also grow after a Save or page switch, so switch away and back (or reload), measure again, and leave about 50px spare. |
| **A footer must sit at the bottom of the page.** | Use the pinned footer (`layouts-and-design.md`) and confirm it in Preview. If you can't get it to the bottom, **don't add a floating footer**: leave it off and tell the user. |
| **Worksheet Pricing must be alone on its page.** | For Good / Better / Best prefer **one tiered worksheet in one slot** (`good-better-best.md`). The title comes from the worksheet at send time; you can't add a heading on that page. |
| **Selection and Signing locks its page** and its auto-created "(continued)" page. | Put comments, color selections and similar content on a separate page *before* it. With one linked worksheet and one signature, no "(continued)" page was created, so check the pagination rather than assume one. |
| Worksheet Pricing and Selection and Signing **must be dragged in through the UI onto a blank page.** | The drop assigns their slot ids (`ws-…`, `aw-…`) and links. Never add them with code. (Tables and dropdowns do get slot ids when added with code.) |
| Selection and Signing auto-links to every worksheet already in the document. | Add the worksheet pages **before** you drop Selection and Signing. |
| The built-in **Header** block is per page with fixed content (logo, company name, address, email, phone); only background and border are editable. | Use it as is, or build your own header section. |
| The built-in **Footer** is pinned, but its content is fixed ("Copyright © [year] [company]"), it isn't droppable, and only background and border are editable. | For a custom footer, use the pinned section technique. |
| **Page CSS rules are per page.** | Re-apply global rules (Company Logo size, table rules) on every page *before* building it. |
| **The builder, Preview and a job document lay things out slightly differently.** In the builder, table headers are taller (they show a "TEXT"/"NUMBER" hint) and rows a little taller; on a job, an "+ Add Row" button and a row-delete ✕ column appear. | Check anything absolutely positioned (footers, watermarks) in all three: builder, Preview and (if the user agrees to a job test) a job document. |
| The Theme font list is limited (Arial, Helvetica, Georgia and similar). | Match the look with color and size. |
| **No full-bleed (edge-to-edge) content.** The page body has about 34px top and 30px side padding, the wrapper clips overflow, and sections default to `max-width:100%`, so negative margins are clipped. Preview also clips to the content area. | Design inside the margins, and tell the user that edge-to-edge photos or shapes from a sample sit inside the margins. |
| **Reflow can scramble a whole template.** Adding something too tall, or a user dragging a section, pushes content onto later pages: a letter split across two pages, brochure pages piled onto the worksheet page, stray pages. | Measure before adding anything big. After any surprise, step through every page and check the page count **before** asking to save. |
| **Page X of N** is Leap's automatic page number, bottom-right of every page just below the content area. It can't be moved or hidden. | Keep bottom-right decorations inside the content area. In the builder they look like they overlap it; Preview is what counts. |
| **Don't edit the same template in two tabs.** Each tab holds its own unsaved copy, and a save from one overwrites the other. | Close extra builder tabs before saving. |

### Page tools
- **Page Actions:** Duplicate, Save as Template, Delete Page. **Save as Template** saves the page for reuse (it then shows under **Add Page ▸ My Page Templates** in any template), but the page template is **Active straight away** and available to everyone in the company: ask first and say so.
- **Page Design panel:** Frame borders, Accent Color, Watermark (text only).
- **Add Page:** New Blank Page, My Page Templates, Leap Library (starters such as "Roof Proposal" and "Certificate of Completion"), Import PDF as Pages. **New Blank Page can land at the end** even with page 1 open, so check where it landed. To make a new first page (a cover), add the page, open **Reorder**, drag its thumbnail to position 1 and click **Apply**.
- **Reorder:** drag the thumbnails, then **Apply**.
- **Stray pages:** an old page can linger after a rebuild and then shows up in job documents. After big rebuilds, step through every page number and ask before deleting leftovers (**Page Actions ▸ Delete Page**, confirm in the dialog). Give each large table its own page.

A good default page order for a roofing quote: Cover (the standard cover in `layouts-and-design.md` unless the user sent an example) → Introduction → Inspection (Job Gallery) → Option pages (worksheets) → Product Selections & Notes → Authorization (+ continued) → Terms & Conditions.

## Component notes

- **Sections:** put content inside a `leap-section`, never straight into the page. Sections can be nested, which is useful for thin color bands (`height` + `min-height` + `background-color`).
- **Columns** (`column-1/2/3/3-7`): column widths set with styles were lost after a page switch on one build, and the cells shrank to fit their content. A row of inline-block sections (`display:inline-block; width:50%`) kept its widths, so use those for bordered info grids and checkbox grids. For bordered grids, set `border` on each column and `border-right:none` on all but the last. For form-style lines, give each column a `border-bottom` and a little top padding.
- **Headings** take the Theme heading color automatically; override with a style. For a black title bar, use a section with `background-color:#000` and a white bold text block.
- **Text blocks:**
  - `<p>` has no margin, so put `<p><br></p>` between paragraphs.
  - **List items inside text blocks are forced to 14px.** Give blocks that contain lists `font-size:13–14px` plus a matching `data-font-size`, or paragraphs and bullets won't match.
  - Always use the component type `leap-text-block`, never the block id `text-block` (that creates an unstyled component that renders with `line-height:0` on the homeowner's page, so lines overlap).
- **Fill-in lines** (`L.fill`, `{cust:true}` for homeowner-filled): an empty value is replaced with the literal text "Enter your text here…" when the page re-renders, which widens the line and can make it wrap. A line break (`<br>`, the `L.fill` default) keeps it blank. After a Save and reload, check the line is still blank; if the placeholder text is back, tell the user. Clicking into a blank line and leaving it empty can bring the placeholder text back, so before Save and Close check that no line shows it, and put the `<br>` back if one does. A homeowner-filled line shows a grey "Enter text" hint on the homeowner's page. Only use a fill-in when no smart field holds the value.
- **Checkbox:** a text block with a checkbox input before the label. Turn on rep editing for a rep checklist (inspection items, roof specs). **On reload, Leap forces checkbox blocks to full width**, so a fill-in next to one drops to the next line and the page grows. `L.cb` wraps the checkbox and its fill-in in separate inline-block sections so they stay on one line: `L.cb(box,'Pitch:',{fill:'100px'})`, `{after:'ft.'}` for a unit, `{w:'50%'}` for a wider cell. **A checkbox with an empty label** sits out of line with its neighbors, and there's no tested fix: the editor strips a non-breaking space label, and `vertical-align` looked right in the builder but wrong in Preview. Give it a short real label where the sample allows (for example the option's name), and check the line in Preview.
- **Dropdown:** options are plain strings. For **rep-only** choices, customer interaction off. A column type in a table applies to every row, so for a one-off choice (like drip edge color) use a separate dropdown instead of a mixed table.
- **Dynamic Image:** `L.dynImg`. The placeholder has rounded corners; pass `square=true` for square photos.
- **Job Gallery / Image Gallery:** after adding one, select it and set Title, Layout (for example "4 columns — 8 images" for color swatches) and Captions in the right panel. **Job Photo Gallery size:** by default (2x2, captions on) it is about **905px tall** at full width, adds a Job Photos title and a blue info note in the builder, and overflows a page with other content. Shrink it with the page CSS in `editor-scripting.md` (about 508px) and measure it before it goes into the flow. When more photos are picked than the layout holds, Leap adds photo pages. The resized gallery hasn't been tested on a job yet. Fallback: a 2x2 grid of Dynamic Images (245px tall each, in two 2-column rows) plus rep-editable caption lines.
- **Notes box:** a NOTES label text block, then a rep-editable text block with `min-height:170–180px`, `border:1px solid #9aa5b8`, `padding:10px 12px`.
- **Worksheet Pricing / Selection and Signing:** drag them onto a blank page from **Build Tools ▸ Job Data**.
- Also available through code: `leap-divider`, `leap-line-break`, `leap-initials`.

## Smart fields

Smart fields are standalone components: they can't sit inline inside a text block, and clicking one in the sidebar appends it to the end of the page, so build them with `L.SF` / `L.sfi`. Search the list (`editor-scripting.md`) **before** turning a field into a blank line; there are fields for insurance, dates, estimators, company names and more. By default they render full width: use `L.kv` for "Label: value" and `L.csz` for City, State ZIP. Use `*_FADDRESS` when space is tight. **When the job has no value, the job document shows the raw `[FIELD_CODE]`.**

- **Homeowner and job:** `CUSTOMER_NAME, CUSTOMER_FNAME, CUSTOMER_PHONE, CUSTOMER_EMAIL, CUSTOMER_FADDRESS, CUSTOMER_ADDRESS, CUSTOMER_CITY, CUSTOMER_STATE, CUSTOMER_ZIP, JOB_FADDRESS, JOB_ADDRESS, JOB_CITY, JOB_STATE, JOB_ZIP, JOB_NUMBER, JOB_ALT_ID, JOB_NAME, JOB_WORK_TYPE, DATE`
- **Job # vs Job Id (same in both builders):** `JOB_ALT_ID` is labeled **Job #** and fills the short number reps see (for example `2026-42`). `JOB_NUMBER` is labeled **Job Id** and fills the long system id (for example `2601-1234567-01`). For a "Job #" line use `JOB_ALT_ID`.
- **Job dates** (Certificate of Completion, contracts): `JOB_CONTRACT_SIGNED_DATE` (Contract Date), `JOB_SCHEDULE_START_DATE` (Begin Construction), `JOB_SCHEDULE_END_DATE`, `JOB_COMPLETION_DATE`, `JOB_MATERIAL_DELIVERY_DATE`. Company license: `CONTRACTOR_LICENSE_NUMBER` (prefer static text when it never changes).
- **The homeowner's company:** `CUSTOMER_RESIDENTIAL_COMPANY_NAME` (Company Name, Residential) or `CUSTOMER_NAME_COMMERCIAL` (Company Name, Commercial). Ask which the user's jobs use.
- **People on the job:** `CUSTOMER_REP, CUSTOMER_REP_EMAIL, CUSTOMER_REP_PHONE` (Salesman / Customer Rep); `JOB_ESTIMATOR_FULL_NAME, JOB_ESTIMATOR_FIRST_NAME, JOB_ESTIMATOR_PHONE_NUMBER, JOB_ESTIMATOR_EMAIL` (Job Rep / Estimator); `JOB_REP, JOB_REP_FIRST_NAME` (Job Rep).
- **Insurance:** `JOB_INS_COMPANY_NAME, JOB_INS_CLAIM_NO, JOB_INS_POLICY_NUMBER, JOB_INS_DATE_OF_LOSS, JOB_INS_CLAIM_FILED_DATE, JOB_INS_ADJUSTER_NAME, JOB_INS_ADJUSTER_PHONE, JOB_INS_ADJUSTER_EMAIL, JOB_INS_DEDUCTABLE_AMOUNT, JOB_INS_RCV, JOB_INS_ACV, JOB_INS_DEPRECIATION, JOB_INS_SUPPLEMENT, JOB_INS_TOTAL`
- **Company** (`COMPANY_*`) fields exist, but **prefer static text** for company info that doesn't change.

## Editor heights vs real output

- In the editor, sections and columns show a `min-height:80px` drop-target aid even when your style says 0. The saved HTML and **Preview** use your styles, so Preview shows the true, more compact layout.
- Reflow is calculated from editor heights, so that padding still uses page space. Keep compact bands out of column rows and set `min-height:0px` everywhere anyway.
- Sizes measured right after building are inflated until images load. Wait about 1 second, then measure with `L.bottoms()`.

## Theme and styling

- **Theme panel first:** set Brand color and Heading color with the left-panel color picker: triple-click the Hex field, type the value without `#`, press Tab, click OK. Later pickers offer the brand color as a swatch.
- Useful patterns: accent band = section with `background-color` + `height`; left-border column = `border-left:2px solid …; padding-left:20px`; short thick divider = attributes `data-divider-thickness:'4px'`, `data-divider-width:'40px'` plus style `border-top:4px solid …; width:40px`.
- **Sidebar accordions** (Build Tools / Smart Fields / Theme / Page Design) shift position when one opens. Take a screenshot after each toggle before clicking again.

## Per-page build loop (prevents reflow cascades)

1. Go to the page, or add one with **Add Page ▸ New Blank Page**. Run the helpers (`references/helpers.md`) again, and confirm which page is showing (`L.where()` and the highlighted page number).
2. Rebuilding an existing page? Show the user which page it is and **ask before clearing it** (`editor-scripting.md`, Clear the page).
3. Re-apply the page CSS rules (Company Logo size, table rules).
4. Build the header, then the body, then the pinned footer last. On a tight page, measure after each big part (a table, the terms) so you catch overflow before it cascades.
5. Wait about 1 second, then check `L.bottoms()`: flowing content ends at or below about 1020 (pinned footer) or 1080 (no footer), and the page count hasn't grown.
6. Too tall? Tighten rather than drop content: font 11–13px, line-height 1.3–1.4, shorter table rows, fewer blank rows when the rep can add rows, smaller `min-height` on free-text boxes, fewer spacers. Leave room for the logo's real size (always cap it).

## Drag-and-drop tips

- Dragging a Build Tools tile works reliably **onto a blank page** or into empty body space. Drops into existing sections often fail silently, so add non-widget content with the helpers instead.
- If the whole window has scrolled (the toolbar sits about 20px higher), drags stop landing. Scroll back to the top first.
- **Don't drag sections with the move handle** to reposition them: Leap treats the section as a block to drop between others, so it can vanish or set off a reflow. Absolutely positioned decorations can't be dragged at all; change their anchor in code.
- The Build Tools list scrolls inside its own panel. Use the find / scroll tools to reach the **Job Data** tiles (Job Gallery, Dynamic Image, Worksheet Pricing, Selection and Signing).
