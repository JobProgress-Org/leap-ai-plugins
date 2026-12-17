# Good / Better / Best and one-template-many-scenarios (2.0)

Purpose: how one tiered worksheet drives a Good / Better / Best proposal in a single Worksheet Pricing slot, which view settings to use, and how to handle one-off differences on the estimate instead of building more templates.

## When to use it

Ask on every quote, proposal or estimate build (setup question 4). Recommend it when the sample shows two or more package or system options (Good/Better/Best, Standard/Premium, shingle lines side by side, "Option 1 / 2 / 3"), the user wants to offer choices or mentions tiers or packages, or **their worksheets already have several tiers** (each tier becomes a package the homeowner picks). Nested tiers (tiers inside a tier) haven't been tested in a document yet; test on a job before relying on them. A real template **normally has just one Worksheet Pricing slot**.

## On the worksheet (job ▸ Estimating)

This is set up on the user's estimates, not in the template. Explain it; only change a worksheet if the user asks you to (see SKILL.md safety rules).
- One worksheet with a **tier** per option (Good, Better, Best), each with a name, a homeowner-facing description, and its line items under it.
- **Check that the tier totals go up Good < Better < Best** before building the document. A copy-paste mistake once made Good equal Best.
- Gear-menu settings that work for a homeowner-facing worksheet: **Hide Pricing** on, **Hide Total** on (the bottom total adds all tiers together, which is meaningless to a homeowner), **Show Tier Total** on, **Show Tier Color** on. Line Items Collapse, Show Tier Subtotals and Show Line Total off. Clicking a tier row collapses its items on screen. These settings matter to a slot set to **Inherit**; a slot set to **Manual** uses its own choices (below).

## In the template

Ask which view the homeowner should see, then add **one** Worksheet Pricing slot on its own blank page (dragged in through the UI), set to **Configure Worksheet ▸ Manual**, and tick these in the right panel:

| View the homeowner sees | Manual columns on | Manual totals on |
|---|---|---|
| **Full detail**: each tier row with its total, then every item with its line total | Item Name, Description, Line Total | Discount, Processing Fee, Tier Total (Total optional, below) |
| **Tier name + description + tier total** ("Good - Essential Roof System — $19,175.00") | none | **Tier Total** only |
| **Tier name + description only** (no prices) | none | none |

- With every column off, the slot shows only the tier rows (name and description), so items stay out of the homeowner's view without collapsing anything.
- The full-detail view runs across several pages. Its **Total** row adds all three tiers (about $70.5K in a test), so leave **Total** off unless the user wants it.
- Prices show rounded to whole dollars ($19,174.98 shows as $19,175.00), in the tables and in Selection and Signing.
- The settings are saved as slot attributes (`data-inherit` = `"false"` for Manual, `data-col-type`, `data-col-item-name`, `data-col-description`, `data-col-price`, `data-col-unit`, `data-col-quantity`, `data-col-line-total`, `data-total-subtotal`, `data-total-tax`, `data-total-discount`, `data-total-processing-fee`, `data-total-total`, `data-total-tier-total`). Read them to verify; never set them in code.
- **On the job**, the rep assigns the tiered worksheet to the slot in **Worksheet Selection**.

## Selection and Signing with tiers

- With **Links to Worksheet totals**, each **tier becomes its own package** ("Good - Essential Roof System (Estimate)", and so on), and the homeowner picks one with **Single Select (Radio)**. One slot = three packages.
- Selection and Signing links to **every** worksheet slot in the document, and its settings can't unlink one. Two slots showing the same tiered worksheet list each tier once per slot (three slots = 9 packages). Keep to one slot, or warn the user.
- Upgrades (for example "High-profile ridge cap", "Ridge venting") can stay unpriced in the template; the rep fills the prices in the job's Signing Widget step ("Enter a price for each to complete this step").

## One template, many scenarios

Users often ask whether they need a separate template for each situation. **They don't.** The template stays the same; the proposal pulls its options, items and prices from the estimate it's created from. Recommend this before building extra templates.

| Scenario | Where it's handled |
|---|---|
| One option instead of Good/Better/Best | An estimate with a **single tier**. Selection and Signing then shows one package. |
| Extras that only apply sometimes (for example specialty vents) | Line items on the tier when they apply, left off when they don't. Mention them in the **tier description**, because a tier-total slot doesn't print the items. |
| "If needed" charges (for example new decking) | A line item named "(If Needed)", or standard per-unit rates on an Additional Charges page in the template. |
| Optional upgrades the homeowner can add | Added by the rep **when creating the proposal**, in the Signing Widget step. No template change. |

### What the proposal shows from the estimate (tier-total view)
- The slot prints the **estimate name as a heading**, then each tier's name, total and description. Line items inside a tier did **not** print, even with Tier Collapse off.
- In Selection and Signing the package label is **"Tier name (Estimate name)"**, for example "Architectural Shingle Roof (Reroof - Single Option)".
- So the estimate name is homeowner-facing: suggest naming estimates something the homeowner can see (for example "Architectural Reroof"), and putting extras in the tier description.

## Building scenario estimates on a job (only when the user asks)

Creating or changing estimates adds records to a job, so do it only after the user says yes, on the job they name (a test job, not a real homeowner's, is best).
- **Variant without touching the original:** the estimate's **⋮ ▸ Edit Estimate**, make the changes, then **Save As** with a new name. The original stays unchanged as long as you never click **Save**. The Save As name box is prefilled with the original's name; select all and retype. After Save As, Leap may jump to the Workcenter; reopen Estimating to confirm both estimates are listed.
- **Tier gear menu:** Add Sub Tier, Create Worksheet, Add Item, Select Worksheet Template(s), Select Measurement, **Tier Collapse**, Delete Tier / Delete Tier With Item(s). With Tier Collapse on, the tier's items are hidden in the editor; turn it off to see and edit them.
- **Rename a tier:** click its name, select all, type, Tab. **Tier or item description:** clicking it opens a rich-text box; click inside, select all, type, then **Save** (sometimes it takes a second click).
- **Add an item:** gear ▸ Add Item (or the **Add Item** link under the tier's items). Pick **Type** (MATERIALS, LABOR, ACTIVITY, MISC, NO CHARGE); the **Item name** box searches catalog products. Click **$ -- / Units** to open the price popover (Price / Unit × Quantity, then ✓).
- **Catalog items with no selling price can't be priced** ("Selling price not defined", Price disabled). Use a **MISC** item with your own name, description, unit and price (a **Save to Catalog** toggle appears under the name). Tell the user why.
- Editing an item description can pop up a stray "You have unsaved changes to this item" for another item; choose **Don't Save** if you didn't mean to change that one.
- Click by coordinates from a fresh screenshot in this editor (`troubleshooting.md`).
