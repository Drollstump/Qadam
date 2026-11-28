# Review — r6 "Review mistakes" (Math set, mistake 1 of 2)

## Verdict — PASS

There are no high or medium defects. Every id, variant value, style id, variable id and text-layer name matches the references exactly. The script would run. Every brief element is on screen, in the brief's order. I found three low-severity points. All three come from the skill having no "review mistakes" recipe.

Verified, with evidence:
- **A. Brief coverage**
  - Nested App bar: `variantInstance('147:3078', 'Type=Nested')`.
  - Mistake 1 of 2: `'Math · Mistake 1 of 2'`.
  - Pills show only 4 and 9, with 4 open: `[['4', 'Current'], ['9', 'Incorrect']]`.
  - Question text: verbatim.
  - Answers A −5 / B 2 / C 5 / D −2, with A chosen and B correct: `['A','−5','Incorrect'], ['B','2','Correct']`, and C/D `Disabled`.
  - Explanation title and text: verbatim.
  - Button: `setTextProp(primary, 'Label', 'Next mistake')`.
- **B. Skill rules**
  - Screen frame is built in the prescribed order and bound to W/H, with fill `surface/subtle`. It is placed at `maxRight + 200` (or 200 on an empty page), `y = 0`.
  - Content has padding `margin`/`space24`, gap `space24`, FILL × FILL, clips content, and scrolls vertically.
  - Action area matches the spec: top stroke 1 INSIDE, other sides 0, padding `margin`/`space16`/`homeInd`, gap `space8`.
  - There is no Tab bar (focus mode) and exactly one Primary.
  - Pills each sit in a 44 × 44 `Hit /` frame bound to `size/touch-min`, in a WRAP row with `space/4` on both axes.
  - Answer options are FILL, so the 640 default does not overflow.
  - The Card matches the Card rule: `surface/default`, `border/subtle` 1 px, all four corners bound to `radius/lg`, padding `space16`, gap `space12`.
  - Text styles are Caption, Mobile/Body/M and Mobile/Heading/H3, all mobile or shared. Colors are `text/primary` and `text/secondary`.
  - No Hover state, desktop style, archived component or missing icon is used.
- **C. Reference accuracy**
  - Components: 147:3078, 73:474, 68:195, 66:184.
  - Variant strings: `Type=Nested`, `State=Current|Incorrect|Correct|Disabled`, `Type=Primary, State=Default`.
  - Text layers: `Number`, `Letter text`, `Answer`.
  - TEXT props: `Title`, `Label`.
  - All 16 variable ids and the 3 style ids match tokens.md character for character, including the trailing comma.
- **D. Plugin API correctness**
  - Fonts are loaded with `'Semi Bold'`. `setCurrentPageAsync` is called.
  - `setBoundVariableForPaint` results are assigned to `fills` and `strokes`.
  - `layoutSizing*` is set only after `appendChild`. Hit frames are `resize`d before their width/height are bound.
  - TEXT prop keys are resolved via `k.split('#')[0] === propName && type === 'TEXT'`. Missing layers or props `throw`, and mixed fonts are handled.
  - There is no `figma.notify`. The script returns `{ screenId, createdNodeIds }`.
- **E. Visual soundness**
  - The width check passes: all wide items are FILL inside the 358 column.
  - The height estimate of 628 is within the 689 budget, and is still within it if the 24 bottom padding is added (652). The question text would likely fit on one line, so the real height is lower.
  - There is no duplicated title (the App bar Title is "Review mistakes" and there is no H1), and the order is correct.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text |
|---|---|---|---|---|---|
| 1 | low | B | `setTextProp(appBar, 'Title', 'Review mistakes')`, with "Math" pushed into the caption `'Math · Mistake 1 of 2'`. The SAT question recipe says "App bar Nested (Title = set name, e.g. "Math practice")". The brief names the screen "Review mistakes". The builder's choice is defensible, but it departs from the closest recipe. | SKILL GAP: no recipe for review or results screens, and the "screen name" vs "set name" rules conflict here. | Add a "Review mistakes (nested, focus mode)" recipe: "App bar Nested, Title = the screen name from the brief ("Review mistakes"); the set name goes into the Caption meta line ("Math · Mistake 1 of 2")." |
| 2 | low | B | `['4', 'Current']`. The recipe says both "open question → `Current` (also after check)" and "`Correct`/`Incorrect` pills are for review / results screens". Both rules apply to the open pill on a review screen, and the skill does not say which wins. The builder picked Current and reported the missing combined state, which is reasonable. | SKILL GAP: the precedence between these two rules is unstated. | In the Question recipe, add: "On review screens the open pill is `Current` (Current wins over Correct/Incorrect; no combined state — report it); the other pills show `Correct`/`Incorrect`." |
| 3 | low | B | `Card / Explanation` with an H3 "Explanation" title and Body/M text, placed directly in Content. The recipe's only post-check pattern is "Feedback after check: Alert (Tone=Success/Error, FILL) as the last child of `Section / Question`". The skill does not say whether an explanation block should be an Alert or a Card. The Card follows the Card rule and the text rules, so this is acceptable. | SKILL GAP: the skill has no pattern for an explanation or solution block. | In the Catalog, add a row: "Answer explanation / solution → `Card / Explanation` (H3 title from the brief + `Mobile/Body/M` text), after `Section / Question`; Alert is only for a short Correct/Incorrect status line." |

## Skill improvement suggestions

1. **SKILL.md → Screen recipes:** add a "Review mistakes (nested, focus mode)" recipe:
   - App bar Nested, with Title = screen name.
   - `Section / Progress`, holding a Caption "<Set> · Mistake N of M" and `Question pills` showing only the reviewed questions. The open pill is `Current` and the rest are `Incorrect`.
   - `Section / Question`, holding the question text and `Answers`. The chosen answer is `Incorrect`, the right one `Correct`, and the rest `Disabled`.
   - `Card / Explanation`, with an H3 title and `Mobile/Body/M` text.
   - Action area with Primary "Next mistake" (or "Back to results" on the last one).
   - No Tab bar.
2. **SKILL.md → SAT question recipe, "Pill states" sentence:** state the precedence explicitly: "`Current` wins over `Correct`/`Incorrect` for the open question on review screens; report the missing combined state."
3. **SKILL.md → Text, first bullet:** resolve the conflict between "App bar Title = screen title" and the question recipe's "Title = set name". Add: "Use the set name only on the question-taking screen; on any other nested quiz screen (review, results) use the screen name from the brief and move the set name into the meta Caption."
4. **SKILL.md → Catalog:** add the "Answer explanation" row (see defect 3) so builders do not have to choose between Alert and Card.
5. **SKILL.md → Mobile screen anatomy, height budget:** add one line: "Show the estimate as top padding + sections + gaps. A 2-line worst case for question text is fine; do not add the bottom padding." This keeps estimates consistent across builders.
