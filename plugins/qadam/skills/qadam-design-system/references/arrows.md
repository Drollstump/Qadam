# Arrows in a flow section

## Rules
- Every transition on the FigJam flowchart is one arrow, and **every arrow is
  labelled** with the same text as on FigJam: the user's action in their words,
  past tense ("tapped Check answer"). A path through a diamond (screen → check →
  screen) is one arrow from screen to screen labelled with the user's action;
  the check's answer goes into the target screen's note.
- Same row: from a screen's right edge, at its middle (notes sit at the top of the column beside the screen, so the line passes under them) to the next
  screen's left edge. Next lane (lesson rule): an arrow down from the bottom of the last
  screen to the top of the first screen of the next lane, both ends near the screens' right
  edge so it passes the lane title and label (snippet C). If a branch row is in the way, a
  diagonal RIGHT → LEFT. Branch: a straight diagonal into the next column.
- Straight line, weight 4, arrowhead only at the end, color accent/default.
  Label: text style Label/M, color accent/default, above the middle of the line.
- Never across screens, labels or notes. A diagonal crosses something:
  move the screens first.
- Layer names: "Arrow · <label>" and "Arrow label · <label>".
- No back arrows (loops): describe the loop in the screen's note.

## Source arrow
A script can't create a connector in a design file and can't paste across
files. Ask the person to copy one arrow from the FigJam flowchart (Ctrl+C) and
paste it on the flow page (Ctrl+V). Clone it for every transition (snippet A),
then delete the pasted original. Only if no connector can be pasted, fall back
to vector arrows (snippet B).
Magnets: same row RIGHT → LEFT; next lane down (snippet C) or, if blocked, RIGHT → LEFT; branch RIGHT → LEFT.
The pasted connector can stay on page Practice flow (`2009:663`): `clone()` it and
`appendChild` the clone to a section on another page — tested on page Flows.
Labels and notes are cloned the same way from `206:4384` (Label · A1) and `206:4387` (Note · A1).
If a diagonal would cross a screen or note, shift the next lane one more
column right (done for lane C in "Practice — flows").

```js
// A) clone a connector already pasted from FigJam
let src = null;
for (const p of figma.root.children) {
  await p.loadAsync();
  src = p.findAllWithCriteria({ types: ['CONNECTOR'] })[0];
  if (src) break;
}
if (src) {
  const a = src.clone(); section.appendChild(a);
  a.connectorStart = { endpointNodeId: from.id, magnet: 'RIGHT' };
  a.connectorEnd   = { endpointNodeId: to.id,   magnet: 'LEFT' };
  a.connectorLineType = 'STRAIGHT';
  a.connectorEndStrokeCap = 'ARROW_LINES';
  a.strokeWeight = 4;
  // label: the connector's own text, same words as on FigJam
  if (a.text) { await figma.loadFontAsync(a.text.fontName); a.text.characters = label; }
  a.name = 'Arrow · ' + label;
}

// C) next lane, arrow down near the right edge (positions are relative to each screen)
a.connectorStart = { endpointNodeId: from.id, position: { x: from.width - 24, y: from.height } };
a.connectorEnd   = { endpointNodeId: to.id,   position: { x: to.width - 24,   y: 0 } };
// works when `to` sits under `from` (same column): the line is vertical

// B) vector arrow (fallback)
function arrow(section, x1, y1, x2, y2, paint) {
  const minx = Math.min(x1, x2), miny = Math.min(y1, y2);
  const v = figma.createVector(); section.appendChild(v);
  v.vectorNetwork = {
    vertices: [{ x: x1 - minx, y: y1 - miny },
               { x: x2 - minx, y: y2 - miny, strokeCap: 'ARROW_LINES' }],
    segments: [{ start: 0, end: 1 }], regions: []
  };
  v.strokes = [paint]; v.strokeWeight = 4; v.x = minx; v.y = miny;
  return v;
}
```
Deleting a screen also deletes connectors attached to it: reattach (connectorStart / connectorEnd) first, then delete. Vector arrows don't follow screens: redraw them after any re-layout.
