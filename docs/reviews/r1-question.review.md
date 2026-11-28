# Review — Mobile / Practice / Question / Answer selected

Reviewed against: qadam-design-system SKILL.md v1.0.0 + references/keys.md, tokens.md, icons.md, changelog.md.
Candidate: /home/claude/tests/r1/question.md. Reviewed by reading only; no Figma tools were called.

## Verdict — FAIL

The script is close to correct. Every id, variant value, layer name and style id matches the references, and the Plugin API usage would run. It fails for these reasons:
- One hard rule is broken: Question pills are 40 × 40, below the 44 tap-target minimum.
- Three medium defects remain: the raw padding value 34, the hand-made layout wrappers, and the pill row. In the static mockup the pill row cuts off pill 8 and hides pills 9–10.

Most of these come from gaps or conflicts in the skill itself, not from the builder ignoring a rule.

### What was verified as correct (no defect)
- **A. Brief coverage:** the following elements are all present.
  - The frame name and the Nested App bar titled "Math practice", which covers the Math set.
  - "Question 7 of 10" (`styledText('Question counter', 'Question 7 of 10', STYLE.caption, …)`).
  - The timer "12:40 left".
  - Pills 1–10: 1–6 Answered, 4 Flagged, 7 Current, 8–10 Default (the `pillState` function).
  - The exact question text.
  - Answer options A 3 / B 5 / C 7 / D 15, with B `Selected` and the rest `Default`. That is the correct pre-check state per the catalog ("Default; after answer Selected → Correct / Incorrect").
  - The "Check answer" Primary button.
  - The settings gear is correctly listed as missing (`_Icon / settings` is archived) and its slot is left out, as icons.md prescribes ("otherwise leave the slot out and report it").
- **B. Anatomy:**
  - Frame 390 × 844 with width and height bound to `layout/mobile-*`, fill `surface/subtle`, `clipsContent`, vertical auto-layout, padding 0, gap 0.
  - App bar Nested comes first. Content is FILL × FILL with margin 16 and top and bottom `space/24`.
  - An Action area is used with no Tab bar (focus mode). There is exactly one Primary button and no Hover, Top bar or Back link.
  - Only `Caption`, `Label/M` and `Mobile/Body/M` are used. The question text uses `Mobile/Body/M` with FILL + HEIGHT.
- **C. References:**
  - Component ids: App bar 147:3078 (`Type=Nested`, TEXT prop `Title`), Button 66:184 (`Type=Primary, State=Default`, `Label`), Question pill 73:474 (`State=Answered/Flagged/Current/Default`, layer `Number`), Answer option 68:195 (`State=Default/Selected`, layers `Letter text`, `Answer`), Icon / clock 65:130 (VECTOR `stroke`).
  - All 14 variable ids and all 3 text style ids match tokens.md exactly.
  - Scopes are respected: text/* on text fills, surface/* on frame fills, border/subtle and icon/muted on strokes.
- **D. Plugin API:**
  - Fonts are loaded with the exact string `'Semi Bold'`, and `setCurrentPageAsync(page)` is used.
  - The result of `setBoundVariableForPaint` is reassigned into `fills` and `strokes`.
  - FILL and HUG are always set after `appendChild` into an auto-layout parent. `primaryAxisSizingMode` is used only on the screen frame (correct API), and `layoutSizing*` is used on children.
  - TEXT props are resolved by `k.split('#')[0] === propName && type === 'TEXT'`, which correctly skips Button's BOOLEAN and INSTANCE_SWAP props.
  - Instance text fonts are loaded before `characters` is set. There is no `figma.notify`. Ids are returned, and the frame is placed at `x = maxRight + 200`, not at 0,0.
- **E. Vertical fit:** Content needs about 492 px of the 690 px available between the App bar (56) and the Action area (98), so nothing overlaps vertically. There is no duplicated title.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | high | B | Hard rule 8 says "Tap targets ≥ 44 × 44". Every pill is a 40 × 40 `Question pill` instance: `(await getVariant('73:474', …)).createInstance()`. The plan admits it: "Question pills are 40 × 40 per the system component". | SKILL GAP: keys.md says the Question pill is 40×40 with "Horizontal scroll row, gap 8", which conflicts directly with hard rule 8. Neither text says which one wins. | In keys.md, Question pill row → Mobile column: "Tap target: wrap each pill in a 44 × 44 frame (`size/touch-min`, centered, no fill), or set the instance `minWidth`/`minHeight` bound to `size/touch-min`". Or, if 40 is accepted for pills, add to hard rule 8: "Exception: Question pill (40 × 40) in its row with gap `space/8`." |
| 2 | medium | B | `actionArea.paddingBottom = 34; // home indicator — value prescribed by the skill`. This is a raw padding, against hard rule 3 ("every padding/gap to `space/*`"). | SKILL GAP: the anatomy prescribes "**34** bottom (home indicator)" but there is no 34 token (tokens.md has only `size/tab-bar` 90 "incl. 34 home indicator"). The skill contradicts itself. | Add a Size variable `layout/home-indicator` = 34 to tokens.md and the file, and change the anatomy to "`layout/home-indicator` (34) bottom". Or add to hard rule 3: "Only exception: Action area bottom padding 34 (raw)". |
| 3 | medium | B / E | The pill row's natural width is 10×40 + 9×8 = 472 px. It is clipped inside a 358 px FILL frame (`pillsRow.clipsContent = true`). In the static mockup pills 1–7 are visible, pill 8 is cut at about 22 px, and pills 9–10 are not visible at all. The brief asks to show "a row of question numbers 1–10". | SKILL GAP: keys.md says only "Horizontal scroll row, gap 8". It does not say how a 10-pill set should look in a static 358 px mock, or whether a cut-off pill is acceptable. | In keys.md / the catalog: "Question pill row: up to 7 pills fit in 358 (7×40 + 6×8 = 328). For 8–10 questions use `layoutWrap = 'WRAP'` with `counterAxisSpacing` bound to `space/8` (two rows), or keep a single scroll row but end it on a whole pill (no half-cut pill) and keep the Current pill visible." |
| 4 | medium | B | Hand-made frames `Progress`, `Meta row`, `Timer`, `Question pills` and `Answers` (`figma.createFrame()` ×5 besides Content and Action area). The Card rule says the `Card /` frame "is the only hand-made container allowed". The self-check says "Every element is a system instance or a `Card /` frame / styled text". | SKILL GAP: the anatomy and catalog require different gaps (Content gap 16/24 vs. answers gap `space/12` and pills gap `space/8`). That cannot be done without fill-less layout wrappers, yet the skill forbids them literally. | In "Cards and grouping", add: "Fill-less, stroke-less, radius-less layout frames (auto-layout, padding 0, gap bound to `space/*`) are allowed to group rows such as Answers, Question pills or a meta row; they are not visual containers. Name them by content (`Answers`, `Question pills`)." |
| 5 | low | B | The Timer is composed as `Icon / clock` + text "12:40 left" in a frame. "When the system has no component" says "Do not assemble a look-alike from frames". | SKILL GAP: it is unclear whether an inline icon + styled-text meta line counts as a "look-alike". The builder reported it as missing, which is reasonable. | Add to "When the system has no component": "An inline meta line (one `Icon /` instance + one styled text, no fill/stroke/shapes) is not a look-alike and is allowed, e.g. timer, duration, streak count; still list the missing component." |
| 6 | low | B | `styledText('Time left', '12:40 left', STYLE.labelM, vars.textPrimary)`. Label/M is "labels of controls", while the Text section says "meta, hints `Caption`". The timer is a meta value, not a control label. It also makes the meta row mix 14 px (counter) and 16 px (timer) text. | BUILDER ERROR (the Text section maps meta to Caption) | — |
| 7 | low | B | Content gap `space/24` is used between the question text and its Answers. The anatomy says "gap `space/16` between related items and `space/24` between sections". A question and its answers are arguably one related group. | SKILL GAP: "related items" and "sections" are not defined for the quiz layout. | In the catalog row "SAT answer A–D", add: "Question text and the Answers stack are one group: gap `space/16` between them (wrap both in a layout frame); `space/24` from the progress block." |
| 8 | low | B | Layout wrappers set raw zeros: `progress.paddingLeft = 0; …`, and so on. Hard rule 3 says "every padding/gap to `space/*`" and there is no `space/0`. | SKILL GAP | Add to hard rule 3: "Zero padding/gap may stay as raw 0 (no `space/0` token)." |
| 9 | low | B | The self-check ticks `[x] Tap targets ≥ 44` while noting the pills are 40 × 40. A failing item is marked as passed. | BUILDER ERROR: the self-check should be left unchecked and the violation reported under "missing in system" / conflicts. | — |

## Skill improvement suggestions

1. **keys.md, Question pill row, Mobile column:** replace "Horizontal scroll row, gap 8" with "Row gap `space/8`. Each pill must meet 44 × 44: wrap it in a 44 × 44 fill-less frame bound to `size/touch-min`, or bind the instance's `minWidth`/`minHeight` to `size/touch-min`. ≤ 7 pills fit in 358 px; for 8–10 use `layoutWrap = 'WRAP'` with `counterAxisSpacing` = `space/8`; never leave a half-cut pill in a mock." This resolves defects 1 and 3.
2. **tokens.md, Size table:** add `layout/home-indicator` = 34 (and create the variable in the file). In SKILL.md, Mobile screen anatomy → Action area, change "**34** bottom" to "`layout/home-indicator` (34) bottom". Until the variable exists, add to hard rule 3: "Sole raw exception: Action area bottom 34." This resolves defect 2.
3. **SKILL.md, "Cards and grouping":** add "Fill-less layout frames (no fill, no stroke, no radius, auto-layout, gap bound to `space/*`) may group rows such as `Answers`, `Question pills` or a meta row; they are layout, not containers, and are allowed alongside `Content`, `Action area` and `Card /` frames." Also update the self-check line to "…a system instance, a `Card /` frame, a fill-less layout frame, or styled text". This resolves defect 4.
4. **SKILL.md, "When the system has no component":** add "Composing a meta line from one `Icon /` instance + one `Caption` text in a fill-less row (e.g. timer '12:40', duration) is allowed and is not a look-alike; still list the missing component." This resolves defects 5 and 6.
5. **SKILL.md, Text section:** add "Timer, counters and other meta values: `Caption`, `text/secondary` (icon `icon/muted`)." This prevents defect 6.
6. **SKILL.md, Catalog:** add a "Question screen layout" row: "Content order: progress block (counter + timer row, then Question pill row; gap `space/12`) → `space/24` → question group (question text `Mobile/Body/M` + Answers stack, gap `space/16`) → Action area with Primary 'Check answer' (after check: 'Next')." This resolves defect 7.
7. **SKILL.md, hard rule 3:** add "Raw 0 for padding/gap is allowed (no `space/0` token)." This resolves defect 8.
8. **SKILL.md, hard rule 8 and the self-check:** add "If a system component itself is smaller than 44 (e.g. Question pill 40), do not tick the box — report it as a system conflict." This resolves defect 9.
9. **keys.md, Question pill:** add "No combined Answered+Flagged state — use `Flagged` and report it", so builders handle this consistently. It also signals that the variant is a candidate for the system (e.g. Boolean `Flagged` on top of `State`).
10. **keys.md, App bar (mobile):** state whether Type=Nested has a trailing-action slot (instance swap / Boolean). Its absence forced the gear to be dropped. If there is none, say so explicitly and list "settings / font-size control" as a known gap next to the archived icons.
