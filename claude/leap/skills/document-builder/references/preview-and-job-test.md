# Saving, Preview and the optional job test (2.0)

Purpose: how saving works in Document Builder 2.0 (always with the user's yes), how to check every page in Preview, and how to run the optional, asked-first test on a job without leaving anything behind.

## Saving (ask first, every time)

- Ask before each save in one short line ("Save the draft now?"). A yes covers that one save.
- Name the template in the "Enter document template name…" box at the top left.
- **Save menu** (top right):
  - First save of a new template: **Save As Draft ▾** offers **Save as Draft** and **Save and Close**.
  - Later saves: **Save (Draft) ▾** offers **Save (Draft)**, **Save and Close** and **Save As…** (a copy under a new name).
- **Save as Draft / Save (Draft) is how every build is saved and finished.** It keeps you in the builder and the template stays a **Draft** (reps can't see or use it). A "Template saved/updated successfully" toast appears and the editor reloads: run the helpers (`references/helpers.md`) again. The Preview button shifts slightly after the first save; take a screenshot before clicking it.
- **Confirm each save happened.** The first save reloads onto page 1; a later save can leave you on the same page, so the page number isn't a signal. Take a screenshot right after clicking Save to catch the "Saving…" overlay or the toast, then re-run the helpers (`references/helpers.md`), read back a style or value you just changed, and check the address bar shows a `templateId=`.
- **Save and Close makes the template Active.** It saves, returns to the Documents 2.0 list, and the template goes **live for every rep at once**. It **can't go back to Draft** afterwards, only be deleted. So it is **never** the way to finish or save a build. Use it only as the separate "make it live" step, after the hand-off, with its own question: "This makes the template live for every rep and can't be undone. Go ahead?" Never describe it as saving a draft.
- **Working on an existing template:** a **Draft** template → ask to make a working copy with **Save As…** (it suggests the name plus "(Copy)"); the copy is a Draft and the builder switches to it: confirm the name box now shows it, and build there. An **Active** template → never Save As (the copy would be Active, live for every rep at once); build a new Draft that recreates it from its Preview or Download (safety rule 3). Either way the original stays as it was.
- **The Documents 2.0 list:** each card shows its status (**Active** or **Draft**) and last update; **View All / View Active Only / View Drafts Only** filters them. Each card's **⋮** has **Preview, Edit, Download, Delete**. Never use Delete unless the user explicitly asks.
- **Page Actions ▸ Save as Template** (a page saved for reuse through **Add Page ▸ My Page Templates**) is Active straight away and available to everyone in the company. Ask first and say so.
- Leaving the builder another way can show "You have some unsaved changes…" even after a save. Choose **Close Without Saving** only when you have confirmed the changes were saved.
- **Discard** throws away every unsaved change: ask before clicking it.

## Preview (before any save, and after)

**Preview shows the current editor state, saved or not**, so a fix can look right in Preview before it's saved. Open Preview and scroll through every page. Check:
- footers sit at the bottom
- signatures are centered
- rep lines are separate from homeowner lines
- addresses read "City, State ZIP"
- links show in the right color
- watermarks are fully visible
- the page count matches the plan

## The optional job test (ask first; live templates only)

**Draft templates aren't listed** under a job's Documents ▸ Create ▸ Document Template, so a job test is only possible after the user has chosen to make the template live (Save and Close, asked separately). While it's a Draft, Preview is the check: say so in the hand-off, with what to check the first time a rep uses it.

Once the template is live and checked in Preview, ask **one** short question: do they want you to test it on a job in Leap, and if so which job (name or job number)? Recommend a test job rather than a real homeowner's job. Explain what it does: you create a document from the template on that job, check that job data fills in, totals calculate and the layout holds, then close it **without saving**, so nothing is added to the job. Don't test until they answer, and only on the job they name. If they say no, skip it and say in the hand-off what to check the first time a rep uses it.

### Running it
- **Find the right job:** the Recent menu's order changes and a click can land on the wrong row. Search for the job and check the job name and number in the header before creating anything.
- Open the job ▸ **Documents ▸ Create ▸ Document Template**, search the template name, select it, and click **Create**.
- **Worksheet Pricing needs a worksheet on the job.** If the job has none, **ask** before making one. With a yes: job ▸ **Estimating ▸ Create Estimate ▸ New Worksheet ▸ Worksheet Templates**, pick one, **Apply**, **Save**, and name it so it's obviously a test (for example "TEST Option A"). List it in the hand-off so the user can remove it.
- The document editor opens a **Set up this document** checklist:
  1. **Worksheet Selection:** Show Me In The Document, click the worksheet slot's title, pick the worksheet in **Manage Worksheet**, Apply, then **Confirm Worksheets**.
  2. **Dropdown Selections:** pick values or **Skip This Step** (homeowner dropdowns can be left for the homeowner). Clicking a dropdown lists its options plus **Manage Options**; Manage Options changes the option list, so don't use it in a test. If the template still has placeholder options (Option 1 / Option 2), skip and tell the user the dropdowns need real options.
  3. **Table Fields.**
  4. **Signing Widget:** Show Me In The Document, then click the Selection and Signing section to open **Configure Selection and Signing**. The rep can rename package labels, **Add Upgrades** (label + price) or remove one, edit the Signing Terms and the second signer's label. **Confirm Complete** stays disabled while any upgrade row has no price, including the template's placeholder "Option" row: price it or delete it. Upgrades added here apply to this document only, which is how reps offer add-ons case by case. **Test Calculation** previews the homeowner's view with a package and upgrades ticked; **Back To Edit** returns.
- **Dynamic Image:** skip it when the job has no photos; the cover then shows a blank placeholder. Say so in the hand-off.
- **Never click Send**: it emails the homeowner.
- **Typing in a table cell:** clear the cell first (select its contents and delete), because the cursor lands before the old value and the typed digits join it.
- **What to check** (this is what the rep sees): smart fields filled with job data; formula and summary rows calculating (click a few cells, clear them, type amounts and check the totals; they recalculate as you type); dropdowns under "Dropdown Selections"; signatures and print-name lines showing the job's people; cells under any watermark still editable; the watermark staying in place on **+ Add Row**. Things that looked right in Preview can differ here (formula overrides, absolute positions, raw `[FIELD_CODE]` when the job has no value).
- **Close without saving:** **Back ▸ Close Without Saving**, so nothing is added to the job. If the user wants a sample document to show people, ask, then save it with "TEST" or "SAMPLE" in the name: click **Save**, click into the "Enter Name" box and type the name, then the box's Save. Check for the **"Document saved successfully."** message; the page title stays "Create Document", so it isn't a signal. Leaving a saved job document can still show "You have some unsaved changes"; choose **Save & Close**.
- **The homeowner's view:** on the job's Documents list, a saved document's **⋮ ▸ Open Public Page** opens the homeowner page in a new tab you can read. Look only: describe what the homeowner will see and check the totals, but **don't tick boxes or select options** there. **Never copy, repeat or ask for its address** (it carries an access token), and **never press Accept or Reject** (Accept signs and locks the document).
- Existing job documents keep the template's old layout. After a template fix, create a new test document to see it.
- If the test turns up problems: the template is live now, so **don't edit it in place**. List the problems for the user and offer to fix them in a new Draft that recreates it (safety rule 3).

## Finishing

Every build finishes with **Save (Draft)** and the hand-off. **Make it live** (Save and Close) is a separate step, offered after the hand-off and done only with a yes to its own question; afterwards confirm the card shows as **Active** in the Documents 2.0 list.
