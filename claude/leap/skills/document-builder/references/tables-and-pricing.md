# Tables and pricing (2.0): columns, formulas, summary rows, homeowner-picked rows

Purpose: how Document Builder 2.0 tables behave (column types, formulas, Total / Deposit / Balance rows, Include columns, cash and card totals) and the gotchas that only show up on a job.

## What a table can do

- Column types: **Text, Number, Dropdown, Checkbox, Formula, Include.** A column's type applies to every row.
- Per column: **Customer can interact**, **Rep can edit**, **Required at creation**.
- Table level: **Rep can add/remove rows** (`data-allow-rep-row-management`). Setting it in code doesn't always update the right-panel checkbox, so select the table and make sure it's checked.
- Default is 3 body rows.

## Before you build a priced table (found on a test build)

- **`L.table` makes plain text tables only.** It can't add Number, Formula or Include columns or summary rows. For any table with amounts or totals, build the `data-config` yourself at creation (Editor scripting, below).
- **Amounts can show 0.00 in the builder and Preview** until a value is typed into a cell. Numbers placed in cells by code don't trigger the recalculation. Tell the user, and check the totals by typing a few amounts on a job if they agree to a job test.
- **Numbers show without `$` or thousands separators** (for example `13000.00`, not `$13,000.00`) in Number and Formula cells. If the sample shows currency formatting, say in the hand-off that the table shows plain numbers.
- **Summary rows have Leap's own styling.** A sample's colored totals row (for example a light tint behind Total) isn't kept automatically; set it with a page CSS rule on `.leap-table tr.leap-table-totals-row td` and check it in Preview.

## Formula columns

A formula column multiplies, adds, subtracts, divides or takes a percent of Number columns **in the same row**. Operators: `multiply`, **`sum`** (not `add`; `add` silently returns 0), `subtract`, `divide`, and `percent` (first operand × second ÷ 100).

- There are no constants, so a fixed rate (for example 103 for +3%) needs its own Number column, and **rows a rep adds on a job start every Number cell at 0**, so that rate is 0 on new rows.
- Formula columns are computed left to right, so one formula column can use another one to its left.

## Summary rows (Table Settings modal)

First pick the **Subtotal column** (the number or formula column to add up). Then add rows:
- **Column total**: sum of a column. Don't also use it on the subtotal column, or it's counted twice (the modal warns you).
- **Adjustment**: a value, `$` or `%` of the running total, `+` or `−`. A subtractive row shows as negative (for example `-$6250.00`).
- **Total (running total)**.

**Total / Deposit / Balance:** Total (running total) "Total" → Adjustment 50 % subtractive "Deposit (50%)" → Total (running total) "Balance". Reps can't change summary rows on a job. They render **under** the table, not beside the signature; tell the user.

### How the totals calculate
A running total starts at the sum of the subtotal column over included rows (or 0 when none is set). Then each row in order:
- **Column total** (`aggregate`): sum of its source column over included rows, added to the running total; shows under its source column.
- **Adjustment** (`adjustment`): flat value or percent of the running total, additive or subtractive, added to the running total; shows the adjustment amount in the last column.
- **Total** (`total`): shows the running total in the last column.

### Two sets of totals in one table (cash, then card)
Hidden helper rows still change the running total (hiding them: Editor scripting, below). Pattern: aggregate Cash → adjustment 25% "Deposit" → hidden subtract 40% (1.25 × 0.6 = 0.75) → total "Balance" → hidden subtract 100% (reset to 0) → hidden aggregate Cash → adjustment 3% "Card Processing Fee" → total "Card Total" → adjustment 25% "Deposit" → hidden subtract 40% → total "Balance". Check the math on a job if the user agrees to a job test.

## Homeowner picks rows: the Include column

Type `include` with **Customer can interact** on (and optionally included by default). Unticked rows are left out of every total and look faded. Ticking on the homeowner's page recalculates the totals at once.
- The homeowner's ticks don't persist if the page reloads before Accept.
- After Accept, the ticks, the recalculated summary rows (for example Total $1300 / Deposit -$650 / Balance $650), dropdown choices and typed text all carry into the accepted copy.
- Include-table totals are **separate** from Selection and Signing: they don't add to its Estimated Total. Say so in the hand-off when a template has both.

**Upgrade table with cash and card totals** (a tested layout): columns Item (text) | Add (include) | Price (Cash or Check, number). Use the two-totals pattern above with the 3% as its own "Credit Card Processing Fee (3%)" line. Every row calculates, including rows the rep adds. (The alternative, a hidden Rate column of 103 plus a `percent` Card column, breaks on rep-added rows.) Leave 2 to 4 blank rows for extras and put a short instruction text block above the table. Use this instead of Selection and Signing pricing when the user needs cash vs card pricing or homeowner-picked upgrades with deposits for both payment methods, and keep Selection and Signing for signing only.

## Group headings inside a table

- **No section / group heading rows in a table with a Formula column** (unless you use the CSS workaround below). Overriding the formula cell looks right in the builder and Preview, but in a real job document every formula cell is recalculated: heading rows show `0.00` and get a delete ✕. Instead, prefix each item with its group in the first column (for example `Roof – Pitch`, `Flashing – Step`, `Misc. – OSB`), or, if the groups don't need a combined total, use one table per group. Tell the user which you chose.
- In a table **without** a formula column, a heading row is a normal row that is not included and not homeowner-editable, styled with page CSS (below).

## Widths, row height, styling

- **Column widths:** styling a header cell does nothing. Drag the column divider on the header row (from the right edge of a header cell, at about the header label's height). That stores `width` (for example `79%`) in the column config. Keep first-column text short so rows don't wrap. When dragging isn't practical, use the CSS below.
- **Row height, borders, padding:** page CSS rules, which also cover rows a rep adds on a job (`editor-scripting.md`, Per-page CSS rules).
- **Avoid hidden columns.** Hiding a column with CSS leaves an extra cell in every summary row, so the totals run one column wider.
- **Cell styles can be lost when rows are cloned or removed.** After the first save, re-apply row styling, ask to save again, and **check it in Preview**.

---

## Editor scripting (run only after the self-check in `editor-scripting.md`)

**Pass `data-config` at creation;** changing it afterwards does not re-render the columns. Every column object needs `width:'', options:[], allowCustomerInteraction:false, required:false, allowRepEdit:true, repRequired:false` besides the fields below.

Config with a formula column and Total / Deposit / Balance:
```js
{columns:[{id:'c-trade',label:'TRADE',type:'text',...},
  {id:'c-amt',label:'AMOUNT',type:'number',...},
  {id:'c-uom',label:'UNIT',type:'text',...},
  {id:'c-price',label:'UNIT PRICE',type:'number',...},
  {id:'c-tot',label:'TOTAL',type:'formula',allowRepEdit:false,
   formula:{operator:'multiply',operandColumnIds:['c-amt','c-price']}}],
 totals:[{id:'tot-1',label:'Total',type:'total',sourceColumnId:'',valueType:'flat',value:'',direction:'additive'},
   {id:'tot-2',label:'Deposit (50%)',type:'adjustment',sourceColumnId:'',valueType:'percent',value:'50',direction:'subtractive'},
   {id:'tot-3',label:'Balance',type:'total',sourceColumnId:'',valueType:'flat',value:'',direction:'additive'}],
 totalsBaseColumnId:'c-tot'}
```
Create it with `p.append({type:'leap-table',attributes:{'data-config':JSON.stringify(cfg),'data-allow-rep-row-management':'true'}})[0]` inside an IIFE, or use `L.table` for a plain text table.

- **Rows:** clone a body row with `tbody.append(t.find('tr')[1].clone())`, then set each cell with `cell.components('…')`. Number cells default to `0`; set `''` for blank. Remove rows with `tbody.components().at(i).remove()`.
- **Include cells:** the builder renders them with `data-allow-customer-input="false"` even when the column allows it, so set `data-allow-customer-input:'true'` on every include cell yourself. For a row ticked by default, set `data-included:'true'` on the cell **and** `checked:'checked'` on the `input` inside it; without that the box shows empty while the price still counts. Clone rows from an unticked row, then set these on each cell.
- **Hide a summary row:** page CSS `.leap-table[data-config*="<unique id>"] tr[data-totals-row-id="<row id>"]{display:none}`.
- **Heading row (no formula column):** a row with `data-included:'false'` and `data-allow-customer-input:'false'`, styled with page CSS on `tbody tr:nth-child(n)` (rep-added rows go at the end, so `n` stays put): background, bold, uppercase, dark top/bottom border, `opacity:1 !important` on the `tr`, and `input{display:none !important}`. With a formula column, also set its Rate cell to 0, make the formula cell's text `color:transparent !important`, and override the locked formula cell's background with `td[data-locked="true"]{background:… !important}` (Leap gives formula cells their own `!important` background). Prefer the group-prefix approach above.
- **Hidden column** (avoid): `td/th[data-col-id=…]{display:none}` plus `tfoot tr > td:nth-child(<its position>)` hidden too.
- **Column width by CSS:** `table-layout:fixed;width:100%` on the table plus `th[data-col-id="…"]{width:44% !important}`.
