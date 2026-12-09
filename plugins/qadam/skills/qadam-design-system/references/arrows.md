# Arrows in a flow section

## Rules
- Every transition on the FigJam flowchart is one arrow. User action →
  label in the user's words ("clicked Check answer"). System transition
  (loading, timer, error) → no label.
- Same row: from a screen's right edge (after its notes) to the next
  screen's left edge. Next lane: from the bottom of the screen down to
  the top of the next one. Branch: a straight diagonal into the next column.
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
Magnets: same row RIGHT → LEFT; next lane BOTTOM → TOP; branch RIGHT → LEFT.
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
}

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
