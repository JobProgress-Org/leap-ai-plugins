# Editor helpers (Document Builder 2.0)

The code block below is the helper library for Document Builder 2.0 (`window.L`). It is kept as text in this
reference; nothing here runs on its own.

**How to use it:** open a Documents 2.0 template in the builder and open the **Smart Fields** panel once. Then copy
the whole code block, exactly as written, and run it as **one** call with the Claude in Chrome JavaScript tool in that
tab. Stripping its comments first is fine; don't change the code itself.

- It returns `ok: …` with the smart field count, whether placeholder company details are in use, and the start of the
  page that is showing.
- It returns `STOP: …` when the editor hooks it needs are missing. Stop there and tell the user: "Leap's editor has
  changed. Please build this by hand or contact Leap Support. (Nothing has been saved.)"
- Run it again after every Save, every page switch and every reload: the editor reloads and old handles silently do
  nothing.

What it defines and how to use each helper: `references/editor-scripting.md`, A3.

```js
// Leap Document Builder 2.0: editor helper library (EDITOR SCRIPTING).
//
// How to use: open a Documents 2.0 template in the builder, open the Smart Fields panel once,
// then run this whole block as ONE call with the Claude in Chrome JavaScript tool in that tab.
// It is a single IIFE, so it is safe to run again; run it again after every Save, page switch
// or reload (the editor reloads and old handles silently stop working).
//
// Company details: before running, you may set them in a separate short call, for example
//   window.LEAP_CO = {name:'Summit Ridge Roofing', llc:'Summit Ridge Roofing, LLC',
//     phone:'(555) 555-0142', tel:'+15555550142', email:'office@example.com',
//     addr:'456 Ridge Road, Anytown, ST 00000'};
// Without it, the placeholder company below is used (say so in the hand-off).
//
// The first thing it does is a self-check. If it returns a string starting with "STOP",
// do not improvise: tell the user "Leap's editor has changed. Please build this by hand or contact Leap Support."

(function () {
  // ---------- 1. Self-check: find the builder's editor and the pieces this skill relies on ----------
  var STOP = function (why) {
    return 'STOP: ' + why + ' Tell the user: \"Leap\'s editor has changed. Please build this by hand or contact Leap Support.\" Nothing has been saved; do not work around it.';
  };
  var frame = document.querySelector('iframe.gjs-frame');
  if (!frame || !frame.contentDocument) {
    return STOP('No builder canvas found in this tab. (If no Documents 2.0 template is open, open one first and run this again.)');
  }
  var hook = Array.prototype.find.call(frame.contentDocument.querySelectorAll('*'), function (e) { return e.__gjsv; });
  if (!hook) return STOP('The builder canvas has no editor handle.');
  var v = hook.__gjsv;
  var em = v.em || (v.model && v.model.em);
  var ed = null;
  try { ed = em && (em.Editor || (em.get && em.get('Editor')) || (em.getEditor && em.getEditor())); } catch (e) { ed = null; }
  if (!ed || !ed.getWrapper || !ed.DomComponents || !ed.BlockManager || !ed.Css || !ed.Css.setRule) {
    return STOP('The editor object is missing the expected methods.');
  }
  var missing = [];
  ['leap-section', 'leap-text-block', 'leap-heading', 'leap-smart-field', 'leap-image', 'leap-dynamic-image',
   'leap-table', 'leap-dropdown', 'leap-signature'].forEach(function (t) {
    if (!ed.DomComponents.getType(t)) missing.push('component ' + t);
  });
  ['column-1', 'column-2', 'column-3'].forEach(function (b) {
    if (!ed.BlockManager.get(b)) missing.push('block ' + b);
  });
  if (missing.length) return STOP('Missing: ' + missing.join(', ') + '.');

  // ---------- 2. Company details (real, or placeholders) ----------
  var PLACEHOLDER = {
    name: 'Sample Roofing', llc: 'Sample Roofing, LLC',
    phone: '(555) 555-0123', tel: '+15555550123',
    email: 'info@example.com', addr: '123 Main Street, Suite 100, Anytown, ST 00000'
  };
  var usingPlaceholder = !window.LEAP_CO;
  var CO = Object.assign({}, PLACEHOLDER, window.LEAP_CO || {});
  CO.maps = 'https://www.google.com/maps/search/?api=1&query=' + encodeURIComponent(CO.addr);

  // Smart field label from the Smart Fields panel (the panel must have been opened once).
  var lab = function (c) {
    var e = document.querySelector('.smart-fields-list-scrollable [data-tour-block-id="' + c + '"]');
    return e ? e.innerText.trim() : c;
  };
  var smartFieldCount = document.querySelectorAll('.smart-fields-list-scrollable [data-tour-block-id]').length;

  // Anchor: plain underlined link, or a colored link with no underline (for colored bands).
  var a = function (href, txt, col) {
    return '<a href="' + href + '" style="color:' + (col || 'inherit') + ';text-decoration:' + (col ? 'none' : 'underline') + '">' + txt + '</a>';
  };

  // ---------- 3. The helpers (all read L.ed when they run, never a captured editor) ----------
  var L = {
    ed: ed, CO: CO, a: a,
    wrap: function () { return L.ed.getWrapper(); },

    links: {
      phone: function (c) { return a('tel:' + CO.tel, CO.phone, c); },
      email: function (e, c) { return a('mailto:' + (e || CO.email), e || CO.email, c); },
      addr: function (c) { return a(CO.maps, CO.addr, c); }
    },

    // Smart field component definition.
    SF: function (c) {
      return { type: 'leap-smart-field', content: '[' + c + ']',
        attributes: { 'data-field-type': 'dynamic', 'doc-v2-db-element': c, 'data-smart-field-label': lab(c), 'db-element': c } };
    },

    // Column rows (cloned from the builder's own column blocks).
    cols: function (n) {
      return JSON.parse(JSON.stringify(L.ed.BlockManager.get(n === 3 ? 'column-3' : n === 1 ? 'column-1' : 'column-2').get('content')));
    },
    row: function (p, n) {
      var r = p.append(L.cols(n))[0];
      r.addStyle({ 'min-height': '0px', 'border-collapse': 'collapse' });
      r.components().forEach(function (c) { c.addStyle({ 'min-height': '0px' }); });
      return r;
    },

    sec: function (p, st) {
      var s = p.append({ type: 'leap-section' })[0];
      s.addStyle(Object.assign({ 'min-height': '0px' }, st || {}));
      return s;
    },

    // Text block (always type leap-text-block, never the block id "text-block").
    text: function (p, html, st) {
      var t = p.append({ type: 'leap-text-block', components: html })[0];
      if (st) { t.addStyle(st); if (st['font-size']) t.addAttributes({ 'data-font-size': st['font-size'] }); }
      return t;
    },
    h: function (p, txt, st) {
      var h = p.append({ type: 'leap-heading', components: txt })[0];
      if (st) h.addStyle(st);
      return h;
    },
    inl: function (p, html, st) {
      return L.text(p, html, Object.assign({ display: 'inline-block', width: 'auto', 'font-size': '12px' }, st || {}));
    },

    // Inline smart field, "Label: value" pair, and "City, State ZIP".
    sfi: function (p, code, st) {
      var f = p.append(L.SF(code))[0];
      f.addStyle(Object.assign({ display: 'inline-block', width: 'auto', 'font-size': '12px', 'background-color': 'transparent' }, st || {}));
      return f;
    },
    kv: function (p, label, code, st) { L.inl(p, '<b>' + label + '</b>', { 'margin-right': '6px' }); return L.sfi(p, code, st); },
    csz: function (p, label) {
      if (label) L.inl(p, '<b>' + label + '</b>', { 'margin-right': '6px' });
      L.sfi(p, 'JOB_CITY'); L.inl(p, ',', { 'margin-right': '4px' }); L.sfi(p, 'JOB_STATE'); L.sfi(p, 'JOB_ZIP', { 'margin-left': '4px' });
    },

    // Fill-in line. Rep-editable by default; {cust:true} lets the homeowner type; {rep:false} turns rep editing off;
    // {w:'200px'} width; {after:'ft.'} adds a unit after the line. The zero-width space keeps the line blank
    // (an empty value is replaced by "Enter your text here..." on re-render).
    fill: function (p, label, o) {
      o = o || {};
      if (label) L.inl(p, '<b>' + label + '</b>', { 'margin-right': '6px', 'vertical-align': 'bottom' });
      var at = { 'data-field-role': 'value' };
      if (o.rep !== false) at['data-allow-rep-edit'] = 'true';
      if (o.cust) at['data-allow-customer-input'] = 'true';
      var val = p.append({ type: 'leap-text-block', attributes: at, components: '\u200b' })[0];
      val.addStyle({ display: 'inline-block', 'min-width': o.w || '160px', 'border-bottom': '1px solid #1a1a1a',
        'min-height': '20px', 'line-height': '20px', 'font-size': '12px', 'vertical-align': 'bottom' });
      if (o.after) L.inl(p, o.after, { 'margin-left': '4px', 'vertical-align': 'bottom' });
      return val;
    },

    // Dropdown. cust=true lets the homeowner choose; otherwise rep-only.
    dd: function (p, label, options, st, cust) {
      var d = p.append({ type: 'leap-dropdown', attributes: {
        'data-config': JSON.stringify({ label: label, options: options }),
        'data-allow-rep-edit': 'true', 'data-allow-customer-interaction': cust ? 'true' : 'false' } })[0];
      if (st) d.addStyle(st);
      return d;
    },

    // Simple text table: cols = header labels, rows = arrays of cell text, repRows = rep can add/remove rows.
    // For Number / Formula / Include columns and summary rows, build data-config yourself (references/tables-and-pricing.md).
    table: function (p, cols, rows, repRows) {
      var col = function (l, i) {
        return { id: 'col-' + i + '-' + Math.random().toString(36).slice(2, 7), label: l, type: 'text', width: '', options: [],
          allowCustomerInteraction: false, required: false, allowRepEdit: true, repRequired: false };
      };
      var t = p.append({ type: 'leap-table', attributes: {
        'data-config': JSON.stringify({ columns: cols.map(col), totals: [], totalsBaseColumnId: '' }),
        'data-allow-rep-row-management': repRows ? 'true' : 'false' } })[0];
      var cells = t.find('[data-gjs-type="leap-table-cell-text"]');
      cells.forEach(function (c, i) {
        var r = Math.floor(i / cols.length), k = i % cols.length;
        c.components((rows && rows[r] && rows[r][k]) || '');
      });
      var keep = (rows && rows.length) ? rows.length : 3;
      var trs = t.find('tr');
      for (var k = trs.length - 1; k > keep; k--) trs[k].remove();
      return t;
    },

    // Signature centered in its column. role: Customer, Customer2, Customer3, CustomerRep, JobEstimator, None.
    sig: function (p, role) {
      p.addStyle({ 'text-align': 'center' });
      var wr = p.append({ type: 'leap-section' })[0];
      wr.addStyle({ display: 'inline-block', width: 'auto', 'min-height': '0px', 'vertical-align': 'top' });
      return wr.append({ type: 'leap-signature', attributes: { 'data-signer-role': role || 'Customer' } })[0];
    },

    // Checkbox that stays on one line with its fill-in after a reload. {cust:true}, {fill:'100px'}, {after:'ft.'}, {w:'50%'}.
    cb: function (p, label, o) {
      o = o || {};
      var cell = L.sec(p, { display: 'inline-block', width: o.w || '25%', 'vertical-align': 'top', 'box-sizing': 'border-box', padding: '1px 3px' });
      var lw = L.sec(cell, { display: 'inline-block', width: 'auto', 'vertical-align': 'bottom' });
      var c = lw.append('<div data-gjs-type="leap-text-block" class="leap-text-block" data-checkbox="true" data-allow-rep-edit="true" data-allow-customer-input="' +
        (o.cust ? 'true' : 'false') + '" data-align="left"><input type="checkbox" class="leap-doc-checkbox" name="cb_' +
        Math.random().toString(36).slice(2, 9) + '" value="1">' + (label || '') + '</div>')[0];
      c.addStyle({ 'font-size': '12px', 'line-height': '1.5', padding: '1px 0', 'background-color': 'transparent' });
      if (o.fill) {
        var fw = L.sec(cell, { display: 'inline-block', width: 'auto', 'vertical-align': 'bottom', 'padding-left': '3px' });
        L.fill(fw, '', { w: o.fill, after: o.after });
      }
      return cell;
    },

    // Logo as an Image placeholder (the user double-clicks to upload). Height is capped so an upload can't overflow the page.
    logo: function (p, st) {
      var im = p.append({ type: 'leap-image', attributes: { alt: 'Company logo (double-click to upload)' } })[0];
      im.addStyle(Object.assign({ display: 'block', margin: '0 auto', 'max-height': '110px', 'max-width': '70%' }, st || {}));
      return im;
    },

    // Dynamic Image (photo picked per job). square=true removes the placeholder's rounded corners.
    dynImg: function (p, height, square) {
      var dy = p.append({ type: 'leap-dynamic-image' })[0];
      var outer = { width: '100%', height: height || '440px', overflow: 'hidden' };
      var inner = { width: '100%', height: '100%', 'object-fit': 'cover', display: 'block' };
      if (square) { outer['border-radius'] = '0px'; inner['border-radius'] = '0px'; }
      dy.addStyle(outer);
      var img = dy.components().at(0);
      if (img) img.addStyle(inner);
      return dy;
    },

    // Pinned footer. Add it LAST on the page; confirm its position in Preview.
    // o (optional): {color:'#333333', bold:false} for a light footer. Defaults: white, bold text.
    footer: function (w, bg, items, o) {
      o = o || {};
      var fc = o.color || '#ffffff', fb = o.bold === false ? false : true;
      var f = (w || L.wrap()).append({ type: 'leap-section' })[0];
      f.addStyle({ 'background-color': bg, padding: '10px 14px', 'min-height': '0px', position: 'absolute', left: '0px', right: '0px', bottom: '34px', width: 'auto' });
      var al = ['left', 'center', 'right'];
      items.forEach(function (html, i) {
        L.text(f, fb ? '<b>' + html + '</b>' : html, { display: 'inline-block', width: (100 / items.length).toFixed(2) + '%', 'font-size': '13px', color: fc, 'text-align': al[Math.min(i, 2)] });
      });
      return f;
    },

    // Top and bottom (px) of each top-level component on the current page. Flowing content must end at or below
    // about 1020 with a pinned footer, 1080 without (measured from the wrapper's top). Wait ~1 s after building first.
    bottoms: function () {
      return JSON.stringify(L.wrap().components().map(function (c) {
        var b = c.view.el.getBoundingClientRect();
        return Math.round(b.top) + '-' + Math.round(b.bottom);
      }));
    },

    // What page is showing: the first characters of its text. Use before clearing or deleting a page.
    where: function () {
      var txt = (L.wrap().view.el.innerText || '').replace(/\s+/g, ' ').trim();
      return txt.slice(0, 60) || '(empty page)';
    },

    // Step to the next page with the builder's own pagination button. Run the helpers again after it.
    nextPage: function () {
      var b = document.querySelector('.pagination-controls .pagination-button.next');
      if (!b) return 'no next-page button (one-page template, or the pagination changed)';
      b.click();
      return 'clicked next';
    }
  };

  window.L = L;
  window.__ed = ed;
  return 'ok: editor found; ' +
    (smartFieldCount ? smartFieldCount + ' smart fields readable' : 'Smart Fields panel not opened yet (open it once, then run this again)') +
    '; company: ' + (usingPlaceholder ? 'PLACEHOLDER details' : CO.name) +
    '; page starts: ' + L.where().slice(0, 40);
})();
```
