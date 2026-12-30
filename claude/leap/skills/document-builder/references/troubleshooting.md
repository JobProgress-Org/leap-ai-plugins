# Troubleshooting

Purpose: symptom-to-fix list for things that go wrong while building (Chrome tool hiccups, reflow and stray pages, saves that didn't stick, layouts that differ between builder, Preview and a job).

## The Claude in Chrome tools

- **"failed in the extension"** on the JavaScript, screenshot or find tools, sometimes for minutes: wait 6–15 seconds and retry with a **short** script. A failed call may still have run, so check the state before repeating an edit. Even `1+1` can fail during a bad stretch.
- **Same code fails on the second run:** a top-level `const`/`let` was left from the first run. Wrap everything in an IIFE (`editor-scripting.md`).
- **Screenshots keep failing:** verify by reading the editor model and measuring positions, and tell the user you couldn't look visually. If a screenshot was blocked rather than failed, follow safety rule 10 instead.
- **A click went to the wrong place:** in Leap's job pages, clicking by a found element reference twice landed on the Home logo, which opened the Workcenter and threw away unsaved estimate edits. In the Estimating editor and the job document editor, click by **coordinates from a fresh screenshot**, and take a new screenshot before each click (Leap scrolls these pages on its own after menus open).
- **Typing went nowhere:** focus was lost and a space scrolled the page. Re-click the field and check it in a screenshot before continuing.
- **Drags don't land:** the whole window has scrolled (the toolbar sits about 20px higher). Scroll back to the top.
- **Clicked the wrong sidebar item:** accordions shift when one opens; screenshot after each toggle.
- **The self-check returned `STOP`, or an editor call says an object or method is missing:** stop. Tell the user: "Leap's editor has changed. Please build this by hand or contact Leap Support. (Nothing has been saved.)"

## Pages and reflow (2.0)

- **Content jumped to a new page / an extra page appeared:** the page overflowed. Moved content has lost its styling, so don't move it back. Show the user what happened and ask before clearing the overflow pages and deleting them (**Page Actions ▸ Delete Page**), then tighten the original page and rebuild the cut-off part.
- **One item sits on its own line outside its column:** reflow pushed it out. Move it back by recreating it in its column (`editor-scripting.md`, Move content).
- **A page that fit now overflows:** heights grow after a Save or page switch (checkboxes go full width, images load). Switch away and back, measure again, and keep about 50px spare.
- **Old pages show up in job documents:** a stray page survived a rebuild. Step through every page number and ask before deleting leftovers.
- **Wrong page cleared or edited:** the pagination buttons are a sliding window, so the same screen position can be a different page. Always check `L.where()` and the highlighted page number first. `L.ed.UndoManager.undo()` can undo a recent change; otherwise rebuild the page.
- **A broken version was saved:** Discard can't help. If the last good version is a Draft, ask to make a fresh copy of it (open it, **Save menu ▸ Save As…**, which suggests the name plus "(Copy)") and rebuild your additions there. If it's Active, don't Save As (the copy would be live); rebuild as a new Draft (safety rule 3).
- **The user dragged a section and things moved or vanished:** step through every page and check the page count before saving. Recreate a missing decoration rather than hunting for it.
- **Two builder tabs on the same template:** a save from one overwrites the other. Close the extra tab first. Closing a tab with unsaved changes can hang for a while on the leave-page prompt.
- **Wrong template being edited:** check the name box at the top left before any change; the user may have clicked around in the same tab.

## Saving

- **Not sure the save happened:** screenshot right after clicking Save (look for "Saving…" or the success toast), run the helpers (`references/helpers.md`) again, read back a value you changed, and check the address bar shows `templateId=`.
- **Helpers do nothing after a Save:** the editor reloaded. Run the helpers (`references/helpers.md`) again.
- **"You have some unsaved changes…" after a save:** it can appear anyway. Choose **Close Without Saving** only when you've confirmed the save.
- **1.0: the change is gone after reload:** a Save click sometimes doesn't stick. Ask before saving again, then reload and re-check.

## Looks different in Preview or on a job

| Symptom | Cause and fix |
|---|---|
| Lines overlap on the homeowner's page | A text block was created as `text-block` instead of `leap-text-block`. Recreate it. |
| A blank line shows "Enter your text here…" and wraps | Its value was empty. Put a line break (`<br>`) in it (`L.fill` does). Clicking into a blank line and leaving it empty empties it again, so check before Save and Close. |
| A field shows `[JOB_INS_DATE_OF_LOSS]` or similar | The job has no value for it. Normal; mention it in the hand-off. |
| Bullets and paragraphs are different sizes | List items are forced to 14px; give the block 13–14px and a matching `data-font-size`. |
| Column widths collapsed after a page switch | Use inline-block sections at fixed percentages instead of column rows. |
| A checkbox and its fill-in split onto two lines | Leap forces checkboxes full width on reload; use `L.cb`. |
| Table row styling vanished | Lost when rows were cloned or removed; re-apply, ask to save, check Preview. |
| Group heading rows show `0.00` and a ✕ on a job | Heading rows in a table with a Formula column; use group prefixes (`tables-and-pricing.md`). |
| Totals run one column too wide | A hidden column; avoid hidden columns. |
| Selection and Signing shows $0.00 | The rep can't select a package; use Test Calculation. Or the worksheet has no selling price. |
| Nine packages instead of three | More than one Worksheet Pricing slot shows the same tiered worksheet; keep one slot. |
| Watermark under the summary rows on a job | It was anchored from the bottom; anchor it from the top. |
| Corner shape sits at the margin, not the paper edge | Preview positions from the content area; judge in Preview. |
| Footer floating mid-page | Content is too short or the footer isn't pinned; pin it and check Preview, or leave it off. |
| 1.0: content spilled onto a second page | Preview corners show arrows; remove line breaks, then shorten input rows. |
| 1.0: Filled Property boxes empty in Preview | Preview doesn't fill them; they fill on a job. |
| 1.0: iframe widget blank in the PDF | Iframes only work on the homeowner's web page. |
| A script result says `[BLOCKED: …]` | Claude in Chrome withheld it. Don't try to get the same value another way: tell the user which check was blocked, then skip it or ask them to check it on screen (safety rule 10). |
| "Make it live" or Save and Close was clicked by mistake | The template is now Active for every rep and can't go back to Draft. Tell the user right away; they can delete it from its card's ⋮ menu if it shouldn't be live (ask before deleting). |
