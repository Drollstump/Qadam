# Flow section check script (F14)

Read-only. Run it with `use_figma` after building both sections. It returns, per section, every
problem it finds; an empty `issues` list means the section passes. Tested 2026-12-19 on four
sections (study-reminder, coffee-order, a 3-lane mock test): it caught an arrow crossing a label,
an arrow crossing a branch screen and a lane title overlapping a wrapped label.

It checks:
- screen size (375 × 812 mobile, 1440 × 1024 web) and frame name `<Area> / <code> · <name> · <theme>`;
- every screen has `Label · <code>` with "<code> · <name>" and "When: …", 18 px above the screen,
  and `Note · <code>`;
- no placeholder text ("Title", "Label", "Value"…) and no hand-drawn shapes outside components;
- nothing sticks out of a screen;
- every arrow is named `Arrow · <label>`, has a label, is straight, is attached to two screens and
  does not cross any screen, label, note, lane title or the section header;
- screens, labels, notes and lane titles do not overlap; everything is inside the section.

```js
const PAGE_NAME = 'Flows';
const page = figma.root.children.find(p => p.name === PAGE_NAME);
await figma.setCurrentPageAsync(page);
const report = [];
for (const sec of page.children.filter(n => n.type === 'SECTION')) {
  const issues = [];
  const mobile = / — mobile$/.test(sec.name), web = / — web$/.test(sec.name);
  if (!mobile && !web) issues.push('section name must end with " — mobile" or " — web"');
  const W = mobile ? 375 : 1440, H = mobile ? 812 : 1024;
  const kids = sec.children;
  const screens = kids.filter(n => n.type === 'FRAME' && /\/ [A-Z]\d+ · /.test(n.name));
  const labels = kids.filter(n => n.name.startsWith('Label · '));
  const notes = kids.filter(n => n.name.startsWith('Note · '));
  const lanes = kids.filter(n => n.name.startsWith('Lane · '));
  const heads = kids.filter(n => n.type === 'TEXT' && (n.y === 40 || n.y === 112));
  const conns = kids.filter(n => n.type === 'CONNECTOR');
  const codeOf = n => (n && n.name.match(/\/ ([A-Z]\d+) · /) || [])[1];
  for (const s of screens) {
    const c = codeOf(s);
    if (Math.round(s.width) !== W || Math.round(s.height) < H) issues.push(`${c}: size ${s.width}×${s.height}, need ${W}×${H}`);
    if (!/ · (light|dark)$/.test(s.name)) issues.push(`${c}: frame name should end with the theme`);
    const lb = labels.find(l => l.name === 'Label · ' + c);
    if (!lb) issues.push(`${c}: no label`); else {
      const tx = lb.findAll(n => n.type === 'TEXT').map(t => t.characters);
      if (!tx.some(t => t.startsWith(c + ' · '))) issues.push(`${c}: label lacks "code · name"`);
      if (!tx.some(t => t.startsWith('When: '))) issues.push(`${c}: no "When:" line`);
      const gap = s.y - (lb.y + lb.height); if (Math.abs(gap - 18) > 2) issues.push(`${c}: label gap ${gap}, need 18`);
    }
    if (!notes.find(n => n.name === 'Note · ' + c)) issues.push(`${c}: no note`);
    for (const t of s.findAll(n => n.type === 'TEXT' && n.visible)) if (/^(Title|Label|Heading|Lorem|Value|Message|Description)$/.test(t.characters)) issues.push(`${c}: placeholder text "${t.characters}"`);
    const inInst = m => { while (m && m !== s) { if (m.type === 'INSTANCE') return true; m = m.parent; } return false; };
    const raw = s.findAll(n => ['RECTANGLE','ELLIPSE','VECTOR','POLYGON','STAR','LINE'].includes(n.type) && !inInst(n));
    if (raw.length) issues.push(`${c}: ${raw.length} hand-drawn shapes outside components`);
    const f = s.absoluteBoundingBox;
    for (const n of s.findAll(n => n.visible && n.absoluteBoundingBox)) {
      const b = n.absoluteBoundingBox;
      if (b.x + b.width > f.x + f.width + 0.5 || b.x < f.x - 0.5) { issues.push(`${c}: "${n.name}" sticks out`); break; }
    }
  }
  const box = n => ({x: n.x, y: n.y, w: n.width, h: n.height, name: n.name, id: n.id});
  const byId = id => kids.find(m => m.id === id);
  const pt = ep => {
    const n = byId(ep.endpointNodeId); if (!n) return null;
    if (ep.position) return {x: n.x + ep.position.x, y: n.y + ep.position.y};
    const m = ep.magnet;
    return {x: n.x + (m === 'LEFT' ? 0 : m === 'RIGHT' ? n.width : n.width / 2), y: n.y + (m === 'TOP' ? 0 : m === 'BOTTOM' ? n.height : n.height / 2)};
  };
  const segHits = (p, q, r) => {
    const x0 = r.x + 2, y0 = r.y + 2, x1 = r.x + r.w - 2, y1 = r.y + r.h - 2;
    let t0 = 0, t1 = 1; const dx = q.x - p.x, dy = q.y - p.y;
    for (const [pp, qq] of [[-dx, p.x - x0], [dx, x1 - p.x], [-dy, p.y - y0], [dy, y1 - p.y]]) {
      if (pp === 0) { if (qq < 0) return false; } else { const t = qq / pp; if (pp < 0) { if (t > t1) return false; if (t > t0) t0 = t; } else { if (t < t0) return false; if (t < t1) t1 = t; } }
    }
    return t0 < t1;
  };
  const obstacles = [...screens, ...labels, ...notes, ...lanes, ...heads].map(box);
  const pairs = [];
  for (const k of conns) {
    if (!k.name.startsWith('Arrow · ')) issues.push(`arrow name "${k.name}"`);
    if (!k.text || !k.text.characters.trim()) issues.push(`unlabelled arrow ${k.id}`);
    if (k.connectorLineType !== 'STRAIGHT') issues.push(`arrow ${k.name} not straight`);
    const a = k.connectorStart.endpointNodeId, b = k.connectorEnd.endpointNodeId;
    const p = pt(k.connectorStart), q = pt(k.connectorEnd);
    if (!p || !q) { issues.push(`arrow ${k.name} not attached to screens`); continue; }
    const ca = codeOf(byId(a)), cb = codeOf(byId(b)); pairs.push(ca + '>' + cb);
    for (const o of obstacles) if (o.id !== a && o.id !== b && segHits(p, q, o)) issues.push(`arrow ${ca}→${cb} crosses ${o.name}`);
  }
  for (let i = 0; i < obstacles.length; i++) for (let j = i + 1; j < obstacles.length; j++) {
    const A = obstacles[i], B = obstacles[j];
    if (A.x < B.x + B.w && B.x < A.x + A.w && A.y < B.y + B.h && B.y < A.y + A.h) issues.push(`overlap: ${A.name} × ${B.name}`);
  }
  for (const n of kids) if (n.type !== 'CONNECTOR' && (n.x < 0 || n.y < 0 || n.x + n.width > sec.width || n.y + n.height > sec.height)) issues.push(`outside section: ${n.name}`);
  report.push({section: sec.name, screens: screens.map(codeOf).join(' '), arrows: pairs.join(' '), issues});
}
return report;
```

Compare `screens` and `arrows` of the mobile and web sections with the brief's screen table and the
FigJam arrows: same codes, same transitions.
