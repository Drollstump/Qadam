# Qadam — icons

One style: **outline, 24 × 24 frame, 2 px stroke**, color bound to an `icon/*` variable.
Names: `Icon / <name>`. Insert: `(await figma.getNodeByIdAsync(ID)).createInstance()`.
Recolor an instance: for each VECTOR child named `stroke`, set `strokes` bound to an `icon/*` variable
(e.g. `icon/muted` for inactive, `icon/brand` for active, `icon/on-accent` on accent fills). Never use raw hex.

| Icon | id | key | Typical use |
|---|---|---|---|
| Icon / home | 65:99 | 0de8ab15b3f8c3253e8bce1f0a6b2bfb9771ccb9 | Home tab |
| Icon / book | 65:105 | 72ad349f7269b118c092170afd2f6d98bf20baa8 | Practice tab, lessons |
| Icon / star | 65:118 | 7f043a25d333973ac89c90ee6a07eb26b520fddb | Plans tab, premium |
| Icon / user | 65:124 | 9e81dc8ee721475387787f6a69b01ca965af39c7 | Profile tab, personal info |
| Icon / bell | 65:148 | 320e96f9a610f3beb0f422dcf625acf8de73c1c1 | Notifications |
| Icon / chart | 65:113 | 58a433d8b020e03a9a95e1915466fa67323f9a20 | Progress, stats |
| Icon / target | 65:163 | 058bc88da3c97c9c39794454e49a9e4792c7a8d8 | Target score, goals |
| Icon / clock | 65:130 | 75fa57fe1ee3e95065deebba579f946534b971df | Timer, duration |
| Icon / calendar | 65:156 | c275705c0ac7446717b337889b554d0966cd9e15 | Test date |
| Icon / flame | 65:135 | f702bc9b52a4c268a301e32e887e3f045d19d10d | Streak |
| Icon / mail | 65:21 | 8d8c0bf8b08935113e1a8b284c8eb4849fdeacf6 | Email field |
| Icon / lock | 65:27 | 10ed0d429f6654edbd9247cb9b8d846bc2f55e63 | Password field |
| Icon / eye | 65:33 | 5b42f4f00f5002c686208e9d3ee43b7d6dab358a | Show password |
| Icon / search | 65:47 | 540d9f7fe2769869b23a986cbf3a3a83d829fca2 | Search |
| Icon / check | 65:52 | eb74c95a9e63959509be23b0d61f0569b235a849 | Done, selected |
| Icon / check-circle | 65:86 | 585b6a153c1520ef6940959aad205dd091e10e66 | Success |
| Icon / alert-circle | 65:80 | 48a43c3ecea2373120567ed1f49bf486dcd4962e | Error, warning |
| Icon / info | 65:93 | b44a383729f90affc8afb16829ccd8adb21433ed | Info |
| Icon / x | 65:73 | 168898340c16e4b06a33ad4bad6e346adb382911 | Close, clear |
| Icon / chevron-left | 65:62 | da6a36ffdf8b0b17f0b36058558198914a7a2fe3 | Back (inside App bar Nested) |
| Icon / chevron-right | 65:67 | a88addffdf547fbec660a7f9064eee25041d8cd3 | Row disclosure |
| Icon / chevron-down | 65:57 | bc92a723b337c6e8b5cb1d00b70db7d5d8ffce33 | Dropdown |
| Icon / arrow-right | 65:179 | 782e58cb96edc10bd83e8245adb3788ee3f798be | Button trailing icon |
| Icon / loader | 65:173 | b0f652e68456d021aa39a0e47df6e5e7acdd3b67 | Inside Spinner only |
| Icon / log-out | 65:142 | 39c854001756c80a3306adedb840df19e5372303 | Sign out |

Not available (archived): eye-off, flag, plus, settings, apple, globe, rotate-ccw.
If a screen needs one of these (e.g. "settings" gear), say it is missing and use the closest
existing icon only if the meaning still holds; otherwise leave the slot out and report it.
Icon-only tap targets must sit in a 44 × 44 frame (`size/touch-min`).
