# Review — Forgot password / Link sent (mobile)

## Verdict — PASS

There are no high or medium defects. I found two low (polish) issues.

### Verification summary
- **A. Brief coverage.** Everything the brief asks for is on screen:
  - Back step: App bar `Type=Nested`, Title "Forgot password" (lines 156–159).
  - Instruction sentence, quoted exactly (line 178).
  - Email field filled with `aigerim@mail.kz` (`Type=Text, State=Filled`, lines 185–190).
  - Success message split per the catalog row, Title "Reset link sent" and Message "Check your inbox." (lines 194–199).
  - Primary "Open email app" (219–223).
  - Low-emphasis `Type=Text` "Resend link" (225–229).

  "Missing in system: none" is correct.
- **B. Skill rules.**
  - Pre-login screen with a back step: Nested App bar, no Logo. The brief gives only an instruction sentence, so there is no H1, and the sentence uses `Mobile/Body/M` in `text/secondary` at the top of Content. This matches anatomy item 1 word for word.
  - Bottom: Action area only, with no Tab bar. It has one Primary plus one `Text` button.
  - Content: FILL×FILL, margin padding, top and bottom `space/24`, gap `space/24`, clips content, vertical overflow.
  - Action area: matches the spec exactly (lines 202–217).
  - Input `Helper text` is hidden, as required by the Text rule.
  - No hover states, no desktop styles, no raw values. The only raw values are 0 paddings and gaps, which are allowed.
  - The intro text is styled and its fill is bound.
- **C. Reference accuracy.** All of these were checked against keys.md and tokens.md and match exactly:
  - Component ids: 147:3078, 66:184, 67:243, 74:762.
  - Variable ids: 137:2907, 137:2906, 137:2894, 137:2931, 147:2974, 147:2975, 147:2976, 149:2892, 63:45, 63:47, 63:48.
  - Style id: `S:bd5157…313,`.
  - Variant strings: `Type=Nested`, `Type=Text, State=Filled`, `Tone=Success`, `Type=Primary, State=Default`, `Type=Text, State=Default`.
  - TEXT props: `Title` on the App bar, `Label` on the Button.
  - Text layers: `Label`, `Value`, `Helper text` on the Input; `Title`, `Message` on the Alert.
- **D. Plugin API.** The script would run:
  - Inter fonts load with the exact style strings, including "Semi Bold" (67–69).
  - `setCurrentPageAsync` is called (74).
  - Paints are built from the `setBoundVariableForPaint` return value (84).
  - `layoutSizing*` is set only after `appendChild` throughout.
  - `*AxisSizingMode` is used only on the screen frame, before `resize`.
  - TEXT prop keys are resolved by name before `#` and `type === 'TEXT'`.
  - Mixed fonts are handled.
  - Missing nodes `throw`.
  - No `figma.notify`. Ids are returned. The frame is placed at x ≥ 200, so not at (0,0).
- **E. Visual.**
  - The wide components (Input 480, Alert 560) are set to FILL, so they fit the 358 column.
  - Content is about 300 px against a budget of about 633, so nothing falls below the fold.
  - The order follows the brief.
  - There is no duplicated title: the App bar Title is the only heading.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | B/E | `content.appendChild(intro)` … `content.appendChild(input)` … `content.appendChild(alert)` — the intro sentence, Input and Alert all sit directly in Content, so all gaps are `space/24`. The intro and the field it describes arguably form one section (`Section / Form`, gap `space/16`). | SKILL GAP | The anatomy says to group each section in a `Section /` frame, and that a single child "may sit directly in Content", but it does not say whether an instruction sentence plus its field count as one section. Add to SKILL.md anatomy item 2: "On pre-login form screens, the instruction sentence, the fields and an Alert about them may sit directly in Content (gap `space/24`); use `Form` (gap `space/16`) only for two or more fields." |
| 2 | low | E | Plan: "Input ≈ 70–94 (helper hidden)". The real height after hiding `Helper text` is not given in the references, so the estimate is a range. | SKILL GAP | keys.md, Input row: add "≈ 70 tall with `Helper text` hidden (Label 24 + gap + field 62 − …)", giving the measured value. |

## Skill improvement suggestions

1. SKILL.md, anatomy item 2 (Content): add the sentence from defect 1, so builders know whether an intro sentence plus a single Input should go in a `Section /` frame or directly in Content.
2. keys.md, Input row: give the measured instance height with `Helper text` hidden (and with `Label` hidden for Search), so height estimates are exact.
3. SKILL.md, Screen recipes: add a **Forgot password (pre-login, back step)** recipe:
   - App bar Nested, Title "Forgot password".
   - Intro `Mobile/Body/M` in `text/secondary`.
   - Input `Type=Text`: `Default` before sending, `Filled` after.
   - After sending: Alert `Tone=Success` (Title = first clause, Message = rest) as the last child of Content.
   - Action area: Primary ("Send reset link", or after sending "Open email app") + Button `Type=Text` ("Resend link").
4. SKILL.md, Text section: state explicitly that an Input after a successful submit stays `State=Filled` (not `Disabled`) unless the brief says otherwise. This removes an obvious point of hesitation on "sent" states.
