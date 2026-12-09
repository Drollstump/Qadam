---
name: qadam-design-system
description: "v1.4.0 — Building mobile screens for Qadam (SAT preparation app) in Figma on the Qadam design system: component catalog with ids/keys, Theme color roles, spacing/radius/size tokens, mobile text styles, App bar and Tab bar, screen recipes (sign-in, dashboard, quiz question, settings, plans), layout and consistency rules. Use when building or reviewing any Qadam / SAT preparation screen, form, list, modal, quiz/question or onboarding layout in Figma — especially mobile (390 × 844) — or when choosing a Qadam component, color, size or token. Also lays out a feature as a flow section (lanes, screen codes, «When:» labels, notes, arrows cloned from the FigJam flowchart) from features/<feature>/brief.md. Мобильные экраны Qadam, SAT, дизайн-система, Figma, flow, секция, сценарий по брифу."
---

# Qadam design system — building mobile screens

Source file: **SAT preparation (Copy)**, fileKey `bBLsPYQ6Uo7IGUbWL72BNW` (library published).
Pages: Cover · Read me — Colors · Typography · Spacing & Radius · Icons — Button · Input · Selection ·
Content · Navigation · Feedback · Mobile parts — Design (desktop) · Mobile (`2004:5050`) · Practice flow ·
UX Research — Archive. In this file create instances from node ids (references/keys.md);
in other files import by key.

| Reference | What's inside | Open when |
|---|---|---|
| references/keys.md | every component: id, key, size, variants, text layers, mobile usage, quirks | choosing / inserting a component |
| references/tokens.md | Theme color roles, spacing, radius, size, text & effect styles with ids | coloring, spacing, typing |
| references/icons.md | icon ids and usage, missing icons | you need an icon |
| references/arrows.md | flow arrows: rules and connector-cloning code | laying out a flow section |
| references/changelog.md | version history | updating the skill |

Read keys.md and tokens.md before writing any build script. Never guess an id or a variant value —
copy it from the reference. Variant values are case-sensitive (`Primary`, not `primary`).

## Hard rules

1. **System components first.** Anything the system has (button, input, chip, alert, app bar, tab bar…)
   is an instance of the system component. Never rebuild it from frames, rectangles or text.
2. **Never detach instances.** If a needed state/variant does not exist, use the closest existing variant
   and list the gap under "Missing in system". Hiding a layer inside an instance (`node.visible = false`)
   and editing its text are overrides, not detaching — they are allowed.
3. **No raw values.** Every fill/stroke is bound to a **Theme** variable; every padding/gap to `space/*`,
   `layout/mobile-margin` or `layout/home-indicator`; every corner radius to `radius/*`; every text node
   uses a text style. Never hex codes, never **Primitives** (`neutral/…`, `primary/…`).
   *Only exception:* a padding or gap of **0** stays raw (there is no `space/0`).
4. **Mobile text styles on mobile.** Headings/body use `Mobile/Display`, `Mobile/Heading/H1–H3`,
   `Mobile/Body/M`. Shared on both platforms: `Body/S`, `Label/M`, `Caption`.
   Desktop styles (`Display`, `Heading/H1–H3`, `Body/M`) are forbidden on mobile.
5. **No hover on mobile.** Never `State=Hover` (Button, Chip, Tab, Answer option).
6. **Desktop-only components never appear on mobile:** `Top bar` → App bar + Tab bar;
   `Back link` → `App bar (mobile)` Type=Nested.
7. **Nothing wider than the content column (358 px = 390 − 2 × 16).** Components wider by default
   (Input 480, Dropdown 360, Answer option 640, Task row 560, Alert 560, Plan card 400, Empty state 480,
   Stepper 480, Progress bar 320 → also FILL) are appended to an auto-layout parent and set
   `layoutSizingHorizontal = 'FILL'`. No element may be cut off at the right edge in the mock.
   Modal is never FILL inside Content — it lives in the Overlay frame (see Dialogs).
8. **Tap targets ≥ 44 × 44** (`size/touch-min`).
   - Full-width controls shorter than 44 (Switch, Checkbox, Radio — 28 tall) each go in a transparent
     `Row / <label>` (horizontal, FILL width, HUG height, `minHeight` bound to `size/touch-min`,
     `counterAxisAlignItems = 'CENTER'`).
   - Fixed-size small controls (Question pill 40, icon-only buttons) go in a 44 × 44 `Hit / <name>` frame.
   - Chips (42 tall) in a wrap row: give the `Row /` holding them `minHeight` = `size/touch-min` per line
     (or `counterAxisSpacing` ≥ `space/4`) — no per-chip wrapper needed; 42 + spacing counts as meeting 44.
   - If you cannot meet 44, leave the self-check box unticked and report it.
9. **One control height per row.** Buttons 48 (`size/button`), field boxes 62 (`size/field`).
   Never put a Button and an Input side by side — stack them.
10. **Archived components (`_` prefix) and missing icons are not used.** Missing icons: settings, plus,
    flag, eye-off, apple, globe, rotate-ccw. Report them; do not draw them; leave their slot out.
11. **Do not invent product facts.** Short structural labels derived from the brief's own words
    (section titles like "Practice sets", a "Difficulty" caption) are allowed — they are not facts.
    Keep the brief's order of elements unless the anatomy dictates otherwise (filters/search go above the
    list they filter — that is the one standard reordering). Use only text from the brief. One-line brief text → Alert: a short
    heading-like line goes to `Title` and `Message` is hidden (Alert becomes 58 tall); a full sentence goes
    to `Message` and `Title` gets a 1–3-word label taken from the brief's meaning ("Note", "Not quite").
    Empty state: `Title` from the brief, hide `Description` if not given. Never add new rules, numbers
    or promises. Copy that is built into a component (Plan card feature lists) is product copy owned by
    the system — keep it unless the brief gives other features.

## Allowed hand-made frames

Only these frames may be created by hand; everything visible inside them is a system instance or styled text:

| Frame | Purpose | Spec |
|---|---|---|
| Screen | the 390 × 844 frame | see anatomy |
| `Content`, `Action area` | screen regions | see anatomy |
| `Section / <name>`, `Row / <name>`, `Answers`, `Question pills`, `Form` … | **transparent layout frames** for grouping and alignment | auto-layout, no fill, no stroke, no radius, no effects, padding 0 (or `space/*`), gap bound to `space/*`; may bind `minHeight` to `size/touch-min` |
| `Hit / <name>` | 44 × 44 tap area around a small control | transparent, FIXED 44 × 44 bound to `size/touch-min`, centered child |
| `Card / <name>` | visible grouping container | vertical auto-layout, FILL width, fill `surface/default`, 1 px stroke `border/subtle`, radius `radius/lg`, padding `space/16`, gap `space/12` |
| `Overlay` + `Scrim` | transparent centering frame + dimming rectangle (node opacity 0.6) | see Dialogs |

A line made of one `Icon /` instance + one styled text in a transparent row (timer, duration, streak count)
is allowed — it is not a look-alike component.

## Mobile screen anatomy

**Screen frame** — create in exactly this order:
```js
const screen = figma.createFrame();
screen.name = 'Mobile / <Section> / <Screen> / <State>';
screen.layoutMode = 'VERTICAL';
screen.primaryAxisSizingMode = 'FIXED'; screen.counterAxisSizingMode = 'FIXED';
screen.resize(390, 844);
screen.setBoundVariable('width', W); screen.setBoundVariable('height', H); // layout/mobile-width / -height
screen.fills = [paint(surfaceSubtle)]; screen.clipsContent = true;
screen.itemSpacing = 0; // padding 0 on all sides
```
Place it to the right of everything on page **Design**: `x = max(child.x + child.width) + 200`, `y = 0`
(page empty → `x = 200, y = 0`). Never at (0,0), never overlapping another frame.

Children, top → bottom:

1. **Top**
   - Logged-in root screens (Home, Practice, Plans, Profile): **App bar (mobile) `Type=Root`**.
   - Any screen opened from another (question, results, settings, plan details, forms):
     **App bar (mobile) `Type=Nested`**, set its **Title** property to the screen name.
     The Nested App bar has **no trailing action slot**; a requested right-side action is a system gap — report it.
   - Pre-login screens (sign-in, sign-up, forgot password, onboarding) **without** a back step: no App bar;
     `Logo / Qadam` centered at the top of Content, H1 centered under it.
   - Pre-login screens **with** a back step (onboarding step 2+, forgot password): App bar `Type=Nested`
     **instead of** the Logo (no Logo in Content). Title = short step label from the brief, or
     "Step N of M" (or the screen name, e.g. "Forgot password"). If the brief gives a **question or short
     heading**, it is the single `Mobile/Heading/H1` in Content, left-aligned. If it gives only an
     **instruction sentence** ("Enter the email you used…"), do not invent a heading: the App bar Title is
     the screen's title and the sentence is `Mobile/Body/M` in `text/secondary` at the top of Content.
2. **Content** — frame `Content`, vertical auto-layout, `layoutSizingHorizontal = 'FILL'`,
   `layoutSizingVertical = 'FILL'`, padding left/right `layout/mobile-margin`, top and bottom `space/24`,
   `clipsContent = true`, `overflowDirection = 'VERTICAL'`.
   **Gap of Content = `space/24`** (between sections). Group each section in a transparent
   `Section / <name>` frame with gap `space/16`; list stacks (Task rows, Answer options, Radios,
   Checkboxes, Plan cards) use gap `space/12`. A section with a single child and no title (e.g. one
   settings Card) may sit directly in Content.
3. **Bottom — exactly one of:**
   - **Tab bar (mobile)** on logged-in root screens, `Active` = current root. FILL width.
   - **Action area** on screens with a main action: frame `Action area`, vertical auto-layout,
     FILL width, fill `surface/default`, top border `border/subtle` 1 px (strokeTopWeight 1, others 0,
     INSIDE), padding left/right `layout/mobile-margin`, top `space/16`, bottom `layout/home-indicator` (34),
     gap `space/8`. Contains the Primary Button (FILL) and **at most one** extra Button
     (`Secondary` or `Text`, FILL) under it.
   - Nothing (nested screens without a main action).
   **Root screen with a main action** (e.g. Plans): keep the Tab bar, no Action area. Put the Primary
   (and at most one Text/Secondary) in `Section / Actions` right after the key choice, or use the CTA
   built into the component (Plan card Button). There is no sticky action above the Tab bar — do not
   build one; do not list it as missing unless the brief explicitly asks for a sticky button.
   Never Tab bar + Action area together. No Tab bar in the quiz / question flow (focus mode).

**Visible height budget** (what is on screen without scrolling inside Content; count Content's top padding 24
only — the bottom 24 is reached only at the end of the scroll):
Root with Tab bar = 844 − 56 − 90 = **698**; Nested with Action area (one button) ≈ 844 − 56 − 99 = **689**,
with two buttons ≈ **633**; pre-login with Action area ≈ 745; no bars = 844.
Estimate Content height from component heights in keys.md. Content may scroll, but the brief's key
element and the first section must be above the fold; say in the plan what falls below it.

## Catalog — what to use when

| Need | Use | Default |
|---|---|---|
| Main action (max one per screen; root dashboards may have none) | Button `Type=Primary`, `State=Default` | FILL, in Action area (root screens: see anatomy) |
| Second action | Button `Type=Secondary`, or `Type=Text` for low emphasis ("Skip") | FILL, under the Primary in Action area |
| Inline prompt with link ("No account? Sign up") | **one** Button `Type=Text` with the whole sentence as Label | in Action area under the Primary |
| "Forgot password?" | Button `Type=Text` | in Content, right under the password Input, in a `Row / Forgot password` aligned right (`primaryAxisAlignItems = 'MAX'`) |
| Delete / sign out | Button `Type=Destructive` (inside Modal `Type=Destructive`) | |
| Submitting / waiting | Button `State=Loading` | |
| Email / name / text | Input `Type=Text` | |
| Password | Input `Type=Password` (shows its own eye icon) | |
| Search | Input `Type=Search` | |
| One of a long list | Dropdown | |
| One of 2–5 short options | Radio stack or Chip wrap row | |
| Several | Checkbox stack or Chips `State=Selected` | |
| On/off setting | Switch in a `Row /` (44 min), stacked gap `space/12`, settings group inside a `Card /` | |
| Time / date value (no picker in system) | Dropdown `State=Filled` (Label = field name, Value = time) — report "no time picker" | |
| Billing period | Radio stack; savings label = Badge `Tone=Success` in the same `Row /` as the Radio, Radio at HUG (not FILL), gap `space/8` | |
| SAT answer A–D | Answer option ×4 in `Answers` (gap `space/12`) | see Question recipe |
| Question navigation | Question pills in `Question pills` | see Question recipe |
| Status label, streak | Badge (`Tone`). **Badge has no icon.** Streak = `Tone=Warning` ("7-day streak"); want a flame → icon + Caption meta line | |
| Progress toward goal | Progress bar (Value 0/25/50/75/100 — nearest) | FILL |
| Key metric | Stat card: two in a `Row / Stats` (each FILL, gap `space/12`) or one FILL | |
| Daily plan item | Task row (FILL) | |
| Subscription option | Plan card stack in the brief's order (gap `space/12`). The card has its own CTA Button — on the Plans screen the selected card's Button label = the brief's main action; the Current card keeps its own label | |
| Switch views on one screen | Tab ×N in a `Row / Tabs`, each FILL, one `State=Active` | |
| Onboarding progress | Stepper (FILL) | |
| Inline message / state of the screen that stays ("link sent", errors in a form) | Alert (`Tone`), FILL; Title = the first clause of the brief's message ("Reset link sent"), Message = the rest | |
| Transient system event ("Couldn't refresh", "Saved") | Toast | |
| Short confirmation | Toast, absolute, centered, 16 px above the bottom bar | |
| Confirm / destructive dialog | Scrim + Modal — see Dialogs | |
| No data | Empty state (FILL) | |
| Loading | Skeleton in the final layout; Spinner `Size=L` centered for full-screen | |
| User picture | Avatar (S in bars, L on profile) | |

## Dialogs (Modal)

Modal `Type=Confirm` has Secondary "Cancel" + **Primary**; `Type=Destructive` has Secondary "Cancel" +
**Destructive**. Text layers: `Title`, `Body` (both wrap), nested Buttons' `Label`; a `Close` icon in `Head`.
Build the overlay as the **last child of the screen** (verified by a real Figma build) so it covers App bar, Content and bottom bar:
```js
const overlay = figma.createAutoLayout('VERTICAL', { name: 'Overlay' });
screen.appendChild(overlay);
overlay.layoutPositioning = 'ABSOLUTE'; overlay.x = 0; overlay.y = 0;
overlay.primaryAxisSizingMode = 'FIXED'; overlay.counterAxisSizingMode = 'FIXED';
overlay.resize(390, 844); overlay.setBoundVariable('width', W); overlay.setBoundVariable('height', H);
overlay.fills = [];                       // the overlay itself is transparent
overlay.primaryAxisAlignItems = 'CENTER'; overlay.counterAxisAlignItems = 'CENTER';
overlay.setBoundVariable('paddingLeft', margin); overlay.setBoundVariable('paddingRight', margin);
// dimming layer: a rectangle with NODE opacity 0.6.
// (Paint opacity is ignored when the paint's color is bound to a variable — tested in Figma.)
const scrim = figma.createRectangle(); scrim.name = 'Scrim';
overlay.appendChild(scrim);
scrim.layoutPositioning = 'ABSOLUTE'; scrim.x = 0; scrim.y = 0; scrim.resize(390, 844);
scrim.constraints = { horizontal: 'STRETCH', vertical: 'STRETCH' };
scrim.fills = [figma.variables.setBoundVariableForPaint({ type:'SOLID', color:{r:0,g:0,b:0} }, 'color', surfaceInverse)];
scrim.opacity = 0.6;
overlay.appendChild(modal);               // modal = instance of Modal, after the scrim → on top
modal.layoutSizingHorizontal = 'FILL';    // → 358
modal.layoutSizingVertical = 'HUG';       // grows with wrapped Body text
```
Then set `Title`, `Body` and the two button Labels. No manual centering math is needed.
The screen behind keeps its normal layout (its own buttons stay as they are — e.g. Profile's
`Type=Destructive` "Sign out"); the dialog's buttons count separately for the one-Primary rule.

## Text

- Nested screens: the App bar **Title** is the screen title; do not repeat it as a heading.
  Root screens: first content heading `Mobile/Heading/H1` (e.g. greeting). Pre-login: title
  `Mobile/Heading/H1`, centered, under the logo.
- Section titles `Mobile/Heading/H2`; card titles `Mobile/Heading/H3`; paragraphs and SAT question
  text `Mobile/Body/M`; secondary lines `Body/S`; meta values (counter "Question 7 of 10", timer, duration,
  dates) `Caption` in `text/secondary` with icons in `icon/muted`.
- Colors: `text/primary` headings/body, `text/secondary` supporting, `text/muted` placeholders only.
- Free-standing helper / hint line under a control group: `Caption`, `text/secondary`.
- Multi-line text: append to an auto-layout parent, then `layoutSizingHorizontal = 'FILL'` and
  `textAutoResize = 'HEIGHT'`.
- Search Input: no visible field label is needed — hide `Label` and put the brief's text in `Value`
  (placeholder). Field height is then 62 + helper if shown.
- Input helper: TEXT `Helper text` sits inside a frame **`Helper`** (with a `Helper icon`). Type=Text and
  Search: `Helper` is **hidden** except in `State=Error`; Type=Password: `Helper` is shown in every state with
  system copy "At least 8 characters" (keep it unless the brief says otherwise).
  To show a helper in a non-error state: set the `Helper` frame `visible = true` **first**, then find and set
  the text — layers inside hidden frames are not found (`skipInvisibleInstanceChildren`). To hide it: set
  the `Helper` frame `visible = false`. Always set real text in `State=Error`.
- English interface, ₸ for prices, realistic SAT content only from the brief.

## Screen recipes

**Sign in (pre-login, error):** Content: `Logo / Qadam` (centered) → title `Mobile/Heading/H1` centered →
`Form` (gap `space/16`): Input Text `Filled` → Input Password `Error` with helper text →
`Row / Forgot password` (Button Text, right-aligned). Action area: Primary "Sign in" + Button Text
"No account? Sign up". No App bar, no Tab bar.

**Home dashboard (root):** App bar Root. Content sections: `Section / Greeting` (H1 + streak Badge
`Tone=Warning` in a row) → `Row / Stats` (2 Stat cards) → Progress bar → `Section / Today's plan`
(H2 + Task rows, gap `space/12`) → Alert. Tab bar `Active=Home`. No Primary button.

**Profile (root):** App bar Root → `Section / Profile` (centered: Avatar `Size=L`, name `Mobile/Heading/H1`,
email `Body/S` `text/secondary`, status Badge) → other sections → `Section / Actions` with Button
`Type=Destructive` "Sign out" (FILL). Tab bar `Active=Profile`. Sign-out confirm state: add Scrim + Modal
`Type=Destructive` (see Dialogs).

**Onboarding step (pre-login, back step):** App bar Nested (Title "Step N of M" or step name) → Stepper
(`Step=N`, label already reads "Step N of 5") → question `Mobile/Heading/H1` left-aligned → choices
(Chips wrap row or Radio rows) → helper `Caption` `text/secondary` → Action area: Primary "Continue" +
Button `Type=Text` ("Skip for now").

**Settings (nested):** App bar Nested (Title = screen name) → `Card / <group>` with Switch rows
(`Row /`, gap `space/12`) → optional `Section /` with Dropdown (time) and Alert `Tone=Info`
→ Action area: Primary "Save changes". Header "+"/gear requests are known gaps (no trailing slot, icons archived).

**Plans (root):** App bar Root → H1 → `Section / Billing period` (Radio rows, Badge next to the
discounted option) → `Section / Plans` (Plan cards in brief order; selected card `State=Selected`, its
Button label = main action; current plan `State=Current` — its built-in Button is already Disabled
"Current plan", so only one Primary remains) → `Section / Actions` with one Button `Type=Text`
(e.g. "Restore purchase"). Tab bar `Active=Plans`. Card heights: Free 374, Premium 456 → the screen
scrolls; that is expected — say so in the plan.

**SAT question (focus mode):** App bar Nested (Title = set name, e.g. "Math practice"). Content:
`Section / Progress` (gap `space/12`): `Row / Meta` (Caption "Question 7 of 10" + timer meta line,
`primaryAxisAlignItems = 'SPACE_BETWEEN'`) → `Question pills`. Then `Section / Question` (gap `space/16`):
question text `Mobile/Body/M` → `Answers`. Action area: Primary "Check answer" (after check: "Next").
No Tab bar.
`Question pills`: horizontal auto-layout, `layoutWrap = 'WRAP'`, `itemSpacing` and `counterAxisSpacing`
bound to `space/4`, FILL width; each pill is inside its own `Hit / Q<n>` frame (44 × 44). Up to 7 hit frames
fit per row (7 × 44 + 6 × 4 = 332 ≤ 358); 10 questions → 2 rows (7 + 3). Never cut a pill off.
Pill states: answered → `Answered`, flagged → `Flagged` (wins over Answered; no combined state — report it),
open question → `Current` (also after check), rest → `Default`. `Correct`/`Incorrect` pills are for
review / results screens. Answers before check: chosen `Selected`, others `Default`; after check: chosen
`Correct`/`Incorrect`, the right one `Correct`, others `Disabled`. Feedback after check: Alert
(`Tone=Success`/`Error`, FILL) as the last child of `Section / Question`; Primary label from the brief
(default "Next").

## Build workflow (use_figma)

1. Read this file, keys.md and tokens.md. Plan the tree (top → Content sections → bottom) and pick every
   component, variant, style and variable before writing code. Estimate Content height vs. the budget.
2. One script: load fonts `Inter` Regular, Medium, "Semi Bold", Bold → `setCurrentPageAsync` page **Mobile** (`2004:5050`)
   → resolve variables (`getVariableByIdAsync`) and text styles → create the screen frame (order above)
   → append top, Content, bottom → fill Content. Set `layoutSizing*` **after** `appendChild`.
3. Instances: `set.findChild(c => c.name === '<exact variant name>').createInstance()` or
   `defaultVariant.createInstance()` + `setProperties({...})`. TEXT props: find the key in
   `instance.componentProperties` whose name before `#` matches and whose `type === 'TEXT'`.
   Text layers: `findOne(n => n.type === 'TEXT' && n.name === '<layer>')`, load its font, set `characters`.
   If a property or layer is not found, `throw` — never skip silently (the self-check relies on it).
   Layers inside hidden frames of an instance cannot be found — make the parent visible first.
   If `fontName === figma.mixed`, load every font from `getStyledTextSegments(['fontName'])`.
   `resize()` on an auto-layout frame/instance sets both axes FIXED — re-set the hugging axis
   (`layoutSizingVertical = 'HUG'`) afterwards when content can grow.
4. Return all created ids. Screenshot once; fix only what fails the self-check.

## Self-check before handing off

- [ ] Frame 390 × 844 bound to layout variables, fill `surface/subtle`; correct top (App bar Root /
      Nested / logo on pre-login) and correct bottom (Tab bar *or* Action area *or* none).
- [ ] Every element is a system instance, an allowed hand-made frame, or styled text; nothing detached or drawn.
- [ ] No `State=Hover`, Top bar, Back link, desktop text style, archived component or missing icon.
- [ ] Nothing wider than 358 in Content; nothing cut off; Content height estimated against the budget.
- [ ] All fills/strokes Theme roles; paddings/gaps `space/*` / `layout/*` (or raw 0); radii `radius/*`; all text styled.
- [ ] At most one Primary button; exactly one when the screen has a main action.
- [ ] Tap targets ≥ 44 (pills in Hit frames); no Button and Input in one row.
- [ ] Input helper texts set or hidden; no invented content.
- [ ] Every brief item is on screen or listed under "Missing in system"; any unmet rule is unticked and explained.

## When the system has no component

Say what is missing and use the closest existing one, or leave the slot out. Never assemble a look-alike.
Known gaps: no bottom sheet (use Modal), no trailing action in App bar Nested, no icon in Badge,
no combined Answered+Flagged pill, no settings/plus/flag icons, no status bar component (do not draw one),
no time/date picker (Dropdown), no segmented control (Radio stack or Tabs), Plan card has no
Monthly/Yearly variant (set `Amount` and `Period` in the default format: "39 900 ₸" / "per year"),
no sticky action above the Tab bar (by design — do not list it unless the brief asks for one).
"Missing in system" lists only what you could not build with system parts — rules you satisfied with an
allowed frame belong in the plan, not there.

## Laying out screens: section, lanes, arrows

Before building, read features/<feature>/brief.md and the FigJam
flowchart linked in the brief (get_figjam). Take screens, codes,
labels and transitions from there. No brief or flowchart: ask to
run qadam-product-brainstorm; don't build from a feature name alone.

1. One feature, one section on its own page: "<Area> — flows".
2. Section header: text style Display, x 100, y 40; a line of
   description under it (Body/M).
3. Lanes top to bottom along the user's path. One flowchart frame
   is one lane. Inside a lane, screens left to right by step.
4. A branch is its own row under the screen where it starts; the
   branch's first screen is in the next column.
5. The next lane starts under the last screen of the previous one,
   the row shifted right.
6. Lane title: Display, "<letter> · <name>", 190 px above the screens.
7. Screen label: Heading/H2 "<code> · <name>" and Body/M
   "When: <user action>". Bottom edge 18 px above the screen, width 480.
8. Note: Alert, Tone=Info, width 320. One theme, so notes go to the
   right of the screen, gap 32. What matters and why. No open
   questions on screens: they stay in the brief.
9. Desktop 1440 × 1024, column step 3400, row step: tallest screen +
   600 (min 1700). Phone 390 × 844, column step 1100.
10. Arrows: references/arrows.md — clones of one connector pasted from FigJam. Each transition on the flowchart is
    one arrow; user actions are labeled, system transitions are not.
11. Added or removed a screen: renumber the codes along the path with
    no gaps, fix the labels, "When:" lines and arrows.
12. Before handing off, take a screenshot of the section: no arrows
    across screens, no overlapping labels, every flowchart node is
    in the section.
