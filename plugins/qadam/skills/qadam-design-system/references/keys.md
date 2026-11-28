# Qadam — component catalog (keys, ids, properties)

Source file: **SAT preparation**, fileKey `D5rEgl5mSZtecp4IdR3qvn`, page **Design System** (`62:15`).
The library is **not published** (Figma Starter plan). So:

- Inside this file: `const set = await figma.getNodeByIdAsync(ID)` → for a COMPONENT_SET pick the variant
  with `set.findChild(c => c.name === 'Type=Primary, State=Default')`, then `variant.createInstance()`.
- `importComponentByKeyAsync(KEY)` works **only** after the library is published. Keys are listed for that case.
- Change variants on an instance with `instance.setProperties({ Type: 'Secondary', State: 'Default' })`.
- TEXT properties marked `[prop]` are set with `instance.setProperties({ 'Label#<id>': '…' })` — read the exact
  key from `instance.componentProperties` (name before `#`). Other texts: find the TEXT child by layer name,
  `await figma.loadFontAsync(node.fontName)`, then set `node.characters`.

Columns: Name · node id · key · default size (W×H) · variant properties · text layers · use on mobile.

## Mobile-only components (use these on every mobile screen)

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| App bar (mobile) | 147:3078 | cf4d94f672d9754b6c9c10f030e495831520ac0f | 390×56 | Type: Root, Nested | Nested: `title` = TEXT prop **Title** (only property besides Type; **no trailing action slot**) | Top of logged-in / nested mobile screens |
| Tab bar (mobile) | 147:3059 | e4d57cd430c49bf3504109a43778501b104aeb26 | 390×90 | Active: Home, Practice, Plans, Profile | `label` ×4 (fixed) | Bottom of root screens |

## Actions and inputs

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Button | 66:184 | 31ec838badc165f552c39ff93bf586fe5ab36f0a | hug×48 | Type: Primary, Secondary, Text, Destructive · State: Default, Hover, Pressed, Focus, Disabled, Loading | `Label` [prop]; Boolean **Show icon** (default off); Instance swap **Icon** | Full width (FILL) for main actions. Never State=Hover. All Types have padding 24 left/right, 12 top/bottom, gap 8 — a Type=Text label sits 24 px in from its frame edge |
| Input | 67:243 | 06d51f10ad384aaaa6d2c5ea02e72921d63cc3b1 | 480×94 (field 62) | Type: Text, Password, Search · State: Default, Focus, Filled, Error, Disabled | `Label`, `Value`, frame `Helper` (TEXT `Helper text` + `Helper icon`) — `Helper` hidden in Text/Search except Error; Password always shows "At least 8 characters"; Error shows the icon. Make `Helper` visible before editing its text. Password shows its own eye ("Show password"); Search shows "Clear" when Focus/Filled; every Type has a leading icon | FILL width (never 480) |
| Dropdown | 68:163 | e881fa18a3084a93fd87c0934375e7709e8161cd | 360×94 | State: Default, Open, Filled, Error, Disabled | `Label`, `Value`; `Helper text` exists only in State=Error | FILL width |
| Checkbox | 68:90 | ba705a3afac5204e58e933ba5a1749eab94c2175 | 305×28 | Checked: Off, On · State: Default, Disabled | `Label` | 28 tall → in a `Row /` with minHeight `size/touch-min`; FILL width |
| Radio | 68:105 | 6a004d3e4dcfee03bf171ad223f397b31374eb42 | 187×28 | Selected: Off, On · State: Default, Disabled | `Label` | 28 tall → in a `Row /` with minHeight `size/touch-min`; FILL width, or HUG when a Badge sits next to it (label text is WIDTH_AND_HEIGHT, so HUG grows with it) |
| Switch | 68:122 | 9bd6c2414d3d61e603b5aa6f278694f11a196f10 | 196×28 | On: Off, On · State: Default, Disabled | `Label` | 28 tall → in a `Row /` with minHeight `size/touch-min`; FILL width |
| Chip | 68:206 | 7caf5284efbde730e3fc12951c7f042a71d22009 | hug×42 | State: Default, Hover, Selected, Disabled | `Label` | Wrap rows; never Hover |
| Answer option | 68:195 | b81c492748352988bbdb4e5aa455368516693c15 | 640×66 | State: Default, Hover, Selected, Correct, Incorrect, Disabled | `Letter text`, `Answer` | FILL width; never Hover |

## Content

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Avatar | 73:97 | 614669e0838d656164f1d80df0c57a56c4838359 | 32/40/64 | Size: S, M, L | `Initials` | S in app bar, L on profile |
| Badge | 73:111 | d39f84d95ffa1a48d8d6fd79307960f50776e1fd | hug×28 | Tone: Neutral, Primary, Success, Warning, Error, Info | `Label` (text only, **no icon slot**) | as is; streak = Tone=Warning |
| Progress bar | 73:143 | 31dd293e6b45d64eb4639fbcc0c65aa4715b85ec | 320×36 | Value: 0, 25, 50, 75, 100 | `Label`, `Value` | FILL width |
| Stat card | 74:504 | d268cc00865e128508d2daf8e47e4d2c8a92395e | 280×130 | Trend: Up, Down, Neutral | `Label`, `Value`, `Delta text` | 2 per row (each FILL) or 1 full width |
| Plan card | 74:696 | f29cf6a53c19a759f0a4bad2d34bdcf1ae3d9ae7 | 400×374 | Type: Free, Premium · State: Default, Selected, Current | `Plan name`, `Amount`, `Period`; frame `Features` with `Feature` rows (Icon / check + text layer named after its copy); a Badge in `Head`; a nested **Button** (CTA, TEXT prop `Label`). Defaults: Free Default/Selected → Secondary "Start free"; Free Current → Secondary Disabled "Current plan" + Badge "Your plan"; Premium Default/Selected → **Primary** "Get Premium" + Badge "Most popular"; Premium Current → Primary Disabled "Current plan". `Amount`/`Period` defaults: "0 ₸"/"forever", "4 990 ₸"/"per month". Height: Free 374, Premium 456 (296 with Features hidden). Feature copy is system product copy — keep it | FILL width, stacked vertically |
| Task row | 74:714 | 3d49da617ab3c16b5c92ac40dec068d07b2c6c4d | 560×86 | Done: Off, On | `Title`, `Meta` | FILL width |

## Navigation

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Top bar | 73:400 | 0ad852a66b46a3824fca3e4a12450613e4df5313 | 1440×72 | Active: Home, Practice, Plans, Profile | — | **Desktop only. Never on mobile** → App bar + Tab bar |
| Tab | 73:418 | 875ac54259d8292014351ad60e00e13bc38b1d25 | hug×51 | State: Default, Hover, Active, Disabled | `Label` | Segmented row, each FILL; never Hover |
| Stepper | 73:460 | 37302b2906256a1b3f2ee6f2e5345650088061e1 | 480×34 | Step: 1, 2, 3, 4, 5 | `Label` (already "Step N of 5" per variant) | FILL width (onboarding) |
| Question pill | 73:474 | acc2fad1c5cc76e0e6e824661e22d8645c844391 | 40×40 | State: Default, Current, Answered, Flagged, Correct, Incorrect | `Number` | 40 × 40 — below 44: wrap each in a 44 × 44 `Hit / Q<n>` frame; row WRAP, gap `space/4`, 7 per row. No combined Answered+Flagged state (Flagged wins) |
| Back link | 73:475 | 2c64a8f6f43d9c2e9360af9ab9ce7f1115025d9a | 66×24 | — | `Label` | **Not on mobile** → App bar Type=Nested |

## Feedback

| Name | id | key | Size | Variants | Text layers | Mobile |
|---|---|---|---|---|---|---|
| Alert | 74:762 | c23138031915310537038b0042b2fdb5385f86e8 | 560×86 | Tone: Info, Success, Warning, Error | `Title`, `Message` | FILL width; 86 tall, 58 with `Message` hidden |
| Toast | 74:784 | 4759602b84d6a7f29ebdb8bcc85eea39c844056c | hug×48 | Tone: Success, Error, Info | `Message`, `Action` | Absolute, centered, 16 above Tab bar / bottom area |
| Modal | 74:830 | f88ed98896a5b4c66fbe9d3453d4bfc3503db762 | 480×232 | Type: Confirm, Destructive | `Head` (`Title` FILL+HEIGHT, `Close` icon), `Body` (FILL+HEIGHT), `Actions` with 2 nested Buttons: Confirm = Secondary "Cancel" + Primary; Destructive = Secondary "Cancel" + Destructive "Sign out". Vertical auto-layout, hugs height | Inside the Overlay frame, FILL (→ 358), HUG height — see SKILL.md Dialogs |
| Empty state | 74:831 | 50d4ad9341126b156f97e14cc01430cb210fe68d | 480×346 | — | `Title`, `Description`, button `Label` | FILL width |
| Skeleton | 74:855 | f01234ae14278fa1727c8b8b04b856508e5fcf3f | 320×40 | Type: Line, Card | — | FILL width, same layout as final content |
| Spinner | 74:866 | 96d4117207f2997d3b05c12162eac27770ab2df8 | 20 (S/M/L) | Size: S, M, L | — | L centered for full-screen loading |

## Brand

| Name | id | key | Size | Notes |
|---|---|---|---|---|
| Logo / Qadam | 65:214 | 63c3f2e7cc803f9ffb0ac8c50111fd3106f8f766 | 135×40 | Already inside App bar Root. Sign-in / welcome screens: centered, scale ≤ 1 |

## Archived — do not use

`_Tooltip` (74:867), `_Card` (74:480), `_Icon / eye-off`, `_Icon / flag`, `_Icon / plus`, `_Icon / settings`,
`_Icon / apple`, `_Icon / globe`, `_Icon / rotate-ccw`. Not used on any screen. If a task needs one, say so —
do not pull it from Archive on your own.
