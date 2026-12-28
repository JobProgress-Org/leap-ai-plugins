# Document Templates 1.0 and merge groups (legacy builder)

Purpose: everything for the legacy 1.0 builder (one page per template, merge groups that stitch them into a proposal), plus how to move a 1.0 proposal or merge group to 2.0. The model-editing code is in `editor-scripting.md`, Part B.

Where: **Settings ▸ Templates ▸ Document Templates** (new or existing template). **Each template is ONE page**; a proposal stitches templates together in a merge group, so build one page per template.

## Golden rules

1. **Everything lives inside a Container Column.** No element sits at the root of the page, not even a Line Break or Spacer. Use multi-column containers (Total Column 2, 3, …) to place things side by side.
2. **Fill the page so the footer sits at the bottom.** Add `<br/>` at the start of the footer tagline Text element and/or Line Break elements inside containers until the footer reaches the bottom.
3. **Overflow check:** open Preview (the eye button) and look at the gray page corners. Small gray folds are normal; arrows or triangles mean the content spilled onto a second page. The content area is 734px wide by about 1054px tall (Standard); keep it at or under about 1050px. To fix, remove line breaks first, then shorten input rows (for example 36px to 30px), rather than deleting content.
4. **Don't save without approval.** Make the edit, check it in Preview, then stop and let the user review. Save only when they say so. To make a variant of a saved template, use **Save As** (with **Save in Merge** checked if it belongs to a merge group), not Save. After any save, **reload and confirm the change persisted**; a Save click sometimes doesn't stick. **There's no Draft in 1.0:** every save makes the template available to reps on jobs at once (a Save As copy too), so say so when you ask to save.
5. **Don't make anything up.** Every claim about the user's company must come from their website, a public review profile, or material the user provides. No invented reviews, warranties (for example "lifetime"), financing, "licensed & insured", owner names or titles, or photos of unverified people. If a mockup has unverifiable items, swap in verified equivalents and list the swaps. Quote real reviews word for word with the name as shown and the source (for example "- Jamie R., Google review"). Cite sources in the reply.
6. Ask before downloading images from the user's website (filename, source, size).

## Footer

Match the user's footer on every page. Example: a Text element with the company slogan in the brand color (20px bold) over `COMPANY LLC | phone` (14px bold), then an Image element with their stripe band graphic, full width (734px), 40–100px tall.
- When you push the footer down with leading `<br/>`s, put any footer background color on an inner `<div>` in the Text element, not on the container's style; otherwise the color fills the whole padded area above the footer.
- Measure in **Preview**, not the editor: the editor's page section can grow past its 1054px minimum while Preview measures 1038px and fits on one page with normal corner folds. Each `<br/>` adds about 25px.

## Builder mechanics

- A new template opens a Page Size dialog: **Standard** or **Legal**, then **Set**.
- Drag-and-drop into containers is unreliable; build by editing the page model (`editor-scripting.md`, Part B).
- A label and an Input Box share a line only if their widths fit in the column (a 2-column container gives each about 367px); otherwise the input wraps under the label in Preview.
- An Input placed right after a narrow Text element in the same column sits inline (for example "Dear" + homeowner name). Input rows step in 22px minimum. A Text label adds about 15px of left padding in the editor and about 5px in Preview and the PDF.
- Text elements render inline HTML (divs, tables, `<img>`), but **`<style>` is stripped on save**; use inline styles only.

## Elements: who can fill in what

| Element (`type`) | Right-panel settings | Homeowner can fill in? |
|---|---|---|
| Text (`label`) | Need Counter, Block Editing. Developer Only: Class and a **Customer Input** checkbox | **No in practice.** With Developer Only ▸ Customer Input checked, the homeowner still couldn't type in it. Use an Input Box or Text Area. |
| Input Box (`input`) | Filled Property, Reference Table, Max Length, Color, Text Align, Default Value, Class, Value(%), Method | **Yes**: For Public Page ▸ **Customer Input** |
| Text Area (`textarea`) | Same as Input Box | **Yes**: For Public Page ▸ **Customer Input** |
| Selection Container (`col1` + `powerform/container`) | Border Required, **Multi Selection**, Total Column, BackGround. Developer: Class, CSS Class, Attr Col-Data | **Yes**: For Public Page ▸ **Customer Selection** |
| Selection Sub Container (`powerform/container-sub`) | Border Required, BackGround | Follows the parent |
| Signature (`sign`) | Signer: None, Customer Rep, Job Estimator, Customer, Customer 2, Customer 3 | The chosen signer |
| DropDown (`dropdown-element`) | Options set on the element | **No**, rep only (the rep's pop-up has **Add New** for a one-off value) |
| Checkbox (`switch`), Multi Choice Option (`multi-choice`) | None | **No**, rep only |
| Table (`math`) | Set hidden Column, Configure | **No** |
| Image (`img`), Dynamic Logo (`dynamic-logo`) | Upload, Height, Width / none | No |
| Dynamic Image (`dynamic-image`) | Reference Table | No; the **rep** picks the photo per document |
| Container Column(s), Spacer, Line Break, Projects | Border, Total Column, BackGround / none | No |

Set customer input and signers by clicking the checkboxes in the right panel. For an "Other" choice the rep types in, put a fill-in Input Box next to the dropdown. If the homeowner must choose from a list, use Selection Container tiles, or suggest 2.0.

**Selection Container tiles:** Leap places each tile's **Click to Select / Selected** button absolutely at the tile's bottom-left; it can't be moved or centered. Left-align the tile content (name above the image, a spacer below) so it lines up and the button doesn't hide the name.

## Filled Property keys

The key goes in an Input Box's Filled Property; **Preview doesn't fill them**, so they only show on a job. Besides `CUSTOMER_NAME`, `CUSTOMER_SEC_AND_FULL_NAME`, `CUSTOMER_NAME_COMMERCIAL`, `CUSTOMER_FADDRESS`, `JOB_FADDRESS`, `CUSTOMER_REP(_PHONE, _EMAIL)` and the insurance keys (same as 2.0's smart fields), there are:
- Company: `COMPANY_NAME, COMPANY_EMAIL, COMPANY_PHONE, COMPANY_FULL_ADDRESS, COMPANY_WEBSITE_URL, CONTRACTOR_LICENSE_NUMBER(_2, _3), CONTRACTOR_LICENSE_NUMBERS`
- Billing: `CUSTOMER_BILLING_NAME, BILLING_FADDRESS, BILLING_ADDRESS, BILLING_CITY, BILLING_STATE, BILLING_ZIP`
- Job contact person: `JOB_CON_PER_FULL_NAME, JOB_CON_PER_EMAIL, JOB_CON_PER_PHONE(_C, _H, …), JOB_CON_PER_FULL_ADDRESS`
- Job money and dates: `JOB_PRICE, JOB_AMOUNT, JOB_TAX, JOB_TAX_AMOUNT, JOB_CHANGE_ORDER, JOB_CONTRACT_SIGNED_DATE, JOB_COMPLETION_DATE, JOB_MATERIAL_DELIVERY_DATE, JOB_SCHEDULE_START_DATE, JOB_APPOINTMENT_START_DATE`
- Other: `JOB_CUSTOMER_WEB_PAGE, CUSTOMER_REP_PROFILE_URL, JOB_DIVISION, PRIME_CONTRACTOR_*`
- `JOB_ALT_ID` is "Job #" (the short number reps see); `JOB_NUMBER` is the long "Job Id".

**Addresses:** `CUSTOMER_ADDRESS/CITY/STATE/ZIP` are the homeowner's **mailing** address. For the property use `JOB_FADDRESS` (one line) or `JOB_ADDRESS`, `JOB_CITY`, `JOB_STATE`, `JOB_ZIP`. Ask which belongs on the cover. Fixed-width boxes can't line up text of different lengths; a **full-width centered banner** lines up best.

## Images, photos and widgets

- **Upload:** select the image element, then use the Properties panel's file input ("Click here to upload file") with the Chrome file-upload tool. Re-uploading the same filename may not fire; rename the file.
- **Images inside a Text element** (signatures, QR codes, badges in cards): see `editor-scripting.md`, Part B.
- Fonts may be missing in Leap's PDF renderer: bake script signatures and text-over-photo banners into images.
- **Recreating a PDF cover:** render it with `pdftoppm` at about 734px wide ×2 (`-scale-to-x 1468 -scale-to-y -1`), remove the dynamic text, slice into horizontal bands, and put dynamic fields (input boxes) in their own row; a 3-column container with a colored BackGround can hold a centered name/address box between two side image slices.
- **Dynamic Image** for any photo that changes per job (the cover house photo). In a document the rep clicks it and uploads in the **Attachment** pop-up or picks from Photos & Files. **Nothing can overlap it**: if the design had stripes over the photo, end the static art at the photo's edge and tell the user what changed.
- **Iframe widgets** (such as a manufacturer's interactive shingle viewer in a Text element) work on the homeowner's web page but print **blank** in the PDF.

## Layout tips

- Side-by-side blocks that must line up: put each pair in its own 2-column container row with a fixed height.
- Signature rows: one table with separate rows for signature, line, name and title (vertical-align top) so both people line up.

## Merge groups

- A **merge group** (for example "Roof Proposal 2026") bundles several 1.0 templates into one proposal. Manage it from **Tools ▸ Document Templates**, in the group's **Edit** screen: **Add Template**, **Reorder**, remove pages. Ask before each of these changes. Templates made with Save As + **Save in Merge** can be added.
- **Creating one** (ask first): Tools ▸ Document Templates ▸ **Create ▾ ▸ Create Group Merge**. Only templates with the grey **Merge** badge can be picked. Click them in page order, check the order on the **Selected Templates** tab, then (with the user's yes) click **Create** and type the group name.
- The first Save of a new 1.0 template opens **Add Template** with Title, Trades (All) and a **Save in Merge** checkbox. After saving, Leap may jump to the last job that was open instead of the template list.
- **One template can print as two PDF pages**, and pages can't be inserted in the middle of a template. An image sheet requested "after page 1" of a two-page template lands after page 2; say so.

## Merged documents on a job (only when the user asks for a test)

Ask first, and use the job the user names (a test job is best).
- Reps create it with **Documents ▸ Create ▸ Merged Document**: select the group, plus the system **Image(s)** template for a job-photo sheet (or **Selling Price Sheet**), then **Create**.
- The **+** below the page list adds templates (for example Image(s)): click its arrow button, then **Update ▸ Yes**. Image sheet: select the Image(s) page ▸ **Add Image(s)** ▸ **Upload** ▸ file input ▸ **Attach File(s)**; each photo gets a note box.
- The rep picks dropdown values in a **Select Option** pop-up.
- Filled Property values (homeowner name, address) can take a few seconds to appear; wait before deciding a field is blank.
- For a test: fill sample rep values (prices, colors, a warranty including Other with typed text), add stock or attached photos to the dynamic images and image sheet, and leave homeowner-only parts (signatures, initials, selections) blank. Save it with "TEST" in the name only if the user said yes to saving it.
- Duplicate pages in a test proposal (several cover options, two versions of a page) confuse people. Explain each one in the hand-off.
- **Signing on the homeowner's page:** clicking the Signature box does nothing. The homeowner clicks **Accept**, which opens the signing pop-up (type or draw), then **Save & Accept Document**. Values typed into Customer Input boxes carry into the accepted copy, and the signature lands in the Customer box with the date. The homeowner's page also has a built-in **Financing Options** tab. Sharing or sending the document is the user's call; never send it.

## Wrap-up (1.0)

Tell the user which tab holds the work (its title), whether it's saved (and that a saved 1.0 template is available to reps right away), whether to use Save or Save As, which fields the homeowner can change, what was verified versus swapped, and the sources.

---

## Moving a 1.0 proposal or merge group to 2.0

| In 1.0 | In 2.0 |
|---|---|
| Merge group of several templates | One template with several pages, in the same order. Confirm which pages to drop or reorder. |
| Iframe widget (interactive shingle viewer) | Not possible. Use a **static image** (for example a manufacturer color chart the user sends) plus a **homeowner dropdown** for the actual choice. |
| Selection Container tiles | A homeowner dropdown with a "To Be Determined" option so the homeowner can sign before choosing. |
| Rep-only dropdown plus an Other fill-in box | A dropdown with "Other" plus a fill-in line (rep or homeowner, as asked). |
| Image(s) sheet added at document creation | A **Job Gallery** page. |
| Dynamic Image cover photo | Dynamic Image. Graphics still shouldn't overlap the photo. |
| Optional Upgrades page with rep-filled prices | **Selection and Signing** with Upgrades on, so selections change the total. It locks its page, so plan where the main signatures go. |
| Header logo pulled from the account | Check the account logo is current first (old logos get pulled in). Prefer the Image tool with the file the user sends. |

Before rebuilding, write the page map and list the files you need from the user (logos with transparent backgrounds, color charts, product images). Use placeholders until they arrive. Never invent product names or colors; copy them exactly as the user gives them, capitalization and punctuation included (for example "Summit XR Shingle", not "Summit X.R. shingle").
