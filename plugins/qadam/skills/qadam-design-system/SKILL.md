---
name: qadam-design-system
description: "v1.5.0 — Building mobile (375 × 812, 390 × 844) and web (1440 × 1024) screens for Qadam (SAT preparation) in Figma on the Qadam design system: component catalog with ids/keys, Theme color roles, spacing/radius/size tokens, mobile and desktop text styles, App bar / Tab bar / Top bar, screen recipes, layout rules, and the UX-law / WCAG 2.2 reason behind each rule for the defence. Flow to design: builds a feature from features/<feature>/brief.md and its FigJam flowchart as two Figma sections, «<Feature> — mobile» and «<Feature> — web», with lanes, «code · name» labels, «When:» lines, notes and arrows cloned from FigJam. Use when building or reviewing any Qadam / SAT screen, form, list, modal, quiz or onboarding layout in Figma, mobile or web, when laying out a flow from a brief and flowchart, or when choosing a Qadam component, color, size or token. Мобайл и веб, flow to design, по брифу и схеме, секция, дизайн-система Qadam."
---

# Qadam design system — building mobile and web screens

Source file: **SAT preparation (Copy)**, fileKey `bBLsPYQ6Uo7IGUbWL72BNW` (library published).
Pages: Cover · Read me — Colors · Typography · Spacing & Radius · Icons — Button · Input · Selection ·
Content · Navigation · Feedback · Mobile parts — Design (desktop) · Mobile (`2004:5050`) · Practice flow · Flows ·
UX Research — Archive. In this file create instances from node ids (references/keys.md);
in other files import by key.

| Reference | What's inside | Open when |
|---|---|---|
| references/keys.md | every component: id, key, size, variants, text layers, mobile usage, quirks | choosing / inserting a component |
| references/tokens.md | Theme color roles, spacing, radius, size, text & effect styles with ids | coloring, spacing, typing |
| references/icons.md | icon ids and usage, missing icons | you need an icon |
| references/arrows.md | flow arrows: rules and connector-cloning code | flow to design (two sections) |
| references/flow-build.md | tested script that builds a whole flow section in one call | flow to design, fast |
| references/flow-check.md | read-only script: crossings, overlaps, labels, When lines, notes, sizes, names | F14, before handing off |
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

## Web screen anatomy (1440 × 1024)

Taken from the desktop screens on page **Design** (`0:1`). Web uses the desktop text styles
(`Display`, `Heading/H1–H3`, `Body/M`) plus the shared `Body/S`, `Label/M`, `Caption`.
Mobile-only components (`App bar (mobile)`, `Tab bar (mobile)`) never appear on web.

- **W1 · Frame.** 1440 × 1024, fill `surface/subtle`, vertical auto-layout, padding 0. Content may make
  the frame taller (HUG height, min 1024) — never cut content off.
- **W2 · Top.** Logged-in screens: `Top bar` (1440 × 72), `Active` = current root area.
  Focus mode (questions, a running set, checkout): no Top bar — an `Exam bar` row 72 tall: Button
  `Type=Text` "Exit" left, title `Label/M` FILL, timer meta line right. Nested pages under the Top bar
  start with `Back link` above the page title.
- **W3 · Content.** Frame `Content`: x 80, y 120 (48 below the bar, `space/48`), width 1280
  (side margins 80), vertical auto-layout, gap `space/32`. Page title `Heading/H1`; section titles
  `Heading/H2`; card titles `Heading/H3`; paragraphs `Body/M`.
- **W4 · Two columns.** When the screen has a main task plus supporting info: `Row` with `Main`
  840 + gap `space/24` + `Side` 416 (as on Home and Question). Main holds the brief's key element;
  Side holds progress, question map, tips. One column screens (forms, plans) center the content.
- **W5 · Cards.** `Card / <name>`: fill `surface/default`, 1 px `border/subtle`, `radius/lg`,
  padding `space/24`, gap `space/16`. Stat cards in a row of 4 (each FILL, gap `space/24`).
- **W6 · Actions.** No sticky Action area on web. The Primary Button sits at the end of the block it
  submits (form footer, question footer right-aligned), HUG width. At most one Primary per screen.
  Hover states are allowed on web only as a separate state screen, never as the default.
- **W7 · Pre-login.** Split layout: `Brand panel` 540 wide on the left (Logo, headline `Display`,
  decorative `brand/decor` shapes), the form (width 516, `Form` gap `space/24`) centered in the rest.
- **W8 · Same content as mobile.** The web screen with code X shows the same data, copy and states as
  the mobile screen X; only the layout changes (columns, Top bar instead of App bar + Tab bar).
- **W9 · Dialogs on web.** Modal keeps its 480 width, centered in a 1440 × 1024 `Overlay` with the
  same Scrim (node opacity 0.6) as on mobile.

## Flow to design: two sections, lanes, arrows

Input: `features/<feature>/brief.md` and the FigJam flowchart linked in it (`get_figjam`).
Take screens, codes, names, "When" actions and transitions from there. No brief or no flowchart:
ask to run `idea-to-flow` first; never build from a feature name alone.

- **F1 · Two sections.** One feature = two sections on the page **Flows** (create it if missing, before
  Archive): "<Feature> — mobile" and "<Feature> — web". Web section 600 px below the mobile one.
  Both have the same codes, lanes and arrows.
- **F2 · Sizes.** Mobile screens **375 × 812**, web screens **1440 × 1024**. Mobile at 375: set the
  size raw (the `layout/mobile-*` variables are 390 × 844 — do not bind width/height); content column
  = 375 − 2 × 16 = **343** (replaces 358 in Hard rule 7); visible budgets shrink by 32 (root with Tab
  bar 666). App bar, Tab bar, Action area are FILL, so they follow the 375 width.
- **F3 · Screens from the system.** Every screen is built by the rules above: mobile by the anatomy and
  Hard rules, web by W1–W9. Data is the same on every screen and both platforms (one student,
  one set, one score). Placeholder text ("Title", "Lorem") is a mistake.
- **F4 · Header.** Section header: `Display`, x 100, y 40, text "<Feature> — mobile" (or web);
  one line of description under it in `Body/M`, `text/secondary`, y 112. The first row of screens
  starts at y 400 (lane title at 210), so the header and the first lane title don't touch.
- **F5 · Lanes.** Lanes go top to bottom along the user's path; one flowchart frame = one lane.
  Inside a lane, screens go left to right by step. Lane title (lesson: Heading Size=L): text style
  `Heading/H1`, "<letter> · <name>", 190 px above the lane's screens (higher when a wrapped title or
  label needs it: always 16 px above the first screen's label), never wider than the screen minus 48
  (longer titles wrap), so an arrow down near the screen's right edge passes it.
- **F6 · Branches.** A branch (error, empty, other answer) is its own row under the screen where it
  starts; the branch's first screen sits in the next column.
- **F7 · Next lane.** As in the lesson: the next lane's first screen goes **straight under the last
  screen of the previous lane** (same column, so the row is shifted right against the lane start) and the
  move is **an arrow down** (BOTTOM → TOP). Attach both ends near the screens' right edge
  (`position: {x: width − 24, …}`, arrows.md snippet C), so the line runs past the lane title and the
  screen label. Only when that column is taken (a branch row sits under the last screen) start the new
  lane two columns right and draw a straight diagonal RIGHT → LEFT; run the check (F14) — it reports any
  screen the diagonal crosses.
- **F8 · Screen label.** Above every screen, bottom edge 18 px above it, width 480 (mobile: 327 =
  375 − 48, so the arrow-down lane stays free):
  `Heading/H2` "<code> · <name>" and under it `Body/M` "When: <user action from the brief>"
  ("When: tapped Start practice"). Never "When: state = …".
- **F9 · Note.** Every screen has a note: Alert `Tone=Info`, width 320, to the right of the screen
  (one theme), gap 32, **top-aligned with the screen** (the arrow leaves at the screen's middle and
  passes under it; several notes stack with gap 12 and must end above the middle). Title = 1–3 words, Message = what matters on this screen and why (a rule, a limit,
  a state). No open questions on screens — they stay in the brief.
- **F10 · Grid.** Mobile: column step 1100 (screen 375 + gap 32 + note 320 + room for the arrow
  label), row step = tallest screen in the row + 600. Web: column step 3400, row step 1700
  (tallest + 600 if taller).
- **F11 · Frame name.** "<Area> / <code> · <name> · <theme>" (as in the lesson), e.g.
  "Practice / B2 · Answer selected · light". The platform is in the section name, not the frame name.
- **F12 · Arrows.** Only clones of the connector pasted from FigJam (`references/arrows.md`). Each
  transition on the flowchart is one arrow with the same label. Arrows never cross screens, labels
  or notes; a diagonal that would cross something means move the screens first. A transition through a
  diamond becomes one arrow from screen to screen, labelled with the user's action (the diamond's answer
  goes to the note).
- **F13 · Renumbering.** Added or removed a screen: renumber the codes along the path with no gaps and
  fix the brief, FigJam, labels, "When:" lines and arrows together.
- **F14 · Check before handing off.** Run `references/flow-check.md` (it must return no issues), then
  screenshot each section. Every flowchart rectangle has one screen
  in each section with the same code; no arrow crosses a screen; no label overlaps; every screen has a
  label, a "When:" line and a note. Tick the brief's "Cross-check" columns "Figma mobile" and "Figma web".
- **F15 · Fast build.** `references/flow-build.md` holds the tested script that builds a whole section
  in one `use_figma` call (screens, labels, notes, arrows). Copy it, change only the feature data
  (SCREENS, pos, when, notes, arrows), run it once for mobile and once for web.

## Defence: which rule placed what, and why

For the defence, name the element, the rule in this skill that placed it, and the law behind it.

| Element and rule | UX law / WCAG 2.2 | Why |
|---|---|---|
| Primary button full width at the bottom of a mobile screen, in the Action area (anatomy 3, Hard rule 9) | **Fitts's law** | A big target close to the thumb is faster to hit. |
| One Primary per screen (Self-check, W6) | **Hick's law** | Fewer equal choices → faster decision. |
| Tap targets ≥ 44 × 44, pills in `Hit /` frames (Hard rule 8) | **WCAG 2.2 — 2.5.8 Target Size (Minimum), AA** (24 × 24) — we exceed it and meet 2.5.5 Target Size (Enhanced, AAA, 44 × 44) | Fewer mis-taps, easier for motor impairments. |
| Errors as Input `State=Error` + helper text, Alert for screen errors (Catalog) | **WCAG 2.2 — 3.3.1 Error Identification (A)** and **3.3.3 Error Suggestion (AA)** | The error is named in text, not only by color, and says how to fix it. |
| Text colors only from Theme roles `text/primary` / `text/secondary` on `surface/*` (Hard rule 3) | **WCAG 2.2 — 1.4.3 Contrast (Minimum), AA** (4.5 : 1) | The roles were picked to pass contrast; raw hex could break it. |
| Correct / Incorrect answer = color **and** a feedback Alert with text (Question recipe) | **WCAG 2.2 — 1.4.1 Use of Color (A)** | Color is never the only signal. |
| Same components, places and names on every screen and both platforms (Hard rule 1, W8) | **Jakob's law**, **WCAG 2.2 — 3.2.4 Consistent Identification (AA)** | Users reuse what they learned on the previous screen. |
| Nothing sticky over content; Modal centered over a Scrim (Dialogs) | **WCAG 2.2 — 2.4.11 Focus Not Obscured (Minimum), AA** | The focused control is never hidden behind a bar. |
| Sign-in without puzzles, password field with "Show password" (Sign in recipe) | **WCAG 2.2 — 3.3.8 Accessible Authentication (Minimum), AA** | No memory or cognitive test to log in; paste and password managers work. |
| Data is the same on every screen and both platforms; a step never asks again for what was given (F3, W8) | **WCAG 2.2 — 3.3.7 Redundant Entry (A)** | Information the user already gave is not asked again. |
| Sections grouped with gap 24, items in a section with 12–16 (anatomy 2) | **Law of proximity** (Gestalt) | Things close together read as one group. |
| Question split into steps with a progress map (Question pills, Stepper) | **Miller's law**, **Goal-gradient effect** | Small chunks; visible progress makes people finish. |
| Skeleton in the final layout while loading (Catalog) | **Doherty threshold** | The screen feels responsive under 400 ms. |

How to show it: open this file, point to the rule (e.g. "Hard rule 8" or "F9"), then point to the
element on the Figma screen it placed.
