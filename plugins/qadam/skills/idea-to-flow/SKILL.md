---
name: idea-to-flow
description: "v1.5.0 — Idea to flow for Qadam: turns the decisions agreed after product-brainstorming and grilling into a feature brief (features/<feature>/brief.md: problem, goal and metric, decisions, flows, screen table with codes A1, A2, B1… and platforms) and a FigJam flowchart of screens (one frame per flow, screens as coded rectangles, system checks as uncoded diamonds, every arrow labelled with the user's action). The qadam-design-system skill then builds mobile and web layouts from them. Use after brainstorming or grilling, or when a feature needs a brief, a screen list, a user flow or a flowchart before design. Triggers: idea to flow, brief, flow, user flow, flowchart, screen list, бриф, сценарий, флоу, блок-схема, список экранов."
---

# Idea to flow (Qadam)

You start where grilling ended. You do not brainstorm again and you do not
re-ask what grilling settled. You turn the agreed decisions into two artifacts
for the qadam-design-system skill:

1. `features/<feature>/brief.md`, using `references/brief-template.md`.
2. A flowchart of screens in FigJam, following `references/flow-rules.md`.

`<feature>` is a short kebab-case slug of the feature name (`streak-reminder`).

## Order

1. **Collect the decisions** from this conversation: who uses the feature and
   why, what it does, the limits, every state (empty, loading, error),
   platforms. If something the brief needs is missing, ask, **one question at
   a time**. Never ask again what grilling settled.
2. **Write the flows** step by step: one lane per flow (A, B, C…), main path
   first, branches and states after it.
3. **Make the screen list** with codes (A1, A2, B1…) and platforms.
4. **Show the flows and the screen list** in the chat. Wait for "ok".
5. **Write brief.md.**
6. **Draw the flowchart** in FigJam with `generate_diagram` (load the
   `figma-generate-diagram` skill first). Put the board link in brief.md.
7. **Cross-check** and fill the "Cross-check" table in brief.md: every screen
   in the brief is a rectangle on the flowchart with the same code and name,
   and every rectangle on the flowchart is in the brief. Show the table.

## Hard rules

1. **Don't invent facts:** numbers, limits, prices, copy. No answer from the
   person means an open question in the brief, not a guess.
2. **Screen code = lane letter + step number** (A1, A2, B1), Latin letters.
   One code is one screen in every file: brief, FigJam, Figma mobile, Figma web.
3. **Every state is decided.** For every screen that loads or shows data,
   loading, empty and error are either their own screens with a code (when
   they change the screen) or written in the "States" column of that screen,
   or marked "not needed" with the reason. Nothing is silent.
4. **A transition label is the user's action in their words,** past tense:
   "tapped Start practice", "chose 20 questions". Not "state = loaded".
5. **Short names.** Screen names and lane names: 1–3 words ("Choose practice", "Results");
   "When" actions: up to 6 words. Long names wrap in the Figma labels and push the layout around.
6. **Mobile and web share the codes.** A screen that exists on one platform
   only is marked in the "Platforms" column (`mobile`, `web`, `mobile, web`).
7. **One flowchart frame is one flow** (one lane). Lanes follow the user's path.
8. **No arrows back to earlier screens.** A loop ("Next question" → back to
   B1) is written in the brief and in the screen's "When" line, not drawn: a
   back arrow would cross screens in the Figma section.
9. **Don't build layouts.** That is the qadam-design-system skill's job.

## Qadam context

Qadam is an SAT preparation product: a web platform (desktop 1440) and a
mobile app. Root areas: Home, Practice, Plans, Profile. Interface in English,
prices in ₸. Existing example: `features/sat-practice/brief.md`.
