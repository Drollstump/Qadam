# Review — Forgot password / Link sent (mobile)

## Verdict

FAIL

One medium defect: the screen has no `Mobile/Heading/H1`, but the anatomy rule written for this exact screen type ("pre-login with a back step … forgot password") asks for one. Everything else checks out. Every id, variant value, layer name and variable in the script matches the references, and the script would run as written.

### Checks that passed (evidence)
- **C, ids:** components `147:3078`, `67:243`, `74:762` and `66:184` match keys.md. Variables `137:2907`, `137:2906`, `137:2931`, `137:2893`, `147:2974`, `147:2975`, `147:2976`, `149:2892`, `63:45`, `63:47` and `63:48` match tokens.md. Style `S:bd515783183ed1d5e048d12631fbe0e0c5e81313,` is Mobile/Body/M.
- **C, variant names:** `'Type=Nested'`, `'Type=Text, State=Filled'`, `'Tone=Success'`, `'Type=Primary, State=Default'` and `'Type=Text, State=Default'` all exist with the correct case.
- **C, text names:** the App bar `Title` TEXT prop and the Button `Label` prop are set through `setTextProp` using the name#id lookup. The Input layers `Label`, `Value` and `Helper text`, and the Alert layers `Title` and `Message`, are set as text layers. All of these match keys.md.
- **D, Plugin API:**
  - Fonts are loaded with `'Semi Bold'`, and `setCurrentPageAsync(page)` is called.
  - `paint()` returns the result of `setBoundVariableForPaint`, and that result is assigned.
  - Every `layoutSizing*` is set after `appendChild`. `*AxisSizingMode` is used only on frames before they are appended.
  - Failures throw. There is no `figma.notify`. The script returns `{ screenId, createdNodeIds }`.
  - The frame goes at `maxRight + 200`, `y = 0`, or at `200` on an empty page.
- **B, anatomy and rules:**
  - The screen frame code follows the documented order. The App bar is Nested for a pre-login screen with a back step, and there is no Logo.
  - Content has FILL/FILL, `layout/mobile-margin` and `space/24` padding, a gap of `space/24`, and vertical overflow.
  - The Action area spec is exact: top stroke 1 INSIDE, padding `space/16` and `layout/home-indicator`, gap `space/8`. It holds one Primary and one `Type=Text`, with no Tab bar.
  - Input and Alert are FILL. The paragraph is FILL with HEIGHT auto-resize. Input Helper text is hidden because the brief gives none.
  - The Alert follows the full-sentence rule: the text is in `Message`, with a short `Title`.
- **A, brief coverage:** every element is present and in the brief's order: back via the Nested App bar, the instruction text, the email filled with `aigerim@mail.kz`, the success message, "Open email app" as Primary, and "Resend link" as low emphasis.
- **E, layout:** the Action area is 16+48+8+48+34 = 154, so the space left is 844 − 56 − 154 = 634. That matches the stated 633 budget. Content is about 260–310, so it fits above the fold, and nothing is wider than 358.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | medium | B | SKILL.md anatomy, Top: "Pre-login screens **with** a back step (onboarding step 2+, forgot password): App bar `Type=Nested` … the question/prompt is the single `Mobile/Heading/H1` in Content, left-aligned". The candidate instead writes `await intro.setTextStyleIdAsync(STYLE_BODY_M);` and in the plan says "set as a `Mobile/Body/M` paragraph and not as an H1". As a result the screen has no H1. | SKILL GAP (ambiguous). The rule names forgot password, but it never says what the "prompt" is when the brief gives only a full instruction sentence and no short heading. It also clashes with "paragraphs … `Mobile/Body/M`" and with rule 11 ("do not invent"). The builder's reading is reasonable, but it does not follow the anatomy literally. | Replace the clause with this: "…the question/prompt is the single `Mobile/Heading/H1` in Content, left-aligned. If the brief gives only an instruction sentence (more than about 8 words, or ending in a period) and no short prompt, set it as `Mobile/Body/M` `text/primary` (FILL + HEIGHT) and use no H1. Do not invent a heading, and do not repeat the App bar Title." |
| 2 | low | B/A | `await setTextLayer(alert, 'Title', 'Done');`. "Done" is a made-up label. The brief's own words could give a closer one ("Link sent"). | SKILL GAP. Rule 11 says only "a 1–3-word label taken from the brief's meaning", with the examples "Note" and "Not quite". It does not say to prefer the brief's own words. | Add to rule 11: "Prefer words that are in the brief (e.g. 'Link sent' for 'Reset link sent. Check your inbox.') over generic labels such as 'Done'." |
| 3 | low | B | The plan says "Toast is only for short-lived confirmations". The catalog has both "Short confirmation → Toast" and "Inline message → Alert", and the brief's "Reset link sent" reads as a short confirmation. Alert is the better choice for a persistent "link sent" state, but the skill does not say so. | SKILL GAP (catalog ambiguity). The builder's choice is fine. | Add to the catalog's Toast row: "Use Toast only for a transient overlay after an action on a screen that otherwise stays the same. A screen *state* the brief asks to show (e.g. 'State: link sent') uses an inline Alert in Content." |

## Skill improvement suggestions

1. **SKILL.md › Mobile screen anatomy › Top, "Pre-login screens with a back step":** add the rule for full-sentence instructions from defect 1. Without it, builders must choose between the anatomy (H1) and the Text section (Body/M paragraphs).
2. **SKILL.md › Screen recipes:** add a recipe. "**Forgot password (pre-login, back step):** App bar Nested (Title 'Forgot password') → `Section / Reset` (gap `space/16`): instruction text (H1 if short; `Mobile/Body/M` if it is a sentence) → Input `Type=Text` (Label 'Email', `Filled` after submit, helper hidden unless given) → Alert `Tone=Success` for the sent state (full sentence in `Message`) → Action area: Primary (e.g. 'Send reset link' / 'Open email app') + Button `Type=Text` ('Resend link')."
3. **SKILL.md › Hard rule 11:** when making the Alert `Title` label, prefer words taken from the brief over generic words (defect 2).
4. **SKILL.md › Catalog, Toast row:** separate a transient Toast from a screen state the brief asks for, which should be an Alert (defect 3).
5. **keys.md › Alert row:** say whether `Message` is FILL + HEIGHT inside the instance. Then builders can tell whether a long message wraps or gets cut off at 358, and can estimate height when the message is more than one line.
6. **keys.md › Input row:** give the Input's height when Helper text is hidden. Builders currently guess "≈ 70–94".
