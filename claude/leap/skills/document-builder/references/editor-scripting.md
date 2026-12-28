# Editor scripting (both builders)

Purpose: the JavaScript that builds pages inside the Leap template editors, its safety self-check, and the rules for running it with the Claude in Chrome JavaScript tool.

> **Read this before running any code in a Leap tab.** This code reaches into the template editor's internals
> (GrapesJS in Documents 2.0, the Angular model in Document Templates 1.0). It only builds or rearranges content
> in the page you are editing. It never saves, never calls Leap's servers, and never reads anything outside the
> open editor. Saving always goes through the app's own Save buttons, after the user says yes.
>
> A Leap update can change these internals. **If a self-check fails, or a call errors in a way that points at a
> missing object or method, stop and tell the user: "Leap's editor has changed. Please build this by hand or contact Leap Support. (Nothing has been saved.)"** Do not search for other hooks, read the app's code, or improvise a workaround.

---

## Part A: Documents 2.0 (GrapesJS)

### A1. Start-up and self-check

1. Open the template in the builder (Settings ▸ Templates ▸ Documents 2.0). Dismiss **"New to the document builder?"** with **Maybe Later** if it shows.
2. Open the **Smart Fields** panel once (the helpers read field labels from it).
3. If you are using real company details, set them in one short call first:
   `window.LEAP_CO={name:'…',llc:'…',phone:'(555) 555-0142',tel:'+15555550142',email:'office@example.com',addr:'…'}`
4. Open `references/helpers.md` and run its code block as **one** call in the builder tab. Stripping its comments first is fine; don't change the code itself.
   - It returns `ok: …` with the smart field count, whether placeholder company details are in use, and the start of the page that is showing.
   - It returns `STOP: …` when the editor hooks it needs are missing. Stop there (see the box above).
5. **Run the helpers again** after every Save, every page switch and every reload. The editor reloads after a Save, and handles to the old editor silently do nothing.

If fields were added before the Smart Fields panel was opened, their label is just the code. Fix them by going through the page's smart fields and setting `data-smart-field-label` from the panel's text.

### A2. Rules for the JavaScript tool

- **Wrap every call in an IIFE** `(()=>{ … })()`, and put nothing at the top level. The tool keeps top-level `const` and `let` between calls, so running the same code twice fails with only "failed in the extension". Keep anything you want to reuse on `window` (for example `window.TERMS` for a long terms text).
- **Waiting:** the tool does not wait for promises inside an `async` IIFE (it returns `{}`). Top-level `await` does work, so a click-wait-check call looks like this (with `var`, not `const`/`let`, so it can be re-run):
  ```js
  document.querySelector('.pagination-controls .pagination-button.next').click();
  await new Promise(function(r){ setTimeout(r, 2500); });
  'now on: ' + document.querySelector('iframe.gjs-frame').contentDocument.body.innerText.slice(0, 40)
  ```
- **One page per call.** A script that clicked through several pages with waits and edited each one failed. Click one page button, run the helpers again, run a short script for that page, and repeat.
- **Check which template is open** (the name box at top left) before editing, especially after the user has clicked around in the same tab.
- Keep each return value short (a status line or a few numbers).
- **Never return URLs or lists of links.** If Claude in Chrome withholds a result (it comes back as `[BLOCKED: …]`), don't reshape, split or re-encode it to get the value through: tell the user which check was blocked, then skip it or ask them to check it on screen (safety rule 10).
- The **same editor instance** serves every page: the pagination buttons swap the wrapper's content. **Page CSS is per page**, though: a rule set with `L.ed.Css.setRule` while page 3 shows is not part of page 2's CSS. Set each page's rules while that page is showing.

### A3. What the helpers define (`window.L`)

| Helper | What it adds |
|---|---|
| `L.sec(p, style)` | A `leap-section` inside `p` with `min-height:0` |
| `L.row(p, n)` | A 1, 2 or 3 column row cloned from the builder's column blocks |
| `L.text(p, html, style)` / `L.inl(...)` | A text block / an inline-block text block (12px) |
| `L.h(p, text, style)` | A heading (takes the Theme heading color) |
| `L.sfi(p, CODE, style)` / `L.kv(p, 'Label', CODE)` / `L.csz(p, 'Label')` | Inline smart field / "Label: value" / "City, State ZIP" |
| `L.fill(p, 'Label', {cust, rep, w, after})` | A fill-in line (rep-editable by default) |
| `L.dd(p, 'Label', ['A','B'], style, cust)` | A dropdown (rep-only unless `cust` is true) |
| `L.table(p, ['COL A','COL B'], rows, repRows)` | A simple text table |
| `L.sig(p, 'Customer')` | A signature centered in its column |
| `L.cb(p, 'Label', {fill, after, w, cust})` | A checkbox that keeps its fill-in on the same line after reload |
| `L.logo(p, style)` | Logo as an Image placeholder, height capped |
| `L.dynImg(p, '400px', square)` | A Dynamic Image (photo picked per job) |
| `L.footer(w, '#1F3A5F', [items], {color, bold})` | A pinned footer (add last on the page). Text is white and bold by default; for a light footer pass `{color:'#333333', bold:false}` |
| `L.links.phone(color)` / `.email(addr, color)` / `.addr(color)` | Clickable company phone, email, directions |
| `L.bottoms()` | Top-bottom of each top-level component, for the height check |
| `L.where()` | The first words of the page that is showing |
| `L.nextPage()` | Clicks the builder's next-page button |
| `L.wrap()` | The current page's wrapper |

Example page skeleton (one call, after the helpers returned `ok`):
```js
(()=>{ var w=L.wrap();
  var head=L.sec(w,{padding:'20px 40px 0'}); L.logo(head);
  var body=L.sec(w,{padding:'14px 40px 0'});
  var r=L.row(body,2); var c=r.components();
  L.kv(c.at(0),'Customer:','CUSTOMER_NAME'); L.kv(c.at(1),'Job #:','JOB_ALT_ID');
  L.footer(w,'#1F3A5F',[L.CO.name.toUpperCase(), L.links.phone('#ffffff'), L.links.email(null,'#ffffff')]);
  return 'built; '+L.bottoms(); })()
```
Don't uppercase email addresses. Build each page's own header on top of these: a section holding the logo plus thin color-band sections, or a 2-column row with the logo left and right-aligned contact info.

### A4. Recipes

All of these run inside an IIFE after the helpers. Use `var ed=L.ed;` at the top.

**Clear the page you are on (only after the user said yes, see SKILL.md safety rules):**
```js
(()=>{ var before=L.where(); L.wrap().components().reset(); return 'cleared page that started: '+before; })()
```
Run `L.where()` on its own first, show the user which page it is, and ask.

**Change a text block's text:** call `tb.components('<p>…</p>')` with the full HTML. Don't rebuild it from `tb.components().map(c=>c.toHTML())`; that returned empty and wiped the text. Keep long texts on `window` so you can set them again.

**Per-page CSS rules** (set while that page shows, before building it):
```js
(()=>{ var ed=L.ed;
  // Company Logo tool: its <img> is generated inside the component, so only a rule can size it
  ed.Css.setRule('.leap-company-logo img',{'max-height':'90px','width':'auto','max-width':'60%','display':'block','margin':'0 auto'});
  // Table rows, borders, padding (also covers rows a rep adds on a job)
  ed.Css.setRule('.leap-table td.leap-table-cell',{height:'26px','border-color':'#1a1a1a',padding:'2px 10px'});
  // ed.Css.setRule('.leap-table th.leap-table-header-cell',{...}); ed.Css.setRule('.leap-table tr.leap-table-totals-row td',{...});
  return 'rules set'; })()
```

**Job Photo Gallery, smaller** (about 508px tall with captions instead of about 905px; set before adding it):
```js
(()=>{ var ed=L.ed;
  ed.Css.setRule('.leap-job-gallery .leap-job-gallery-image-wrapper',{'padding-bottom':'62% !important'});
  ed.Css.setRule('.leap-job-gallery .leap-job-gallery-title',{display:'none !important'}); // only when the page has its own heading
  ed.Css.setRule('.leap-job-gallery .leap-job-gallery-info',{display:'none !important'});
  return 'gallery rules set'; })()
```

**Measure a component before it goes into the flow** (so it can't trigger a reflow): add it inside an absolute, 10px-tall, `overflow:hidden`, `opacity:0` section, read the height, remove the test section, then add the real one.
```js
(()=>{ var t=L.sec(L.wrap(),{position:'absolute',top:'0px',left:'0px',width:'100%',height:'10px',overflow:'hidden',opacity:'0'});
  var g=t.append({type:'leap-job-gallery'})[0]; var hgt=g.view.el.scrollHeight; t.remove(); return 'height '+hgt; })()
```

**Same image on several pages:** upload it once through the UI (see `builder-2-editor.md`, Images), then on each other page set it on that page's image instead of uploading again, and make the background transparent (the Image component defaults to white):
- On the page where it was uploaded: `window.LOGO_SRC = comp.getAttributes().src` (`comp` = the uploaded image).
- On each other page, with `im` = that page's image placeholder (for example the one `L.logo` returned, kept on `window`):
  `im.set('src',window.LOGO_SRC); im.addAttributes({src:window.LOGO_SRC}); im.addStyle({'background-color':'transparent'});`

The same works for reusing a logo the user already uploaded to another page of this template.

**Image watermark behind a table** (tested on a job: cells over it stay editable, adding rows doesn't move it). Anchor it from the **top**; see `layouts-and-design.md` for sizing.
`s` is the section holding the table and `table` the table; keep both on `window` when you build them (for example `window.TBL_SEC`, `window.TBL`).
```js
(()=>{ var ed=L.ed; var s=window.TBL_SEC; var table=window.TBL;
  s.addStyle({position:'relative'});
  table.addStyle({position:'relative','z-index':'1','background-color':'transparent'});
  ed.Css.setRule('.leap-table th.leap-table-header-cell',{'background-color':'transparent'});
  var wm=s.append({type:'leap-image',attributes:{alt:'Watermark logo'}})[0];
  wm.addStyle({position:'absolute',top:'76px',left:'0px',right:'0px',margin:'0 auto',width:'300px',height:'155px','max-height':'155px',
    'object-fit':'contain',opacity:'0.15','z-index':'0',display:'block'});
  window.WM=wm; return 'watermark added'; })()
```
The table sits above the watermark (`z-index:1`), so its cells stay clickable; the watermark is selected through the editor (`L.ed.select(window.WM)`) to upload or replace its image. Don't add `pointer-events:none` to it or to any decoration (the user couldn't select them).

**Select a component so the right panel shows its settings:** `L.ed.select(comp)`; clear with `L.ed.select(null)`.

**Swap one component for another** (static image ↔ Dynamic Image, Company Logo ↔ Image, fill-in line ↔ smart field): `L.ed.select(null)`, note its index in its parent, `remove()` the old one, and append the new one at the same index: `parent.append({...},{at:i})`.

**Move content to another container:** don't move a section that holds a widget with `toJSON()` + append; the dropdown inside it was dropped. Create a new section in the target, add a **new** widget with the same `data-config` and permission attributes, copy the styles from a neighbor, then remove the old section. Count the widgets afterwards. `L.ed.UndoManager.undo()` can undo a bad move.

**Smart field codes and labels** (Smart Fields panel open):
```js
(()=>{ var q=(window.SF_QUERY||'').toUpperCase(); return [...document.querySelectorAll('.smart-fields-list-scrollable [data-tour-block-id]')]
  .map(e=>e.getAttribute('data-tour-block-id')+' : '+e.innerText.trim()).filter(s=>s.toUpperCase().includes(q)).slice(0,40).join(' | '); })()
```
Set `window.SF_QUERY='INS'` (or `'DATE'`, `'ESTIMATOR'`…) first to search. Search before turning a field into a blank line.

**Table cell text, rows and include cells:** see `tables-and-pricing.md` (Editor scripting section).

---

## Part B: Document Templates 1.0 (Angular model)

### B1. Self-check

Run this first in the 1.0 editor tab (Settings ▸ Templates ▸ Document Templates, a template open):
```js
(()=>{ if(!window.angular) return 'STOP: no angular';
  var el=document.querySelector('.template-section'); if(!el) return 'STOP: no .template-section (is a 1.0 template open?)';
  var sc=angular.element(el).scope(); if(!sc||!sc.$parent||!Array.isArray(sc.$parent.list)) return 'STOP: page model not found';
  return 'ok: '+sc.$parent.list.length+' root items'; })()
```
If it returns `STOP`, stop and tell the user: "Leap's editor has changed. Please build this by hand or contact Leap Support."

### B2. Editing the page model

Drag-and-drop into containers is unreliable, so edit the model directly:
- **Root list:** `angular.element(document.querySelector('.template-section')).scope().$parent.list`. Call `$apply()` on that scope after edits.
- Element models for every palette item are in the palette scope (`models.templates`). Container, Text, Input Box and Dynamic Image work as the shapes below show. **For an Image, start from the palette's entry instead**, because it carries Leap's placeholder picture: pick the entry by its `label` (`'Image'`, not by `type`), make a deep copy (`angular.copy(entry)`), change only the copy, and add the copy to the page. Never add or edit the palette entry itself (that changes it for every later element until the page reloads), and never return it from a script (it holds a URL; see A2).
- **Everything lives inside a Container Column.** Nothing goes at the root, not even a Line Break or Spacer.
- **Container:** `{type:'col1',label:'Container Column(s)',columns:[[...],[...]],border:false,totalLength:'2',edit:true,disable:false,resize:false, defaultStyle:{'background-color':'#1F3A5F'}}`. `defaultStyle` is applied as inline CSS, so it also takes `height`, `max-height` and `overflow:hidden` (useful to trim a few pixels off an image row). Negative margins were unreliable.
- **Text:** `{type:'label',placeholder:'<div style=...>HTML</div>',label:'Text',style:['margin:0;'],textSize:14,rqdTxtColor:true,lineHeight:22,height:'60px',width:'734px',textColor:'#333333',edit:true,bold:false,italic:false,underline:false,disable:false,resize:true}`. The placeholder renders inline HTML (divs, tables, `<img>`), but **`<style>` is stripped on save**, even inside an `<svg>`; use inline styles only.
- **Image:** `{type:'img',label:'Image',height:'210px',width:'734px',edit:false,image:true,disable:false,resize:true}`
- **Input Box:** `{type:'input',label:'Input Box',input:true,height:'28px',filled:'CUSTOMER_NAME',width:'240px',style:[],edit:false,bold:true,italic:false,underline:false,disable:false,resize:true,public:{},isInitials:false,isInitialC1:false,isInitialC2:false,isInitialC3:false,attrStyle:{'color':'#fff','text-align':'center','font-size':'18px','background':'transparent','border':'none'}}`
- **Dynamic Image:** `{type:'dynamic-image',label:'Dynamic Image',width:'734px',height:'437px',minWidth:'100',minHeight:'100',edit:false,resize:true}`
- **DropDown:** `{type:'dropdown-element', options:['Select…','A','B'], selectedText, selectedItemIndex}`; make the first option a prompt.
- **Flags the right panel sets** (read them in the model, but set them by clicking in the panel): Input Box / Text Area customer input = `isCustomerInput:true` (the panel also adds a `public:{id}`, so tick the checkbox in the UI rather than inventing the id). Signature signer = one of `isCustomer`, `isCustomer2`, `isCustomer3`, `isJobrep`, `isJobEstimator`, `isNone` set to true (set it by clicking the signer checkbox).
- **Selection Container:** `customType:'powerform/container', selectionContainer:true, isCustomerInput:true`, with `powerform/container-sub` children.
- **Page size dialog** on a new template: if clicking the ui-select fails, use `angular.element(sel).controller('uiSelect').select(item)`.

### B3. Images inside a Text element (1.0)

For signatures, QR codes or badges inside a Text element: upload through a temporary Image element in a temporary container, read its `imgPath`, use it in `<img src>`, then delete the temporary container.

### B4. Merged document page order (on a job, only when the user asked for a test document)

In the merged document editor the page list is `Ctrl.pages` (scope of `li[ng-repeat="page in Ctrl.pages"]`). Reorder with `splice` + `$apply()`; the order saves with the document. Prefer the app's own controls: to change the page order for every document, use the merge group's **Edit** screen ▸ **Reorder** (Tools ▸ Document Templates).
