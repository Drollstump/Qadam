# Flow section build script (tested)

Tested on 2026-12-19 in **SAT preparation (Copy)**: page **Flows**, sections
«Study reminder — mobile» and «Study reminder — web» (6 screens each, labels, notes,
5 arrows). One `use_figma` call builds one section. Run it twice: `P = 'mobile'`, then
`P = 'web'` (the web section sits under the mobile one).

## How to use it

1. Read the brief and the FigJam flowchart (`get_figjam`).
2. Copy the script below and change only blocks 1–3:
   - **1. Settings:** `P`, `FEATURE`, `SLUG`.
   - **2. SCREENS:** one entry per screen in the brief: `code`, `name`, `area` (frame name prefix),
     `title` (App bar Title on mobile, H1 on web), `root` (Top bar Active on web: Home, Practice,
     Plans, Profile), `back` (Back link label on web, optional), `body` (build the content from the
     helpers: `emptyState`, `timeField`, `alert`, `button`, `warmCard`, `skeletons`, `txt`, `inst`,
     `box`, `add` — add your own helpers the same way, always from system components), `actions`
     (`[['Primary','Label'], ['Text','Label']]`).
   - **3. Grid and texts:** `pos` (`[column, row]` by F5–F7), `when` (F8), `notes` (F9), `LANES`
     (`[letter, first screen code, lane name]`), `arrows` (`[from, to, magnetFrom, magnetTo, label]`,
     every transition of the flowchart, labels exactly as on FigJam; lane change straight below = `['A2','B1','DOWN','DOWN',label]`
     with B1 in A2's column; if a branch row is under A2, put B1 further right and use `'RIGHT','LEFT'`).
3. Run once per platform. Re-running replaces the section of the same name.
4. Run `references/flow-check.md` (no issues), screenshot each section (F14) and tick «Figma mobile» /
   «Figma web» in the brief's Cross-check.

What it relies on (all in this file): components by id (keys.md), Theme / Spacing / Size variables
by id (tokens.md), the connector `2009:663`, the label `206:4384` and the note `206:4387` on page
Practice flow, which are cloned.

## Script

```js
// ===== 1. Settings: change for every feature =====
const P = 'mobile';                 // run once with 'mobile', once with 'web'
const FEATURE = 'Study reminder';    // section names: '<FEATURE> — mobile' / '<FEATURE> — web'
const SLUG = 'study-reminder';       // features/<SLUG>/brief.md
const PAGE = 'Flows';                // page for all flow sections
const M = P === 'mobile';
const created = [];
// ---------- page and section ----------
let page = figma.root.children.find(p => p.name === PAGE);
if (!page) {
  page = figma.createPage(); page.name = PAGE;
  const arch = figma.root.children.find(p => p.name === 'Archive');
  const sep = figma.root.children.indexOf(arch);
  figma.root.insertChild(sep > 0 ? sep - 1 : figma.root.children.length, page);
}
await figma.setCurrentPageAsync(page);
const old = page.children.find(n => n.name === (M ? FEATURE + ' — mobile' : FEATURE + ' — web'));
if (old) old.remove(); // re-run replaces it (it is placed again under the other sections)
await Promise.all(['Regular','Medium','Semi Bold','Bold'].map(s => figma.loadFontAsync({family:'Inter', style:s})));
const V = async id => { const v = await figma.variables.getVariableByIdAsync('VariableID:' + id); if (!v) throw new Error('no var ' + id); return v; };
const [surfSub, surfDef, borderSub, textPri, textSec, iconMuted, sp4, sp8, sp12, sp16, sp24, sp32, sp48, margin, home, rLg] = await Promise.all(
  ['137:2907','137:2906','137:2931','137:2893','137:2894','137:3020','63:44','63:45','63:46','63:47','63:48','63:49','63:50','147:2976','149:2892','63:54'].map(V));
const paint = v => figma.variables.setBoundVariableForPaint({type:'SOLID', color:{r:0,g:0,b:0}}, 'color', v);
const ST = {MobH1:'S:c9c583307b6ddc7f2547e2148a7a8faed6e89e66,', MobH3:'S:aaecf10d03b49d2062d986a92a3ed5ba54b06387,', MobBody:'S:f058ed55b92128f4229a1b8d827344f5436e607e,', Caption:'S:61eaabe58e384c19f2b11c981fa88f93f7b73999,', Display:'S:7c474a64f62dd9c29852cd5244178d8274887f68,', H1:'S:59b38693b5356feeeaf803d5a7fbbd8c00d00b81,', H3:'S:587264247d6fc335cd70c6be3b508a34b0be08c3,', BodyM:'S:61986aa72b018bede1048a871da3250d7d4b26d7,'};
async function txt(s, style, color) { const t = figma.createText(); await t.setTextStyleIdAsync(ST[style]); t.characters = s; t.fills = [paint(color || textPri)]; return t; }
const sets = {};
async function inst(id, props) {
  if (!sets[id]) sets[id] = await figma.getNodeByIdAsync(id);
  const s = sets[id];
  const i = (s.type === 'COMPONENT_SET' ? s.defaultVariant : s).createInstance();
  if (props) i.setProperties(props);
  return i;
}
async function setTxt(i, name, val) {
  const key = Object.keys(i.componentProperties).find(k => k.split('#')[0] === name && i.componentProperties[k].type === 'TEXT');
  if (key) { i.setProperties({[key]: val}); return; }
  const t = i.findOne(n => n.type === 'TEXT' && n.name === name);
  if (!t) throw new Error('no text ' + name + ' in ' + i.name);
  if (t.fontName === figma.mixed) { for (const seg of t.getStyledTextSegments(['fontName'])) await figma.loadFontAsync(seg.fontName); } else await figma.loadFontAsync(t.fontName);
  t.characters = val;
}
function hideText(i, name) { const t = i.findOne(n => n.type === 'TEXT' && n.name === name); if (!t) throw new Error('no ' + name); t.visible = false; }
function box(dir, name, gap, opts = {}) {
  const f = figma.createAutoLayout(dir, {name}); f.fills = [];
  if (gap) f.setBoundVariable('itemSpacing', gap);
  return f;
}
function add(parent, node, fillW = true) { parent.appendChild(node); if (fillW) node.layoutSizingHorizontal = 'FILL'; return node; }
// ---------- content builders (same data on both platforms) ----------
async function emptyState() {
  const e = await inst('74:831'); await setTxt(e, 'Title', 'No reminder yet'); hideText(e, 'Description');
  const lbl = e.findOne(n => n.type === 'TEXT' && n.name === 'Label'); let b = lbl; while (b && b.parent !== e && !(b.type === 'INSTANCE' && b !== e)) b = b.parent;
  if (b && b !== e) b.visible = false; else throw new Error('no empty-state button');
  return e;
}
async function timeField() { const d = await inst('68:163', {State:'Filled'}); await setTxt(d, 'Label', 'Reminder time'); await setTxt(d, 'Value', '19:00'); return d; }
async function alert(tone, title, msg) { const a = await inst('74:762', {Tone: tone}); await setTxt(a, 'Title', title); await setTxt(a, 'Message', msg); return a; }
async function button(type, label) { const b = await inst('66:184', {Type: type, State: 'Default'}); await setTxt(b, 'Label', label); return b; }
async function warmCard() {
  const c = box('VERTICAL', 'Card / Warm-up', M ? sp12 : sp16);
  c.fills = [paint(surfDef)]; c.strokes = [paint(borderSub)]; c.strokeWeight = 1; c.strokeAlign = 'INSIDE';
  for (const k of ['topLeftRadius','topRightRadius','bottomLeftRadius','bottomRightRadius']) c.setBoundVariable(k, rLg);
  for (const k of ['paddingLeft','paddingRight','paddingTop','paddingBottom']) c.setBoundVariable(k, M ? sp16 : sp24);
  const t = await txt('5 questions', M ? 'MobH3' : 'H3'); add(c, t); t.textAutoResize = 'HEIGHT';
  const meta = box('HORIZONTAL', 'Row / Duration', sp8); meta.counterAxisAlignItems = 'CENTER';
  const ic = await inst('65:130'); meta.appendChild(ic);
  for (const v of ic.findAll(n => n.name === 'stroke' && 'strokes' in n)) v.strokes = [paint(iconMuted)];
  meta.appendChild(await txt('About 5 min', 'Caption', textSec)); add(c, meta, false);
  const badge = await inst('73:111', {Tone:'Warning'}); await setTxt(badge, 'Label', 'Daily streak'); c.appendChild(badge);
  return c;
}
async function skeletons(parent) {
  add(parent, await inst('74:855', {Type:'Card'}));
  add(parent, await inst('74:855', {Type:'Line'}));
  add(parent, await inst('74:855', {Type:'Line'}));
}
// ===== 2. Feature data: one entry per screen of the brief (code, name, area, App bar / page title,
// Top bar root, optional Back link, body built from the helpers above, actions [Type, Label]) =====
const SCREENS = [
  {code:'A1', name:'Reminders', area:'Reminders', title:'Reminders', root:'Profile', back:'Profile',
   body: async p => { add(p, await emptyState()); const s = box('VERTICAL','Section / Time', sp8); add(p, s); add(s, await timeField()); const c = await txt('One reminder a day.', 'Caption', textSec); add(s, c); c.textAutoResize = 'HEIGHT'; },
   actions: [['Primary','Turn on reminder']]},
  {code:'A2', name:'Reminder on', area:'Reminders', title:'Reminders', root:'Profile', back:'Profile',
   body: async p => { add(p, await alert('Success','Reminder is on','Every day at 19:00.')); add(p, await timeField()); },
   actions: [['Primary','Change time'],['Text','Turn off']]},
  {code:'A3', name:'Notifications blocked', area:'Reminders', title:'Reminders', root:'Profile', back:'Profile',
   body: async p => { add(p, await alert('Error','Notifications are blocked','Allow them in your device settings, then try again.')); add(p, await timeField()); },
   actions: [['Primary','Try again']]},
  {code:'B1', name:'Loading warm-up', area:'Practice', title:"Today's warm-up", root:'Practice',
   body: async p => { await skeletons(p); }, actions: []},
  {code:'B2', name:"Today's warm-up", area:'Practice', title:"Today's warm-up", root:'Practice',
   body: async p => { add(p, await warmCard()); }, actions: [['Primary','Start warm-up']]},
  {code:'B3', name:'Warm-up failed', area:'Practice', title:"Today's warm-up", root:'Practice',
   body: async p => { add(p, await alert('Error',"Couldn't load your warm-up",'Check your connection and try again.')); }, actions: [['Primary','Try again']]},
];
async function buildMobile(s) {
  const f = figma.createFrame(); f.name = `${s.area} / ${s.code} · ${s.name} · light`;
  f.layoutMode = 'VERTICAL'; f.primaryAxisSizingMode = 'FIXED'; f.counterAxisSizingMode = 'FIXED'; f.resize(375, 812);
  f.fills = [paint(surfSub)]; f.clipsContent = true; f.itemSpacing = 0;
  add(f, await inst('147:3078', {Type:'Nested'})); await setTxt(f.children[0], 'Title', s.title);
  const c = box('VERTICAL', 'Content', sp24); add(f, c); c.layoutSizingVertical = 'FILL';
  c.setBoundVariable('paddingLeft', margin); c.setBoundVariable('paddingRight', margin); c.setBoundVariable('paddingTop', sp24); c.setBoundVariable('paddingBottom', sp24);
  c.clipsContent = true;
  await s.body(c);
  if (s.actions.length) {
    const a = box('VERTICAL', 'Action area', sp8); add(f, a);
    a.fills = [paint(surfDef)]; a.strokes = [paint(borderSub)]; a.strokeTopWeight = 1; a.strokeBottomWeight = 0; a.strokeLeftWeight = 0; a.strokeRightWeight = 0; a.strokeAlign = 'INSIDE';
    a.setBoundVariable('paddingLeft', margin); a.setBoundVariable('paddingRight', margin); a.setBoundVariable('paddingTop', sp16); a.setBoundVariable('paddingBottom', home);
    for (const [t, l] of s.actions) add(a, await button(t, l));
  }
  return f;
}
async function buildWeb(s) {
  const f = figma.createFrame(); f.name = `${s.area} / ${s.code} · ${s.name} · light`;
  f.layoutMode = 'VERTICAL'; f.primaryAxisSizingMode = 'FIXED'; f.counterAxisSizingMode = 'FIXED'; f.resize(1440, 1024);
  f.fills = [paint(surfSub)]; f.clipsContent = true; f.counterAxisAlignItems = 'CENTER'; f.setBoundVariable('itemSpacing', sp48);
  add(f, await inst('73:400', {Active: s.root}));
  const c = box('VERTICAL', 'Content', sp32); f.appendChild(c); c.resize(1280, 100); c.layoutSizingHorizontal = 'FIXED'; c.layoutSizingVertical = 'HUG';
  if (s.back) { const b = await inst('73:475'); await setTxt(b, 'Label', s.back); c.appendChild(b); }
  c.appendChild(await txt(s.title, 'H1'));
  const main = box('VERTICAL', 'Main', sp24); c.appendChild(main); main.resize(840, 100); main.layoutSizingHorizontal = 'FIXED'; main.layoutSizingVertical = 'HUG';
  await s.body(main);
  if (s.actions.length) {
    const r = box('HORIZONTAL', 'Row / Actions', sp12); add(main, r); r.primaryAxisAlignItems = 'MAX';
    for (const [t, l] of [...s.actions].reverse()) r.appendChild(await button(t, l));
  }
  return f;
}
// ---------- section layout ----------
const G = M ? {sw:375, sh:812, col:1100, row:1412} : {sw:1440, sh:1024, col:3400, row:1700};
// ===== 3. Grid [column, row] (F5–F7), When lines (F8), notes (F9), arrows (F12) =====
const pos = {A1:[0,0], A2:[1,0], A3:[1,1], B1:[3,2], B2:[4,2], B3:[4,3]};
const when = {A1:'When: opened Profile › Reminders', A2:'When: tapped Turn on reminder (notifications allowed)', A3:'When: tapped Turn on reminder (notifications blocked)', B1:'When: tapped the reminder', B2:'When: waited, the warm-up loaded', B3:'When: waited, the warm-up failed to load'};
const notes = {A1:['Empty state','No reminder yet. Time defaults to 19:00, one reminder a day; the button shows loading while it saves.'],
  A2:['Reminder on','Shown when notifications are allowed. The time can be changed or the reminder turned off.'],
  A3:['Blocked','Notifications are blocked on the device. The message says how to allow them; Try again checks again.'],
  B1:['Loading','Opened from the reminder. A skeleton keeps the final layout while the warm-up loads.'],
  B2:['Warm-up','Always 5 questions, about 5 minutes: one tap from the reminder to the first question.'],
  B3:['Error','The warm-up failed to load. Try again reloads it; nothing else changes.']};
const sec = figma.createSection(); sec.name = M ? FEATURE + ' — mobile' : FEATURE + ' — web';
// section size from the grid; placed 600 px under every other section on the page (web goes under mobile)
const maxC = Math.max(...Object.values(pos).map(p => p[0])), maxR = Math.max(...Object.values(pos).map(p => p[1]));
G.W = 100 + maxC * G.col + G.sw + 32 + 320 + 300; G.H = 400 + maxR * G.row + G.sh + 300;
G.y0 = Math.max(0, ...page.children.filter(n => n.type === 'SECTION').map(n => n.y + n.height + 600));
page.appendChild(sec); sec.x = 0; sec.y = G.y0; sec.resizeWithoutConstraints(G.W, G.H); created.push(sec.id);
const hd = await txt(sec.name, 'Display'); sec.appendChild(hd); hd.x = 100; hd.y = 40;
const ds = await txt("Lanes follow the user's path. Screen codes match the FigJam flowchart and features/" + SLUG + "/brief.md.", 'BodyM', textSec); sec.appendChild(ds); ds.x = 100; ds.y = 112;
const labelSrc = await figma.getNodeByIdAsync('206:4384'), noteSrc = await figma.getNodeByIdAsync('206:4387'), arrowSrc = await figma.getNodeByIdAsync('2009:663');
const frames = {};
for (const s of SCREENS) {
  const [c, r] = pos[s.code]; const x = 100 + c * G.col, y = 400 + r * G.row;
  const f = M ? await buildMobile(s) : await buildWeb(s); sec.appendChild(f); f.x = x; f.y = y; frames[s.code] = f; created.push(f.id);
  const lb = labelSrc.clone(); sec.appendChild(lb); lb.name = 'Label · ' + s.code;
  const [t1, t2] = lb.children; t1.characters = `${s.code} · ${s.name}`; t1.name = t1.characters; t2.characters = when[s.code]; t2.name = t2.characters;
  lb.primaryAxisSizingMode = 'AUTO'; lb.resize(Math.min(480, G.sw - 48), lb.height); // label never reaches the arrow lane (F7)
  for (const t of lb.children) { t.layoutSizingHorizontal = 'FILL'; t.textAutoResize = 'HEIGHT'; }
  lb.x = x; lb.y = y - 18 - lb.height;
  const nt = noteSrc.clone(); sec.appendChild(nt); nt.name = 'Note · ' + s.code;
  await setTxt(nt, 'Title', notes[s.code][0]); await setTxt(nt, 'Message', notes[s.code][1]);
  nt.x = x + G.sw + 32; nt.y = y;
}
const LANES = [['A','A1','Turn on reminder'],['B','B1','Practise from the reminder']]; // [letter, first screen, lane name]
for (const [lane, code, name] of LANES) {
  const t = await txt(`${lane} · ${name}`, 'H1'); sec.appendChild(t); t.name = 'Lane · ' + t.characters;
  t.textAutoResize = 'WIDTH_AND_HEIGHT'; if (t.width > G.sw - 48) { t.resize(G.sw - 48, t.height); t.textAutoResize = 'HEIGHT'; }
  const lbl = sec.children.find(n => n.name === 'Label · ' + code); // a wrapped label is taller: keep 16 px above it
  t.x = frames[code].x; t.y = Math.min(frames[code].y - 190, lbl.y - 16 - t.height);
}
// keep the header free: if a wrapped title or label climbs above y 170, move everything else down
const top = Math.min(...sec.children.filter(n => n !== hd && n !== ds).map(n => n.y));
if (top < 170) { const d = 170 - top; for (const n of sec.children) if (n !== hd && n !== ds) n.y += d; sec.resizeWithoutConstraints(sec.width, sec.height + d); }
const arrows = [['A1','A2','RIGHT','LEFT','tapped Turn on reminder'],['A1','A3','RIGHT','LEFT','tapped Turn on reminder'],['A2','B1','RIGHT','LEFT','tapped the reminder'],['B1','B2','RIGHT','LEFT','waited'],['B1','B3','RIGHT','LEFT','waited']];
await figma.loadFontAsync(arrowSrc.text.fontName);
for (const [a, b, m1, m2, label] of arrows) {
  const k = arrowSrc.clone(); sec.appendChild(k);
  if (m1 === 'DOWN') { // next lane straight below (F7): ends near the right edge, past the lane title and label
    k.connectorStart = {endpointNodeId: frames[a].id, position: {x: G.sw - 24, y: frames[a].height}};
    k.connectorEnd = {endpointNodeId: frames[b].id, position: {x: G.sw - 24, y: 0}};
  } else { k.connectorStart = {endpointNodeId: frames[a].id, magnet: m1}; k.connectorEnd = {endpointNodeId: frames[b].id, magnet: m2}; }
  k.connectorLineType = 'STRAIGHT'; k.connectorStartStrokeCap = 'NONE'; k.connectorEndStrokeCap = 'ARROW_LINES'; k.strokeWeight = 4;
  k.text.characters = label; k.name = `Arrow · ${label}`; created.push(k.id);
}
return {page: page.id, section: sec.id, frames: Object.fromEntries(Object.entries(frames).map(([k,f]) => [k, {id:f.id, h:f.height}])), created};
```
