# Changelog

## 1.4.0 — 2026-12-09
- Lesson 2 «От идеи до макета»: new skill `qadam-product-brainstorm` (SKILL.md, brief-template.md, flow-rules.md).
- Design skill: new section «Laying out screens: section, lanes, arrows» and `references/arrows.md`
  (arrows are clones of one connector pasted from the FigJam flowchart, attached to screens).
- First end-to-end run: feature `sat-practice` — `features/sat-practice/brief.md`, FigJam flowchart,
  Figma page «Practice flow» (3 lanes, 10 screens A1–C2, 9 arrows).
- Source file moved to **SAT preparation (Copy)** `bBLsPYQ6Uo7IGUbWL72BNW` on Figma for Education:
  pages restructured per lesson 1 (Cover, Read me, Foundations, one page per component group, Product, Archive),
  library **published**; component/icon keys and text/effect style ids updated.

## 1.3.4 — 2026-11-28
- Real Figma build of Sign up: Input helper lives in a frame `Helper` that is hidden except in Error (Text/Search);
  Password always shows a hint. Corrected the rule; noted that layers inside hidden instance frames can't be found.

## 1.3.3 — 2026-11-28
- Real Figma build of the Profile + sign-out dialog screen: found that paint opacity is ignored on
  variable-bound fills (scrim rendered opaque). Dialog recipe now uses a transparent Overlay frame + Scrim
  rectangle with node opacity 0.6. Verified visually.
- Test log: rounds 1–7, 21 screens; rounds 6 and 7 (v1.3.2) 6/6 PASS.

## 1.3.2 — 2026-11-28
- After test round 5 (2/3): heading vs instruction sentence rule on pre-login screens; Alert vs Toast; Alert title from brief words.

## 1.3.1 — 2026-11-28
- After test round 4 (3/3 PASS): chip tap-target rule, structural labels allowed, filter-above-list ordering, Search label rule.

## 1.3.0 — 2026-11-28
- After test round 3: Dialogs section (Scrim auto-layout overlay, Modal FILL + HUG), Profile and Onboarding recipes,
  pre-login with back step rule, Modal / Plan card / Stepper internals, fold budget clarification, mixed-font and
  resize() notes, helper-line text style.

## 1.2.0 — 2026-11-28
- After test round 2: Row/minHeight rule for Switch/Checkbox/Radio, root-screen main action rule, Settings and
  Plans recipes, question feedback after check, Alert/Empty state field mapping, Plan card structure and heights,
  time picker / billing period patterns, empty-page placement, throw on missing layers, more known gaps.

## 1.1.0 — 2026-11-28
- After test round 1: allowed transparent layout / hit frames, raw 0 exception, `layout/home-indicator` token,
  44 px hit frames for Question pills, height budget, screen recipes (sign-in, home, question),
  Helper text and Badge rules, no-invention rule, exact screen-frame build order, known gaps list.

## 1.0.0 — 2026-11-28
- First version. Mobile-first rules for building Qadam screens in Figma.
- Theme color roles, Spacing, Radius, Size (incl. mobile layout) variables.
- Mobile text styles (Mobile/Display, Mobile/Heading/H1–H3, Mobile/Body/M).
- Mobile components: App bar (mobile), Tab bar (mobile).
