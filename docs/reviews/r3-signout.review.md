# Review — Profile / Sign out dialog (r3/signout.md)

## Verdict

**FAIL**: there is one medium defect (Modal height is frozen after `resize`). There are no high defects.

Checked and correct:
- **Brief coverage (A).** Avatar "AS", name, email, "Premium" Badge, "Sign out" button, Modal title, body, "Cancel" and "Sign out" are all present.
- **References (C).** Every node id, variable id, text-style id and variant string matches keys.md / tokens.md exactly:
  - Components: `147:3078 Type=Root`, `147:3059 Active=Profile`, `73:97 Size=L`, `73:111 Tone=Primary`, `66:184 Type=Destructive, State=Default`, `74:830 Type=Destructive`.
  - Text styles: `S:54908f57…,` and `S:e4ad21e7…,`.
  - Variables: `VariableID:137:2907/2909/2893/2894`, `63:44/46/47/48` and `147:2974/2975/2976`.
- **Screen frame.** It follows the exact anatomy order, is placed at max right + 200, and is not at (0,0).
- **Plugin API (D).**
  - Fonts load with "Semi Bold" and `setCurrentPageAsync` is used.
  - Every FILL/HUG is set after `appendChild`.
  - The `setBoundVariableForPaint` result is used as the paint.
  - TEXT props are resolved by `name#id` with `type === 'TEXT'`, and the helper throws when nothing is found.
  - There is no `figma.notify`, and the ids are returned.
- **Layout.** There is a Tab bar and no Action area. The Scrim and the Modal are absolute siblings, so the Scrim's opacity does not fade the dialog.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | medium | D / E | `modal.layoutSizingHorizontal = 'FIXED';` then `modal.resize(358, modal.height);`. The comment says `// center after text changes (height may grow at 358 width)`. `resize()` on an auto-layout frame sets both axes to FIXED, so the height stays at the default 232. The body "You'll need your email and password to sign in again." wraps to more lines at 358 than at 480, so the content overflows: it is clipped, or the buttons spill past the Modal's bottom edge. The centering math then uses a stale height. | SKILL GAP. The skill says "Modal: Width 358, centered on scrim" but gives no sizing code for an absolute Modal. Rule 7 also lists "Modal 480 → also FILL", which is impossible for an absolute child. | In keys.md Modal row / SKILL.md catalog "Confirm / destructive dialog", add: "Modal is ABSOLUTE in the screen: `screen.appendChild(modal); modal.layoutPositioning='ABSOLUTE'; modal.resize(358, modal.height); modal.layoutSizingVertical='HUG';` then set the texts, then center it with `x=(390-w)/2, y=(844-h)/2`." |
| 2 | low | B | Rule 7 says to set the Modal to FILL inside an auto-layout parent. The catalog says "Scrim + Modal (width 358, centered)". The builder followed the catalog, which is reasonable, but the two rules contradict each other. | SKILL GAP | Remove "Modal 480" from Rule 7's FILL list and add: "Exception: Modal and Toast are absolute overlays — fix width 358 (Modal) / HUG (Toast) instead of FILL." |
| 3 | low | D / E | The script assumes the Modal's inner Title/Body text layers stretch with the frame (`setText(modal, 'Body', …)`). If they have fixed widths inside the component, they stay about 432 wide inside a 358 Modal and overflow on the right. This cannot be verified from the references: keys.md only says "`Title`, `Body`, button Labels". | SKILL GAP | Describe the Modal's structure in keys.md: the text layer resize mode (FILL / HEIGHT), the nested Button Types per Modal Type (e.g. Destructive = `Secondary` "Cancel" + `Destructive` confirm), and whether the labels are exposed props. |
| 4 | low | B | `variantOf('66:184', 'Type=Destructive, State=Default')` is used for the profile's own "Sign out" trigger. The catalog row "Delete / sign out → Button Type=Destructive (inside Modal Type=Destructive)" leaves it unclear whether the trigger button behind the dialog should also be Destructive or should be Secondary/Text. The builder's choice is defensible. | SKILL GAP (ambiguous) | In the catalog, add: "The trigger on the underlying screen is Button `Type=Destructive` (FILL, in `Section / Actions`); the confirm in the Modal is its built-in Destructive button." Or state the opposite, but say one. |
| 5 | low | B | `scrim.fills = [paint(V.surfaceInverse)]` matches the skill's Scrim spec. But tokens.md lists `surface/inverse` with the use "Toast" only, so a builder reading only tokens.md might reject it. | SKILL GAP (minor inconsistency) | In tokens.md, change the `surface/inverse` row's "Use for" to "Toast, modal Scrim (opacity 0.6)". |

## Skill improvement suggestions

1. In SKILL.md, under "Confirm / destructive dialog" in the Catalog, add a code snippet:
   - append the Scrim (absolute, 0,0, width/height bound to `layout/mobile-*`, opacity 0.6) and then the Modal;
   - set the Modal to absolute, `resize(358, h)`, then `layoutSizingVertical = 'HUG'`;
   - set the texts;
   - center the Modal last.
2. In SKILL.md Rule 7, remove Modal (and Toast) from the "→ also FILL" list. Add one sentence saying absolute overlays use a fixed 358 width, or HUG for Toast, because FILL is not valid for ABSOLUTE children.
3. In the SKILL.md Build workflow step 3, add: "`resize()` on an auto-layout frame switches both axes to FIXED; re-set `layoutSizingVertical = 'HUG'` (or the hugging axis) afterwards when the content may grow."
4. In the keys.md Modal row, list:
   - its inner layer names;
   - the nested Button Type per Modal Type (Confirm: Secondary + Primary; Destructive: Secondary + Destructive, if that is the real structure);
   - whether Title/Body are FILL + HEIGHT.
5. Add a short "Profile (root)" screen recipe to SKILL.md: App bar Root → `Section / Profile` (Avatar L, name `Mobile/Heading/H1`, email `Body/S` `text/secondary`, status Badge, all centered) → `Section / Actions` (sign-out Button `Type=Destructive`) → Tab bar `Active=Profile`. The overlay state adds Scrim + Modal Destructive.
6. In tokens.md, extend the `surface/inverse` usage to "Toast, Scrim".
