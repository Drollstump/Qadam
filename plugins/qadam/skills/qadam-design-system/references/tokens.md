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
| Mobile/Display | S:49b0adee47001a6ce07eb7f1e9d83cb40d346163, | Bold | 36/44 | Mobile — big score numbers |
| Mobile/Heading/H1 | S:54908f57462b16198738610a6518c153e99efe92, | Semi Bold | 28/36 | Mobile — screen title in content |
| Mobile/Heading/H2 | S:685da7b5759fc47c9611cdd2a8b7f203fad8e0e0, | Semi Bold | 22/28 | Mobile — section title |
| Mobile/Heading/H3 | S:03892aba32f5c80ad4e171c89efa5f8e6b462757, | Semi Bold | 18/24 | Mobile — card title, app bar title |
| Mobile/Body/M | S:bd515783183ed1d5e048d12631fbe0e0c5e81313, | Regular | 16/24 | Mobile — paragraphs, question text |
| Body/S | S:e4ad21e79e3403fbb727c93d5b3f0da3d901928e, | Medium | 16/24 | Both — secondary text |
| Label/M | S:3e6d025b3c0d4226763bcd7c010563e8d2b7c976, | Medium | 16/24 | Both — labels of controls |
| Caption | S:b3e857178e2acc3f4efc2b17be0a5e5b4fb0b2e7, | Medium | 14/20 | Both — hints, meta, helper |
| Display | S:4c2d9df3491c2886902acdd2501350b0eabe2715, | Bold | 56/64 | **Desktop only** |
| Heading/H1 · H2 · H3 | S:1bf732d6a109253c2a7a14e4cf4d685e777dfee2, · S:e55fd61ca7415c164b4d88442b2154b6f71c1b9b, · S:e950b2a73c7b3b015de266bf8b8e6590863ed9af, | Semi Bold | 40/48 · 32/40 · 24/32 | **Desktop only** |
| Body/M | S:7ce2fb7eda518cc23709de058975bb0fbdcc73b8, | Regular | 18/28 | **Desktop only** |

Font style strings are exact: `"Semi Bold"` (with a space), `"Bold"`, `"Regular"`, `"Medium"`.

## Effect styles

| Style | id | Use |
|---|---|---|
| Shadow / Card | S:36480f92e4e1649841685e75a3ba6612688ab2ca, | Raised cards (optional on mobile; prefer border/subtle) |
| Shadow / Modal | S:64461d408de0b02c11578d8c1b898bec099e509f, | Modal, toast |

Apply: `await node.setEffectStyleIdAsync(ID)`.
