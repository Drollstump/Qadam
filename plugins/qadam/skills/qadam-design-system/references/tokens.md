# Qadam — variables and styles

Collections: **Primitives** (palette, hidden, scopes empty — never use directly), **Theme** (mode Light),
**Spacing**, **Radius**, **Size** (mode Value). Light theme only — there is no Dark mode.

Get a variable: `const v = await figma.variables.getVariableByIdAsync('VariableID:…')`.
Fill/stroke: `node.fills = [figma.variables.setBoundVariableForPaint({type:'SOLID',color:{r:0,g:0,b:0}}, 'color', v)]`.
Transparency of a variable-bound fill: use `node.opacity`, not `paint.opacity` (Figma ignores paint opacity there).
Number: `node.setBoundVariable('itemSpacing' | 'paddingLeft' | 'topLeftRadius' | 'width' | 'minHeight' …, v)`.

## Theme — color roles

| Variable | id | Value | Use for |
|---|---|---|---|
| text/primary | VariableID:137:2893 | neutral/900 #0f172a | Main text, headings, input values |
| text/secondary | VariableID:137:2894 | neutral/600 #475569 | Helper text, card labels, meta |
| text/muted | VariableID:137:2895 | neutral/500 #64748b | Placeholders, quiet labels |
| text/disabled | VariableID:137:2896 | neutral/400 #94a3b8 | Disabled controls |
| text/on-tint | VariableID:137:2897 | neutral/700 #334155 | Text on tinted surfaces (badges, alerts) |
| text/on-accent | VariableID:137:2898 | #ffffff | Text on accent / danger / inverse |
| text/link | VariableID:137:2899 | primary/700 #0f766e | Inline links |
| text/brand | VariableID:137:2900 | primary/800 #115e59 | Brand labels, active nav |
| text/inverse-action | VariableID:137:2901 | primary/200 #99f6e4 | Action on dark toast |
| text/error | VariableID:137:2902 | #dc2626 | Error text |
| text/success | VariableID:137:2903 | #15803d | Success text |
| text/warning | VariableID:137:2904 | #b45309 | Warning text, streak |
| text/info | VariableID:137:2905 | #2563eb | Info text |
| surface/default | VariableID:137:2906 | #ffffff | Cards, sheets, app bar, tab bar |
| surface/subtle | VariableID:137:2907 | neutral/50 #f8fafc | **Screen background** |
| surface/muted | VariableID:137:2908 | neutral/100 #f1f5f9 | Pressed neutral, inset areas |
| surface/inverse | VariableID:137:2909 | neutral/900 | Toast; Scrim rectangle (node opacity 0.6 — paint opacity is ignored on variable-bound paints) |
| fill/neutral | VariableID:137:2910 | neutral/200 | Tracks, dividers as fills, skeleton |
| fill/neutral-strong | VariableID:137:2911 | neutral/300 | Inactive indicators |
| fill/control-off | VariableID:137:2912 | neutral/500 | Switch off track |
| fill/on-accent | VariableID:137:2913 | #ffffff | Knobs on accent |
| accent/default | VariableID:137:2914 | primary/700 #0f766e | Primary action, checked, active |
| accent/hover | VariableID:137:2915 | primary/800 | Desktop hover only |
| accent/pressed | VariableID:137:2916 | primary/900 | Pressed |
| accent/progress | VariableID:137:2917 | primary/600 | Progress fill |
| accent/tint | VariableID:137:2918 | primary/50 | Selected background |
| accent/tint-strong | VariableID:137:2919 | primary/100 | Avatar bg, stronger tint |
| danger/default · hover · pressed · tint | VariableID:137:2920 · 2921 · 2922 · 2923 | error 600/700/800/100 | Destructive, error bg |
| success/default · tint | VariableID:137:2924 · 2925 | success 600/100 | Correct, done |
| warning/tint | VariableID:137:2926 | warning/100 | Warning bg |
| info/tint | VariableID:137:2927 | info/100 | Info bg |
| highlight/default · tint | VariableID:137:2928 · 2929 | amber #f59e0b / #fef3c7 | Logo mark, streak, flagged |
| border/default | VariableID:137:2930 | neutral/300 | Inputs, secondary buttons |
| border/subtle | VariableID:137:2931 | neutral/200 | **Cards, dividers, bar borders** |
| border/strong | VariableID:137:2932 | neutral/500 | Hover (desktop) |
| border/focus | VariableID:137:2933 | primary/600 | Focus ring |
| border/selected | VariableID:137:2934 | primary/700 | Selected option/chip/card |
| border/accent-subtle | VariableID:137:2935 | primary/300 | Answered pill |
| border/error · danger-focus · success · warning · info | VariableID:137:2936 · 2937 · 2938 · 2939 · 2940 | | Status borders |
| border/brand-strong · highlight | VariableID:137:3025 · 3026 | primary/900 · amber | Featured cards |
| icon/default | VariableID:137:2941 | neutral/900 | Default icon stroke |
| icon/secondary | VariableID:137:3019 | neutral/700 | Icons in lists |
| icon/muted | VariableID:137:3020 | neutral/600 | Input / helper / inactive nav icons |
| icon/disabled | VariableID:137:3021 | neutral/400 | Disabled |
| icon/on-accent | VariableID:137:3022 | #ffffff | Icons on accent |
| icon/brand | VariableID:137:3023 | primary/800 | Active nav icon |
| icon/on-inverse-error · info | VariableID:137:3027 · 3028 | | Icons in dark toast |
| brand/decor | VariableID:137:3024 | primary/800 | Decorative brand shapes (welcome panel) |

Scopes are set: `text/*` only TEXT_FILL; `surface/*`, `fill/*`, `accent/*`, status fills — FRAME_FILL, SHAPE_FILL;
`border/*` — STROKE_COLOR; `icon/*` — STROKE_COLOR, SHAPE_FILL, FRAME_FILL. Use the role that matches the property.

## Spacing (GAP, WIDTH_HEIGHT)

| Variable | id | Value |
|---|---|---|
| space/4 | VariableID:63:44 | 4 |
| space/8 | VariableID:63:45 | 8 |
| space/12 | VariableID:63:46 | 12 |
| space/16 | VariableID:63:47 | 16 |
| space/24 | VariableID:63:48 | 24 |
| space/32 | VariableID:63:49 | 32 |
| space/48 | VariableID:63:50 | 48 |
| space/64 | VariableID:63:51 | 64 |

## Radius (CORNER_RADIUS)

| Variable | id | Value | Use |
|---|---|---|---|
| radius/xs | VariableID:68:73 | 4 | Small marks |
| radius/sm | VariableID:63:52 | 8 | Controls |
| radius/md | VariableID:63:53 | 12 | Fields, options |
| radius/lg | VariableID:63:54 | 16 | Cards |
| radius/xl | VariableID:63:55 | 24 | Sheets, large panels |
| radius/full | VariableID:63:56 | 999 | Pills, avatars |

## Size

| Variable | id | Value | Use |
|---|---|---|---|
| layout/mobile-width | VariableID:147:2974 | 390 | Mobile frame width |
| layout/mobile-height | VariableID:147:2975 | 844 | Mobile frame height |
| layout/mobile-margin | VariableID:147:2976 | 16 | Side padding of mobile content |
| layout/home-indicator | VariableID:149:2892 | 34 | Bottom padding of Action area (iOS home indicator) |
| size/app-bar | VariableID:147:2978 | 56 | App bar height |
| size/tab-bar | VariableID:147:2977 | 90 | Tab bar height (incl. 34 home indicator) |
| size/button | VariableID:137:3031 | 48 | Button height |
| size/field | VariableID:137:3032 | 62 | Input / Dropdown field height |
| size/touch-min | VariableID:137:3033 | 44 | Minimum tap target |
| size/icon | VariableID:137:3034 | 24 | Icon frame |

## Text styles (all Inter; support Kazakh letters)

Apply: `await figma.loadFontAsync({family:'Inter', style:'…'}); await textNode.setTextStyleIdAsync(ID)`.

| Style | id | Font | Size / LH | Platform |
|---|---|---|---|---|
| Mobile/Display | S:0fbc70d887dd8b490a197c30fc37e3be6294170a, | Bold | 36/44 | Mobile — big score numbers |
| Mobile/Heading/H1 | S:c9c583307b6ddc7f2547e2148a7a8faed6e89e66, | Semi Bold | 28/36 | Mobile — screen title in content |
| Mobile/Heading/H2 | S:d26a7500af5813ac1e743dad2838162ec81b3d96, | Semi Bold | 22/28 | Mobile — section title |
| Mobile/Heading/H3 | S:aaecf10d03b49d2062d986a92a3ed5ba54b06387, | Semi Bold | 18/24 | Mobile — card title, app bar title |
| Mobile/Body/M | S:f058ed55b92128f4229a1b8d827344f5436e607e, | Regular | 16/24 | Mobile — paragraphs, question text |
| Body/S | S:cf1b096dd60eb046481fc64686fef1c2a403ea49, | Medium | 16/24 | Both — secondary text |
| Label/M | S:88c4e59a6204903664ec639fbc9ab28437f61e50, | Medium | 16/24 | Both — labels of controls |
| Caption | S:61eaabe58e384c19f2b11c981fa88f93f7b73999, | Medium | 14/20 | Both — hints, meta, helper |
| Display | S:7c474a64f62dd9c29852cd5244178d8274887f68, | Bold | 56/64 | **Desktop only** |
| Heading/H1 · H2 · H3 | S:59b38693b5356feeeaf803d5a7fbbd8c00d00b81, · S:4611e2152bafe2d84197d1b5c3e602febfbc2120, · S:587264247d6fc335cd70c6be3b508a34b0be08c3, | Semi Bold | 40/48 · 32/40 · 24/32 | **Desktop only** |
| Body/M | S:61986aa72b018bede1048a871da3250d7d4b26d7, | Regular | 18/28 | **Desktop only** |

Font style strings are exact: `"Semi Bold"` (with a space), `"Bold"`, `"Regular"`, `"Medium"`.

## Effect styles

| Style | id | Use |
|---|---|---|
| Shadow / Card | S:9045347987e31ffe09e94bcc2e8248ff6ff37105, | Raised cards (optional on mobile; prefer border/subtle) |
| Shadow / Modal | S:c4ada6f42a69519268696522a6ee18add1f10bd5, | Modal, toast |

Apply: `await node.setEffectStyleIdAsync(ID)`.
