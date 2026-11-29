<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>הכנסת שם לטקסט</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Varela+Round&family=Suez+One&family=Amatic+SC:wght@700&display=swap">
<style>
/* Layout: night-blue sky with gold sparkles; frosted panels; notes are paper cards with a gold menorah; A4 print sheets of 6 */
:root {
  --bg: #e9eefa; --bg2: #dfe6f7; --spark: rgba(201, 154, 46, .35); --dot: rgba(46, 72, 150, .14);
  --surface: rgba(255, 255, 255, .86); --field: #ffffff; --fg: #1d2a55; --muted: #5f6b93;
  --line: #d5dcef; --accent: #2a4597; --gold: #c4952c; --gold-soft: #f6ebcd; --accent-soft: #e4e9f8;
  --mark: #fbe7a6; --mark-fg: #3e3000; --shadow: 0 12px 32px -16px rgba(30, 45, 110, .45);
  /* paper cards keep a paper look in both themes */
  --card-bg: #fffdf7; --card-fg: #1d2a55; --card-gold: #c4952c; --card-blue: #2a4597; --card-line: #ead9a8;
  --font-display: "Suez One", "Arial Hebrew", serif;
  --font-hand: "Amatic SC", "Varela Round", sans-serif;
  --font-body: "Varela Round", "Arial Hebrew", Arial, sans-serif;
}
@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) {
  --bg: #0e1631; --bg2: #18204a; --spark: rgba(240, 200, 110, .4); --dot: rgba(160, 180, 255, .08);
  --surface: rgba(24, 33, 70, .86); --field: #1d2856; --fg: #eef1fb; --muted: #a9b3d6;
  --line: #2f3c74; --accent: #9fb4f5; --gold: #e8c26a; --gold-soft: #3a3320; --accent-soft: #24316a;
  --mark: #6b5718; --mark-fg: #fff3c8; --shadow: 0 12px 32px -16px rgba(0, 0, 0, .7); color-scheme: dark } }
:root[data-theme="dark"] {
  --bg: #0e1631; --bg2: #18204a; --spark: rgba(240, 200, 110, .4); --dot: rgba(160, 180, 255, .08);
  --surface: rgba(24, 33, 70, .86); --field: #1d2856; --fg: #eef1fb; --muted: #a9b3d6;
  --line: #2f3c74; --accent: #9fb4f5; --gold: #e8c26a; --gold-soft: #3a3320; --accent-soft: #24316a;
  --mark: #6b5718; --mark-fg: #fff3c8; --shadow: 0 12px 32px -16px rgba(0, 0, 0, .7); color-scheme: dark }
* { box-sizing: border-box }
body {
  background-color: var(--bg);
  background-image:
    radial-gradient(var(--spark) 1.2px, transparent 1.4px),
    radial-gradient(var(--dot) 1.5px, transparent 1.6px),
    radial-gradient(ellipse at 50% -10%, color-mix(in srgb, var(--gold) 28%, transparent), transparent 55%),
    linear-gradient(180deg, var(--bg), var(--bg2));
  background-size: 90px 90px, 22px 22px, 100% 100%, 100% 100%;
  background-position: 13px 27px, 0 0, 0 0, 0 0;
  background-attachment: fixed;
  color: var(--fg); font-family: var(--font-body); font-size: 16px; line-height: 1.65; min-height: 100vh;
  padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px)); padding-block: 28px 56px }
.wrap { max-width: 1100px; margin: 0 auto; display: grid; gap: 24px }
header { text-align: center; display: grid; gap: 4px; justify-items: center }
.hero-menorah { width: 128px; height: auto; color: var(--gold) }
.hero-menorah .flame { fill: var(--gold) }
h1 { font-family: var(--font-display); font-weight: 400; font-size: clamp(1.9rem, 4.5vw, 2.6rem); margin: 4px 0 0; text-wrap: balance; color: var(--accent) }
.lead { margin: 0; color: var(--muted); font-size: 1.05rem }
.panel { background: var(--surface); backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px);
  border: 1px solid var(--line); border-radius: 22px; padding: 22px; display: grid; gap: 16px; min-width: 0; box-shadow: var(--shadow) }
.top { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.4fr); gap: 24px }
@media (max-width: 800px) { .top { grid-template-columns: 1fr } }
.step { display: flex; align-items: center; gap: 10px; font-family: var(--font-display); font-weight: 400; font-size: 1.2rem; margin: 0; color: var(--accent) }
.step b { width: 30px; height: 30px; border-radius: 50%; display: grid; place-items: center; font-family: var(--font-body); font-size: .95rem;
  background: var(--gold-soft); color: var(--gold); border: 1.5px solid var(--gold) }
label { font-size: .95rem; display: block; margin-bottom: 6px }
.hint { font-size: .85rem; color: var(--muted); margin-top: 6px }
input[type=text], textarea { width: 100%; font: inherit; color: var(--fg); background: var(--field); border: 1.5px solid var(--line); border-radius: 14px; padding: 11px 14px; transition: border-color .2s, box-shadow .2s }
input[type=text]:focus, textarea:focus { outline: none; border-color: var(--gold); box-shadow: 0 0 0 4px var(--gold-soft) }
button:focus-visible { outline: 3px solid var(--gold); outline-offset: 2px }
.modes { display: flex; gap: 8px; flex-wrap: wrap }
.modes label { margin: 0; display: flex; align-items: center; gap: 7px; background: var(--field); border: 1.5px solid var(--line); border-radius: 999px; padding: 7px 16px; cursor: pointer; transition: all .2s }
.modes label:has(input:checked) { border-color: var(--gold); background: var(--gold-soft); color: var(--fg) }
.modes input { accent-color: var(--gold) }
#names { min-height: 160px; line-height: 1.9 }
#input { min-height: 240px; resize: vertical; line-height: 1.8 }
.head { display: flex; justify-content: space-between; align-items: center; gap: 10px; flex-wrap: wrap }
.count { font-family: var(--font-body); font-size: .9rem; color: var(--muted); font-variant-numeric: tabular-nums }

/* paper card — shared by the screen grid and print sheets */
.card { position: relative; background: var(--card-bg); color: var(--card-fg); border-radius: 14px; padding: 16px 18px 18px;
  display: flex; flex-direction: column; align-items: center; text-align: center; gap: 6px; min-width: 0;
  outline: 1.5px solid var(--card-gold); outline-offset: -8px; box-shadow: inset 0 0 0 10px var(--card-bg), inset 0 0 0 11px var(--card-line) }
.card .menorah { width: 92px; height: auto; color: var(--card-gold); margin-top: 6px }
.card .menorah .flame { fill: #e9a83a }
.card .spark { position: absolute; width: 14px; height: 14px; color: var(--card-gold) }
.card .s1 { top: 18px; right: 20px } .card .s2 { top: 18px; left: 20px } .card .s3 { bottom: 18px; right: 20px } .card .s4 { bottom: 18px; left: 20px }
.card-body { white-space: pre-wrap; word-wrap: break-word; line-height: 1.75; font-size: 1.02rem; padding: 0 10px 8px; max-width: 100% }
.card-body .first { display: block; font-family: var(--font-display); color: var(--card-blue); font-size: 1.3rem; margin-bottom: 2px }
.card mark { background: none; color: var(--card-blue); font: inherit; padding: 0 }

.notes { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px }
.note-wrap { display: grid; gap: 8px; min-width: 0 }
.note-bar { display: flex; justify-content: space-between; align-items: center; gap: 8px; padding: 0 4px }
.note-num { font-size: .82rem; color: var(--muted); font-variant-numeric: tabular-nums }
.empty { color: var(--muted); padding: 28px; text-align: center; border: 2px dashed var(--line); border-radius: 18px; grid-column: 1 / -1 }

.btns { display: flex; gap: 8px; flex-wrap: wrap; align-items: center }
button { font: inherit; border-radius: 999px; padding: 9px 20px; cursor: pointer; border: none; color: #fff;
  background: linear-gradient(135deg, #2a4597, #3c5cc0); box-shadow: 0 6px 16px -8px #2a4597; transition: transform .15s }
button:hover { transform: translateY(-1px) }
button.gold { background: linear-gradient(135deg, #c4952c, #dcb04a); box-shadow: 0 6px 16px -8px #c4952c; color: #2a2000 }
button.ghost { background: transparent; color: var(--accent); border: 1.5px solid currentColor; box-shadow: none }
button.small { padding: 3px 14px; font-size: .88rem }
.status { font-size: .95rem; color: var(--gold); min-height: 1.4em; text-align: center }

/* print sheets */
.sheets-scroll { overflow-x: auto; padding: 4px 2px 10px }
.sheets { display: grid; gap: 24px; justify-content: center }
.sheet { width: 210mm; height: 297mm; background: #fff; padding: 10mm; display: grid; grid-template-columns: 1fr 1fr; grid-template-rows: repeat(3, 1fr);
  box-shadow: 0 10px 30px -12px rgba(0,0,0,.35); zoom: var(--z, .5) }
.sheet .cell { border: 1px dashed #b9bfd3; padding: 3mm; display: flex; min-height: 0; min-width: 0 }
.sheet .cell .card { flex: 1; justify-content: center }
.sheet .cell:empty { border-color: #e6e8f0 }
.printnote { font-size: .9rem; color: var(--muted); background: var(--gold-soft); border-radius: 12px; padding: 10px 14px }

@media print {
  @page { size: A4; margin: 0 }
  body { background: #fff !important; padding: 0 !important }
  .wrap > *:not(#printPanel), #printPanel > *:not(.sheets-scroll) { display: none !important }
  .wrap, #printPanel { display: block; padding: 0; border: 0; box-shadow: none; background: none; backdrop-filter: none; max-width: none }
  .sheets { display: block } .sheet { zoom: 1 !important; box-shadow: none; break-after: page; margin: 0 }
  * { -webkit-print-color-adjust: exact; print-color-adjust: exact }
}
@media (prefers-reduced-motion: reduce) { * { transition: none !important } }
</style>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <symbol id="menorah" viewBox="0 0 180 120">
      <g fill="none" stroke="currentColor" stroke-width="5" stroke-linecap="round">
        <line x1="20" y1="58" x2="160" y2="58"/>
        <line x1="90" y1="40" x2="90" y2="104"/>
        <path d="M66 112 Q90 98 114 112"/>
        <line x1="62" y1="112" x2="118" y2="112"/>
      </g>
      <g fill="currentColor">
        <rect x="16" y="38" width="8" height="20" rx="2"/><rect x="33" y="38" width="8" height="20" rx="2"/>
        <rect x="50" y="38" width="8" height="20" rx="2"/><rect x="67" y="38" width="8" height="20" rx="2"/>
        <rect x="86" y="22" width="8" height="20" rx="2"/>
        <rect x="105" y="38" width="8" height="20" rx="2"/><rect x="122" y="38" width="8" height="20" rx="2"/>
        <rect x="139" y="38" width="8" height="20" rx="2"/><rect x="156" y="38" width="8" height="20" rx="2"/>
      </g>
      <g class="flame">
        <path d="M20 22 C16 28 17 34 20 35 C23 34 24 28 20 22Z"/><path d="M37 22 C33 28 34 34 37 35 C40 34 41 28 37 22Z"/>
        <path d="M54 22 C50 28 51 34 54 35 C57 34 58 28 54 22Z"/><path d="M71 22 C67 28 68 34 71 35 C74 34 75 28 71 22Z"/>
        <path d="M90 5 C86 11 87 17 90 18 C93 17 94 11 90 5Z"/>
        <path d="M109 22 C105 28 106 34 109 35 C112 34 113 28 109 22Z"/><path d="M126 22 C122 28 123 34 126 35 C129 34 130 28 126 22Z"/>
        <path d="M143 22 C139 28 140 34 143 35 C146 34 147 28 143 22Z"/><path d="M160 22 C156 28 157 34 160 35 C163 34 164 28 160 22Z"/>
      </g>
    </symbol>
    <symbol id="spark" viewBox="0 0 20 20"><path fill="currentColor" d="M10 0 L12 8 L20 10 L12 12 L10 20 L8 12 L0 10 L8 8Z"/></symbol>
  </defs>
</svg>

<div class="wrap" dir="rtl">
  <header>
    <svg class="hero-menorah" aria-hidden="true"><use href="#menorah"/></svg>
    <h1>הכנסת שם לטקסט</h1>
    <p class="lead">מקלידים שם אחד או רשימת שמות, ולכל שם נוצר פתק משלו</p>
  </header>

  <div class="top">
    <section class="panel">
      <h2 class="step"><b>1</b>השמות</h2>
      <div>
        <label for="names">שם הבת, או רשימת שמות</label>
        <textarea id="names" aria-describedby="namesHint">שרה
רבקה
רחל
לאה
מרים
אסתר
חנה</textarea>
        <div class="hint" id="namesHint">שם אחד בכל שורה, או שמות מופרדים בפסיק.</div>
      </div>
      <div>
        <label>איך לזהות את המקום לשם?</label>
        <div class="modes">
          <label><input type="radio" name="mode" id="modePh" value="ph" checked><span>סימן מקום</span></label>
          <label><input type="radio" name="mode" id="modeRep" value="rep"><span>החלפת שם קיים</span></label>
        </div>
      </div>
      <div id="phBox">
        <label for="placeholder">סימן המקום בטקסט</label>
        <input type="text" id="placeholder" value="{שם}" autocomplete="off">
        <div class="hint">השם ייכנס בכל מקום שבו כתוב הסימן. אפשר להצמיד אות, למשל ל{שם}.</div>
      </div>
      <div id="repBox" hidden>
        <label for="oldName">השם שמופיע עכשיו בטקסט</label>
        <input type="text" id="oldName" value="מרים" autocomplete="off">
        <div class="hint">השם יוחלף רק כמילה שלמה, גם כשצמודה אליו אות כמו ל, ב, ו, ה, מ, ש, כ.</div>
      </div>
    </section>

    <section class="panel">
      <div class="head"><h2 class="step"><b>2</b>נוסח הפתק</h2><button class="ghost small" id="clearBtn" type="button">ניקוי</button></div>
      <textarea id="input" aria-label="נוסח הפתק">לך {שם} אהובה!
חנוכה שמח מלא באור ושמחה
שנזכה להודות ולהלל על הניסים והנפלאות

מעריכה,
המורה</textarea>
      <div class="hint">השורה הראשונה מוצגת בפתק כשורת כותרת.</div>
    </section>
  </div>

  <section class="panel">
    <div class="head">
      <h2 class="step"><b>3</b>הפתקים <span class="count" id="count"></span></h2>
      <button id="copyAll" type="button">העתקת כל הפתקים</button>
    </div>
    <div class="status" id="status" aria-live="polite"></div>
    <div class="notes" id="notes"></div>
  </section>

  <section class="panel" id="printPanel">
    <div class="head">
      <h2 class="step"><b>4</b>דף להדפסה <span class="count" id="pages"></span></h2>
      <button class="gold" id="pdfBtn" type="button" hidden>הורדת קובץ PDF</button>
    </div>
    <p class="printnote" id="pdfNote">כך ייראו הדפים: 6 פתקים בכל עמוד בגודל A4, עם קווים מקווקווים לגזירה.</p>
    <div class="status" id="pdfStatus" aria-live="polite"></div>
    <div class="sheets-scroll"><div class="sheets" id="sheets"></div></div>
  </section>
</div>

<script>
const $ = id => document.getElementById(id);
const escRe = s => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
const escHtml = s => s.replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
let notesText = [];

function getNames() {
  return $('names').value.split(/[\n,،]+/).map(s => s.trim()).filter(Boolean);
}

function buildRegex() {
  if ($('modePh').checked) {
    const ph = $('placeholder').value;
    return ph ? new RegExp(escRe(ph), 'g') : null;
  }
  const old = $('oldName').value.trim();
  if (!old) return null;
  return new RegExp('(^|[^\\u05D0-\\u05EAA-Za-z0-9])([ובכלמשה]{0,3})' + escRe(old) + '(?![\\u05D0-\\u05EAA-Za-z0-9])', 'g');
}

// returns plain text + html, with the first line wrapped as a title
function fill(text, name, re, isPh) {
  const lines = text.split('\n');
  let n = 0;
  const one = line => {
    if (!re) return { h: escHtml(line), p: line };
    let h = '', p = '', last = 0, m;
    re.lastIndex = 0;
    while ((m = re.exec(line)) !== null) {
      if (m[0] === '') { re.lastIndex++; continue; }
      const before = line.slice(last, m.index), keep = isPh ? '' : (m[1] + m[2]);
      h += escHtml(before + keep) + '<mark>' + escHtml(name) + '</mark>';
      p += before + keep + name; last = m.index + m[0].length; n++;
    }
    return { h: h + escHtml(line.slice(last)), p: p + line.slice(last) };
  };
  const parts = lines.map(one);
  const html = '<span class="first">' + parts[0].h + '</span>' + parts.slice(1).map(x => x.h).join('\n');
  return { html, plain: parts.map(x => x.p).join('\n'), n };
}

const sparks = '<svg class="spark s1"><use href="#spark"/></svg><svg class="spark s2"><use href="#spark"/></svg><svg class="spark s3"><use href="#spark"/></svg><svg class="spark s4"><use href="#spark"/></svg>';
const card = html => `<div class="card">${sparks}<svg class="menorah" aria-hidden="true"><use href="#menorah"/></svg><div class="card-body">${html}</div></div>`;

function render() {
  const names = getNames();
  const text = $('input').value.replace(/^\n+|\n+$/g, '');
  const re = buildRegex();
  const isPh = $('modePh').checked;
  notesText = [];
  if (!names.length || !text.trim()) {
    const msg = !names.length ? 'יש להקליד שם אחד לפחות' : 'יש להדביק נוסח לפתק';
    $('notes').innerHTML = `<div class="empty">${msg}</div>`;
    $('sheets').innerHTML = ''; $('count').textContent = ''; $('pages').textContent = ''; return;
  }
  let found = true;
  const cards = names.map(name => {
    const r = fill(text, name, re, isPh);
    if (!r.n) found = false;
    notesText.push(r.plain);
    return card(r.html);
  });
  $('notes').innerHTML = cards.map((c, i) => `<div class="note-wrap">
      <div class="note-bar"><span class="note-num">${i + 1}/${names.length} · ${escHtml(names[i])}</span>
      <button class="ghost small" type="button" data-i="${i}">העתקה</button></div>${c}</div>`).join('');
  $('count').textContent = names.length === 1 ? '(פתק אחד)' : `(${names.length} פתקים)`;
  if (!found) $('count').textContent += ' · לא נמצא בנוסח מקום לשם';

  let sheets = '';
  for (let p = 0; p < cards.length; p += 6) {
    const cells = [];
    for (let k = 0; k < 6; k++) cells.push(`<div class="cell">${cards[p + k] || ''}</div>`);
    sheets += `<div class="sheet" dir="rtl">${cells.join('')}</div>`;
  }
  $('sheets').innerHTML = sheets;
  const pc = Math.ceil(cards.length / 6);
  $('pages').textContent = pc === 1 ? '(עמוד אחד)' : `(${pc} עמודים)`;
  fitSheets();
}

function fitSheets() {
  const w = $('printPanel').clientWidth - 48;
  const z = Math.min(0.62, Math.max(0.3, w / 794));
  document.querySelectorAll('.sheet').forEach(s => s.style.setProperty('--z', z.toFixed(3)));
}
addEventListener('resize', fitSheets);

function syncMode() {
  $('phBox').hidden = !$('modePh').checked;
  $('repBox').hidden = $('modePh').checked;
  render();
}

function flash(msg) { $('status').textContent = msg; clearTimeout(flash.t); flash.t = setTimeout(() => $('status').textContent = '', 2500); }

function copy(text, el, okMsg) {
  const fallback = () => {
    const r = document.createRange(); r.selectNodeContents(el);
    const s = getSelection(); s.removeAllRanges(); s.addRange(r);
    flash('הטקסט סומן. אפשר להעתיק עם Ctrl+C');
  };
  try { navigator.clipboard.writeText(text).then(() => flash(okMsg), fallback); } catch (e) { fallback(); }
}

['names','placeholder','oldName','input'].forEach(id => $(id).addEventListener('input', render));
$('modePh').addEventListener('change', syncMode);
$('modeRep').addEventListener('change', syncMode);
$('clearBtn').addEventListener('click', () => { $('input').value = ''; render(); $('input').focus(); });
$('notes').addEventListener('click', e => {
  const b = e.target.closest('button[data-i]'); if (!b) return;
  const i = +b.dataset.i;
  copy(notesText[i], b.closest('.note-wrap').querySelector('.card-body'), `הפתק של ${getNames()[i]} הועתק`);
});
$('copyAll').addEventListener('click', () => {
  if (!notesText.length) return;
  copy(notesText.join('\n\n- - - - - - - - - -\n\n'), $('notes'), `${notesText.length} פתקים הועתקו`);
});

render();

/* ---------- PDF: draw each A4 sheet on a canvas, then wrap the JPEGs in a small PDF ---------- */
const PW = 1240, PH = 1754, MM = PW / 210;
const C = { bg: '#fffdf7', fg: '#1d2a55', blue: '#2a4597', gold: '#c4952c', line: '#ead9a8', flame: '#e9a83a', cut: '#b9bfd3' };
const FLAMES = [20, 37, 54, 71, 109, 126, 143, 160];
const flamePath = (x, top) => new Path2D(`M${x} ${top} C${x-4} ${top+6} ${x-3} ${top+12} ${x} ${top+13} C${x+3} ${top+12} ${x+4} ${top+6} ${x} ${top}Z`);

function roundRect(ctx, x, y, w, h, r) {
  ctx.beginPath(); ctx.moveTo(x + r, y); ctx.arcTo(x + w, y, x + w, y + h, r); ctx.arcTo(x + w, y + h, x, y + h, r);
  ctx.arcTo(x, y + h, x, y, r); ctx.arcTo(x, y, x + w, y, r); ctx.closePath();
}

function drawMenorah(ctx, cx, top, width) {
  const s = width / 180;
  ctx.save(); ctx.translate(cx - width / 2, top); ctx.scale(s, s);
  ctx.strokeStyle = C.gold; ctx.fillStyle = C.gold; ctx.lineWidth = 5; ctx.lineCap = 'round';
  ctx.beginPath(); ctx.moveTo(20, 58); ctx.lineTo(160, 58); ctx.moveTo(90, 40); ctx.lineTo(90, 104);
  ctx.moveTo(66, 112); ctx.quadraticCurveTo(90, 98, 114, 112); ctx.moveTo(62, 112); ctx.lineTo(118, 112); ctx.stroke();
  [16, 33, 50, 67, 105, 122, 139, 156].forEach(x => ctx.fillRect(x, 38, 8, 20)); ctx.fillRect(86, 22, 8, 20);
  ctx.fillStyle = C.flame; FLAMES.forEach(x => ctx.fill(flamePath(x, 22))); ctx.fill(flamePath(90, 5));
  ctx.restore();
}

function drawSpark(ctx, cx, cy, size) {
  const s = size / 20;
  ctx.save(); ctx.translate(cx - size / 2, cy - size / 2); ctx.scale(s, s); ctx.fillStyle = C.gold;
  ctx.fill(new Path2D('M10 0 L12 8 L20 10 L12 12 L10 20 L8 12 L0 10 L8 8Z')); ctx.restore();
}

function wrapLine(ctx, text, maxW) {
  if (!text) return [''];
  const words = text.split(' '), out = []; let cur = '';
  for (const w of words) {
    const t = cur ? cur + ' ' + w : w;
    if (ctx.measureText(t).width <= maxW || !cur) cur = t; else { out.push(cur); cur = w; }
  }
  out.push(cur); return out;
}

function drawCard(ctx, x, y, w, h, text) {
  roundRect(ctx, x, y, w, h, 3.5 * MM); ctx.fillStyle = C.bg; ctx.fill();
  ctx.lineWidth = 0.45 * MM; ctx.strokeStyle = C.gold; roundRect(ctx, x + 2 * MM, y + 2 * MM, w - 4 * MM, h - 4 * MM, 2 * MM); ctx.stroke();
  ctx.lineWidth = 0.25 * MM; ctx.strokeStyle = C.line; roundRect(ctx, x + 2.9 * MM, y + 2.9 * MM, w - 5.8 * MM, h - 5.8 * MM, 1.6 * MM); ctx.stroke();
  const sp = 3.3 * MM, o = 5.6 * MM;
  drawSpark(ctx, x + o, y + o, sp); drawSpark(ctx, x + w - o, y + o, sp); drawSpark(ctx, x + o, y + h - o, sp); drawSpark(ctx, x + w - o, y + h - o, sp);

  const maxW = w - 16 * MM, cx = x + w / 2, menW = 24 * MM, menH = menW * 120 / 180, gap = 3 * MM, avail = h - 14 * MM;
  const src = text.split('\n');
  let k = 1, rows, textH;
  for (let tries = 0; tries < 14; tries++) {
    const f1 = 6 * MM * k, f2 = 4.3 * MM * k;
    rows = []; textH = 0;
    src.forEach((line, i) => {
      const font = i === 0 ? `${f1}px "Suez One", serif` : `${f2}px "Varela Round", sans-serif`;
      const lh = (i === 0 ? 1.5 : 1.75) * (i === 0 ? f1 : f2);
      ctx.font = font;
      wrapLine(ctx, line, maxW).forEach(t => { rows.push({ t, font, lh, color: i === 0 ? C.blue : C.fg }); textH += lh; });
    });
    if (menH + gap + textH <= avail) break;
    k *= 0.92;
  }
  let cy = y + (h - (menH + gap + textH)) / 2;
  drawMenorah(ctx, cx, cy, menW); cy += menH + gap;
  ctx.direction = 'rtl'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
  rows.forEach(r => { ctx.font = r.font; ctx.fillStyle = r.color; if (r.t) ctx.fillText(r.t, cx, cy + r.lh / 2); cy += r.lh; });
}

function drawSheet(texts) {
  const cv = document.createElement('canvas'); cv.width = PW; cv.height = PH; cv.dir = 'rtl';
  const ctx = cv.getContext('2d');
  ctx.fillStyle = '#ffffff'; ctx.fillRect(0, 0, PW, PH);
  const m = 10 * MM, cw = (PW - 2 * m) / 2, ch = (PH - 2 * m) / 3, pad = 3 * MM;
  texts.forEach((t, k) => {
    const col = k % 2, row = Math.floor(k / 2);
    const x = m + (1 - col) * cw, y = m + row * ch;          // right column first
    ctx.save(); ctx.setLineDash([2.2 * MM, 1.6 * MM]); ctx.lineWidth = 0.3 * MM; ctx.strokeStyle = C.cut;
    ctx.strokeRect(x, y, cw, ch); ctx.restore();
    drawCard(ctx, x + pad, y + pad, cw - 2 * pad, ch - 2 * pad, t);
  });
  return cv;
}

function buildPdf(images) {
  const enc = new TextEncoder(), parts = [], off = []; let len = 0;
  const push = d => { const b = typeof d === 'string' ? enc.encode(d) : d; parts.push(b); len += b.length; };
  const obj = (num, fn) => { off[num] = len; push(`${num} 0 obj\n`); fn(); push('\nendobj\n'); };
  const n = images.length, W = 595.28, H = 841.89;
  push('%PDF-1.4\n%âãÏÓ\n');
  obj(1, () => push('<< /Type /Catalog /Pages 2 0 R >>'));
  obj(2, () => push(`<< /Type /Pages /Kids [${images.map((_, i) => `${3 + 3 * i} 0 R`).join(' ')}] /Count ${n} >>`));
  images.forEach((img, i) => {
    const p = 3 + 3 * i, c = p + 1, im = p + 2, cs = `q ${W} 0 0 ${H} 0 0 cm /Im${i} Do Q`;
    obj(p, () => push(`<< /Type /Page /Parent 2 0 R /MediaBox [0 0 ${W} ${H}] /Resources << /XObject << /Im${i} ${im} 0 R >> >> /Contents ${c} 0 R >>`));
    obj(c, () => push(`<< /Length ${cs.length} >>\nstream\n${cs}\nendstream`));
    obj(im, () => { push(`<< /Type /XObject /Subtype /Image /Width ${PW} /Height ${PH} /ColorSpace /DeviceRGB /BitsPerComponent 8 /Filter /DCTDecode /Length ${img.length} >>\nstream\n`); push(img); push('\nendstream'); });
  });
  const total = 3 + 3 * n, xref = len;
  push(`xref\n0 ${total}\n0000000000 65535 f \n`);
  for (let k = 1; k < total; k++) push(String(off[k]).padStart(10, '0') + ' 00000 n \n');
  push(`trailer\n<< /Size ${total} /Root 1 0 R >>\nstartxref\n${xref}\n%%EOF`);
  return new Blob(parts, { type: 'application/pdf' });
}

async function makePdf() {
  await Promise.all(['Suez One', 'Varela Round'].map(f => document.fonts.load(`40px "${f}"`, 'אבג')));
  await document.fonts.ready;
  const images = [];
  for (let p = 0; p < notesText.length; p += 6) {
    const cv = drawSheet(notesText.slice(p, p + 6));
    const blob = await new Promise(r => cv.toBlob(r, 'image/jpeg', 0.92));
    images.push(new Uint8Array(await blob.arrayBuffer()));
  }
  return buildPdf(images);
}
window.__makePdf = makePdf;

// Saved as a standalone file (not inside Claude): a plain browser download works there
const standaloneSave = {
  save: async ({ filename, data }) => {
    // a data: link keeps the file name even when the page is opened straight from disk
    const url = await new Promise((res, rej) => { const fr = new FileReader(); fr.onload = () => res(fr.result); fr.onerror = rej; fr.readAsDataURL(data); });
    const a = document.createElement('a');
    a.href = url; a.download = 'hanukkah-notes.pdf'; document.body.appendChild(a); a.click(); a.remove();
    return { status: 'saved' };
  }
};
let isStandalone = false;
try { isStandalone = window.self === window.top; } catch (e) {}

(async () => {
  let downloads = null;
  if (isStandalone && !window.claude?.use) {
    downloads = standaloneSave;
  } else {
    let tries = 0;
    while (!window.claude?.use && tries++ < 33) await new Promise(r => setTimeout(r, 300));
    downloads = window.claude?.use ? await window.claude.use('downloads') : null;
  }
  if (!downloads) return;
  const btn = $('pdfBtn'); btn.hidden = false;
  $('pdfNote').textContent = 'כך ייראו הדפים: 6 פתקים בכל עמוד בגודל A4, עם קווים מקווקווים לגזירה. לחצו על "הורדת קובץ PDF" כדי לשמור אותם.';
  const say = m => { $('pdfStatus').textContent = m; };
  btn.addEventListener('click', async () => {
    if (!notesText.length) { say('יש להקליד שם ונוסח לפני ההורדה'); return; }
    btn.disabled = true; say('מכין את הקובץ...');
    try {
      const pdf = await makePdf();
      await downloads.save({ filename: 'פתקי חנוכה.pdf', data: pdf });
      say('הקובץ נשמר');
    } catch (e) {
      const c = e && e.code;
      say(c === 'declined' ? 'ההורדה בוטלה' : c === 'rate_limited' ? 'חלון שמירה כבר פתוח. נסו שוב בעוד רגע'
        : c === 'host_unavailable' ? 'אי אפשר לשמור קבצים באפליקציה הזו. פתחו את הכלי בדפדפן או במחשב'
        : 'לא הצלחנו לשמור את הקובץ כאן');
    } finally { btn.disabled = false; }
  });
})();
</script>

</body></html>
<!-- Injection By NetFree -->
<script src="//netfree.link/injection-script/go-payment.js" type="text/javascript" async ></script>
<script src="//netfree.link/injection-script/popup-card-init.js" type="text/javascript" async ></script>
