# Qadam — component catalog (keys, ids, properties)

Source file: **SAT preparation (Copy)**, fileKey `bBLsPYQ6Uo7IGUbWL72BNW` (Figma for Education). Components live on the
pages Button, Input, Selection, Content, Navigation, Feedback, Mobile parts; archived ones on Archive.
The library is **published** (v1.1, 2026-12-09). So:

- Inside this file: `const set = await figma.getNodeByIdAsync(ID)` → for a COMPONENT_SET pick the variant
  with `set.findChild(c => c.name === 'Type=Primary, State=Default')`, then `variant.createInstance()`.
- In another file that uses the library: `importComponentSetByKeyAsync(KEY)` / `importComponentByKeyAsync(KEY)`.
- Change variants on an instance with `instance.setProperties({ Type: 'Secondary', State: 'Default' })`.
- TEXT properties marked `[prop]` are set with `instance.setProperties({ 'Label#<id>': '…' })` — read the exact
  key from `instance.componentProperties` (name before `#`). Other texts: find the TEXT child by layer name,
  `await figma.loadFontAsync(node.fontName)`, then set `node.characters`.

Columns: Name · node id · key · default size (W×H) · variant properties · text layers · use on mobile.

## Mobile-only components (use these on every mobile screen)

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| App bar (mobile) | 147:3078 | df4529ade7f2b64522338de18e1fadd798b314b1 | 390×56 | Type: Root, Nested | Nested: `title` = TEXT prop **Title** (only property besides Type; **no trailing action slot**) | Top of logged-in / nested mobile screens |
| Tab bar (mobile) | 147:3059 | e2ba7371bbd0aa8ad28535b26d52c1bbcf005929 | 390×90 | Active: Home, Practice, Plans, Profile | `label` ×4 (fixed) | Bottom of root screens |

## Actions and inputs

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Button | 66:184 | 703db57db0e09047a63c32193a3dd5a67db871f7 | hug×48 | Type: Primary, Secondary, Text, Destructive · State: Default, Hover, Pressed, Focus, Disabled, Loading | `Label` [prop]; Boolean **Show icon** (default off); Instance swap **Icon** | Full width (FILL) for main actions. Never State=Hover. All Types have padding 24 left/right, 12 top/bottom, gap 8 — a Type=Text label sits 24 px in from its frame edge |
| Input | 67:243 | 80cdd61522616adf77211ce007d2693be46e3c8a | 480×94 (field 62) | Type: Text, Password, Search · State: Default, Focus, Filled, Error, Disabled | `Label`, `Value`, frame `Helper` (TEXT `Helper text` + `Helper icon`) — `Helper` hidden in Text/Search except Error; Password always shows "At least 8 characters"; Error shows the icon. Make `Helper` visible before editing its text. Password shows its own eye ("Show password"); Search shows "Clear" when Focus/Filled; every Type has a leading icon | FILL width (never 480) |
| Dropdown | 68:163 | 0a12c894f906d0f084d35d5437a35d58a9d216e5 | 360×94 | State: Default, Open, Filled, Error, Disabled | `Label`, `Value`; `Helper text` exists only in State=Error | FILL width |
| Checkbox | 68:90 | dcdc0817ffa84dadd103caa12ca86e76fb0bdda6 | 305×28 | Checked: Off, On · State: Default, Disabled | `Label` | 28 tall → in a `Row /` with minHeight `size/touch-min`; FILL width |
| Radio | 68:105 | 7d89bc57fb1272b3ffc128df68b021d0f6183353 | 187×28 | Selected: Off, On · State: Default, Disabled | `Label` | 28 tall → in a `Row /` with minHeight `size/touch-min`; FILL width, or HUG when a Badge sits next to it (label text is WIDTH_AND_HEIGHT, so HUG grows with it) |
| Switch | 68:122 | f1373463e4a2b1887c391167c5add95059746df2 | 196×28 | On: Off, On · State: Default, Disabled | `Label` | 28 tall → in a `Row /` with minHeight `size/touch-min`; FILL width |
| Chip | 68:206 | 983cb0523910a1d651c5fc948e9a95ba68f4849b | hug×42 | State: Default, Hover, Selected, Disabled | `Label` | Wrap rows; never Hover |
| Answer option | 68:195 | ac5e586cac0186def91b9a45eda3948550ee4511 | 640×66 | State: Default, Hover, Selected, Correct, Incorrect, Disabled | `Letter text`, `Answer` | FILL width; never Hover |

## Content

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Avatar | 73:97 | c7bc035c7e6ab358d96aa3e3a17447810c3a281f | 32/40/64 | Size: S, M, L | `Initials` | S in app bar, L on profile |
| Badge | 73:111 | 05220de69553988a6bce32125a49b4a4346e4144 | hug×28 | Tone: Neutral, Primary, Success, Warning, Error, Info | `Label` (text only, **no icon slot**) | as is; streak = Tone=Warning |
| Progress bar | 73:143 | 0da5c82aeea08ea1f044919f0efabef22701c1bb | 320×36 | Value: 0, 25, 50, 75, 100 | `Label`, `Value` | FILL width |
| Stat card | 74:504 | 2b9c76c6958125f5c1bbdd18c7b280887bd01328 | 280×130 | Trend: Up, Down, Neutral | `Label`, `Value`, `Delta text` | 2 per row (each FILL) or 1 full width |
| Plan card | 74:696 | f14aea27b396dabce83c471e9f4f30b4e6c23ba0 | 400×374 | Type: Free, Premium · State: Default, Selected, Current | `Plan name`, `Amount`, `Period`; frame `Features` with `Feature` rows (Icon / check + text layer named after its copy); a Badge in `Head`; a nested **Button** (CTA, TEXT prop `Label`). Defaults: Free Default/Selected → Secondary "Start free"; Free Current → Secondary Disabled "Current plan" + Badge "Your plan"; Premium Default/Selected → **Primary** "Get Premium" + Badge "Most popular"; Premium Current → Primary Disabled "Current plan". `Amount`/`Period` defaults: "0 ₸"/"forever", "4 990 ₸"/"per month". Height: Free 374, Premium 456 (296 with Features hidden). Feature copy is system product copy — keep it | FILL width, stacked vertically |
| Task row | 74:714 | 4821fa343a8a67cb860d92d62676118fcbbf55c2 | 560×86 | Done: Off, On | `Title`, `Meta` | FILL width |

## Navigation

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Top bar | 73:400 | 536eca55e9b62a7a1d27d317cf39bc6fdf92c007 | 1440×72 | Active: Home, Practice, Plans, Profile | — | **Desktop only. Never on mobile** → App bar + Tab bar |
| Tab | 73:418 | daa7840ec8afc468d759821439ad1c64c0e713ca | hug×51 | State: Default, Hover, Active, Disabled | `Label` | Segmented row, each FILL; never Hover |
| Stepper | 73:460 | 5606f93fbac5582f313a33c53ab3ae7cb80db143 | 480×34 | Step: 1, 2, 3, 4, 5 | `Label` (already "Step N of 5" per variant) | FILL width (onboarding) |
| Question pill | 73:474 | 2426f2fd4b3dd62ec86bd2f9024e216286c32c18 | 40×40 | State: Default, Current, Answered, Flagged, Correct, Incorrect | `Number` | 40 × 40 — below 44: wrap each in a 44 × 44 `Hit / Q<n>` frame; row WRAP, gap `space/4`, 7 per row. No combined Answered+Flagged state (Flagged wins) |
| Back link | 73:475 | edf2344fc09f5efc8918b801a6b2c263c5791f11 | 66×24 | — | `Label` | **Not on mobile** → App bar Type=Nested |

## Feedback

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Alert | 74:762 | 159b5db0d5e49ddb15b01e111e8b358c4d0d9129 | 560×86 | Tone: Info, Success, Warning, Error | `Title`, `Message` | FILL width; 86 tall, 58 with `Message` hidden |
| Toast | 74:784 | 9a18008dd42666cb1870220fc39791bd8248acf0 | hug×48 | Tone: Success, Error, Info | `Message`, `Action` | Absolute, centered, 16 above Tab bar / bottom area |
| Modal | 74:830 | fcb2d1e748a983bb88dabfa301b01e8107baa3c4 | 480×232 | Type: Confirm, Destructive | `Head` (`Title` FILL+HEIGHT, `Close` icon), `Body` (FILL+HEIGHT), `Actions` with 2 nested Buttons: Confirm = Secondary "Cancel" + Primary; Destructive = Secondary "Cancel" + Destructive "Sign out". Vertical auto-layout, hugs height | Inside the Overlay frame, FILL (→ 358), HUG height — see SKILL.md Dialogs |
| Empty state | 74:831 | 1a4111381e1ac53b478b6bb870f45d2c922471ea | 480×346 | — | `Title`, `Description`, button `Label` | FILL width |
| Skeleton | 74:855 | 65fb388348849f2ddbb830fe9559ebae58e09350 | 320×40 | Type: Line, Card | — | FILL width, same layout as final content |
| Spinner | 74:866 | 031d8dca1c46f7484c7b8708fd7bc989f71ef92b | 20 (S/M/L) | Size: S, M, L | — | L centered for full-screen loading |

## Brand

| Name | id | key | Size | Notes |
|---|---|---|---|---|
| Logo / Qadam | 65:214 | 2e04e275dc066cfe3be353a3f1d119412e3484d3 | 135×40 | Already inside App bar Root. Sign-in / welcome screens: centered, scale ≤ 1 |

## Archived — do not use

`_Tooltip` (74:867), `_Card` (74:480), `_Icon / eye-off`, `_Icon / flag`, `_Icon / plus`, `_Icon / settings`,
`_Icon / apple`, `_Icon / globe`, `_Icon / rotate-ccw`. Not used on any screen. If a task needs one, say so —
do not pull it from Archive on your own.
