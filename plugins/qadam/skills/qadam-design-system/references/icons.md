# Qadam — icons

One style: **outline, 24 × 24 frame, 2 px stroke**, color bound to an `icon/*` variable.
Names: `Icon / <name>`. Insert: `(await figma.getNodeByIdAsync(ID)).createInstance()`.
Recolor an instance: for each VECTOR child named `stroke`, set `strokes` bound to an `icon/*` variable
(e.g. `icon/muted` for inactive, `icon/brand` for active, `icon/on-accent` on accent fills). Never use raw hex.

| Icon | id | key | Typical use |
|---|---|---|---|
| Icon / home | 65:99 | 4a3f8ae33873f7b7513f5bece81c7135f9b60bb3 | Home tab |
| Icon / book | 65:105 | ed382c90e164ae402e25540c1a697fd2f0dc3c1c | Practice tab, lessons |
| Icon / star | 65:118 | 4c71c5f11c4996dbf60e353752f376a7dcd2d53a | Plans tab, premium |
| Icon / user | 65:124 | d88ade327d4fc8f79c85be8af6a35bab5fbd02f5 | Profile tab, personal info |
| Icon / bell | 65:148 | 1e980f90c87ee1600109bd322a94384f40250593 | Notifications |
| Icon / chart | 65:113 | 60811ad880ec87989b1d02bf7f9c6cdd92826cc6 | Progress, stats |
| Icon / target | 65:163 | 8b7c31109adedff92a56e1f6d04fd16bbbb12af9 | Target score, goals |
| Icon / clock | 65:130 | d41e29c4638fc87903eee55a72116b7eb3c200a3 | Timer, duration |
| Icon / calendar | 65:156 | 05451324471a4e449d332f47e0518555bbc53ffa | Test date |
| Icon / flame | 65:135 | c3b1223f9e64a96c32b282a91c02e1d0d683b3ea | Streak |
| Icon / mail | 65:21 | 1fab39df7ddd74aff9254a876925ed80749c466a | Email field |
| Icon / lock | 65:27 | a4b62fda035da7c4d19ba794df0720017bedfc79 | Password field |
| Icon / eye | 65:33 | 3b21a1af5bf78b5ad4428fa56f60e6e09bec1b9e | Show password |
| Icon / search | 65:47 | 6c3fd4040b32c0f31ce6b22f7f7c52cd4d4003f6 | Search |
| Icon / check | 65:52 | 562588b7ccba69b301fb3feee6de57ace2b0a8b3 | Done, selected |
| Icon / check-circle | 65:86 | 9051fae8efd5679b01dcb9a74cef0a2ee5ec01ca | Success |
| Icon / alert-circle | 65:80 | 3eca3c577fe917ab064998d15f0dc76c26544af4 | Error, warning |
| Icon / info | 65:93 | 8571da07eea0a862beba628ded7b0e4d9b86e4c6 | Info |
| Icon / x | 65:73 | 2c655707beaee7cbf326e8cffe71b05c344014d3 | Close, clear |
| Icon / chevron-left | 65:62 | c90e59bed79064a1426586c0b1cf0e34620d7600 | Back (inside App bar Nested) |
| Icon / chevron-right | 65:67 | c47781f102f0cc508261b3e58b8c256abf8d431a | Row disclosure |
| Icon / chevron-down | 65:57 | 3eb6f82ac3480c1ee58132d35de71dbc4b58409b | Dropdown |
| Icon / arrow-right | 65:179 | 98b96b058e93e0e2934d4091f729bd087a2cac6e | Button trailing icon |
| Icon / loader | 65:173 | c42ff03d0a75ce59dc80e597be8e16ff3140ea95 | Inside Spinner only |
| Icon / log-out | 65:142 | e46b7f26c2aefa455c78371fc93e3473843720c9 | Sign out |

Not available (archived): eye-off, flag, plus, settings, apple, globe, rotate-ccw.
If a screen needs one of these (e.g. "settings" gear), say it is missing and use the closest
existing icon only if the meaning still holds; otherwise leave the slot out and report it.
Icon-only tap targets must sit in a 44 × 44 frame (`size/touch-min`).
