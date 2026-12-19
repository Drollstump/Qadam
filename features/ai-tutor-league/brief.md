# AI tutor and weekly league

Version 1 · 2026-12-19 · Asset Kuanyshkaliyev

## Problem
A student practising for the SAT gets a question wrong and only sees the right letter, so the same
mistake comes back. Practice also feels lonely: there is no reason to come back tomorrow except
the streak.

## Goal and metric
After a wrong answer the student can ask an AI tutor why, and every correct answer visibly earns
XP that counts in a friendly weekly league. Metric: share of active students who practise on 5+
days a week (goes up); secondary: share of wrong answers followed by "Ask AI tutor".

## Decisions
- **Direction:** an AI tutor that explains a checked answer step by step, plus a weekly league fed
  by XP (chosen over a global leaderboard: 30 students of the same level compete fairly).
- **Who uses it and why:** students who practise in Qadam; the tutor helps them understand
  mistakes, the league gives a reason to practise every day.
- **What it does:**
  - AI tutor is switched on in Profile › Study preferences ("AI tutor"). When it is on, an
    "Ask AI tutor" button appears on every checked question, under "Next".
  - XP after every answer: correct = +10 XP; combo = +2 XP for every correct answer in a row
    after the first (2nd +2, 3rd +4 … up to +10); wrong = 0 XP and the combo resets; a similar
    question solved after the AI tutor = +5 XP; finishing a set = +10 XP.
  - Weekly league: 30 students, leagues Bronze → Silver → Gold → Diamond; XP counts Monday to
    Sunday 23:59; top 10 move up, bottom 5 move down; every Monday starts from 0 XP.
  - The league is opened from the "Weekly league" card on Home (the Tab bar has 4 fixed tabs).
- **Limits:** the tutor explains only the checked question and similar questions; one league per
  student; XP cannot be bought.
- **States:** tutor off (A1) and on (A2); correct (B1), combo (B2), set finished (B3); wrong (C1);
  tutor answer (C2). Loading and error of the tutor answer: shown inside C2 as Skeleton / Alert
  (same screen), not separate screens.

## Platforms and themes
Mobile app (375 × 812) and web (1440 × 1024). One theme (light). UI language: English.

## Flows
### A · Turn on AI tutor
1. Opens Profile › Study preferences; "AI tutor" is off (A1).
2. Switches it on and taps "Save changes"; sees "AI tutor is on" (A2).

### B · Earn XP
1. Answers a question correctly: "+10 XP" (B1).
2. Answers the next ones right in a row: "+10 XP +4 combo" (B2).
3. Finishes the set: XP breakdown and the new league place (B3).

### C · Ask AI tutor
1. Chooses a wrong answer: "0 XP, combo resets" and the "Ask AI tutor" button (C1).
2. Taps "Ask AI tutor": the step-by-step explanation, chips and "Try a similar question" (C2).

### D · Weekly league
1. On Home sees the "Weekly league" card: league, place, XP to the top 3 (D1).
2. Opens the league table (D2).
3. Taps "How XP works" (D3).

## Screens
| Code | Screen | When we show it (user action) | What's on it | States | Platforms |
|---|---|---|---|---|---|
| A1 | Study preferences | opened Profile › Study preferences | switches "Daily reminder" on, "AI tutor" off; "Save changes" | tutor off | mobile, web |
| A2 | AI tutor on | switched AI tutor on and saved | success alert, switch on, "Start practice" | success | mobile, web |
| B1 | Correct answer | answered correctly | answers with the correct one, "Correct · +10 XP", "Next", "Ask AI tutor" | success | mobile, web |
| B2 | Combo | answered 3 in a row correctly | "+10 XP +4 combo", weekly XP progress | success | mobile, web |
| B3 | Set finished | finished the set | XP earned +102, 8/10 correct, XP breakdown, league place #5 | success | mobile, web |
| C1 | Wrong answer | chose a wrong answer | answers with wrong and right, "Not quite · 0 XP", "Ask AI tutor" | error | mobile, web |
| C2 | AI tutor | tapped Ask AI tutor | your answer vs correct, explanation steps, chips, ask field, "Try a similar question" | default | mobile, web |
| D1 | Home | opened Home | greeting, Weekly league card (Gold, #5, 1 216 XP, 64 XP to top 3), AI tutor card | default | mobile, web |
| D2 | Weekly league | tapped Open league | league badge, top 5 table, promotion rule, "Practise to earn XP" | default | mobile, web |
| D3 | How XP works | tapped How XP works | XP table, leagues, weekly reset rule | default | mobile, web |

## Rules and constraints
- XP: correct +10; combo +2 per correct in a row after the first, max +10; wrong 0, combo resets;
  similar question after the tutor +5; set finished +10.
- League: 30 students; top 10 up, bottom 5 down; week ends Sunday 23:59; Monday starts from 0 XP.
- Example data on every screen: student Aruzhan, Gold league, place #5, 1 216 XP this week.

## Open questions
| # | Question | Who decides |
|---|---|---|
| 1 | Does the AI tutor count against the Free plan, or is it Premium only? | product owner |
| 2 | Should a 5th "League" tab be added to the Tab bar component? | design system owner |

## Flowchart
FigJam: "Qadam — AI tutor and league flow" (frames A–D) — https://www.figma.com/board/M765j88SOv0kLKFiEu2Uef?node-id=22-118

## Figma
Page **Flows**: sections «AI tutor and league — mobile» and «AI tutor and league — web» —
https://www.figma.com/design/bBLsPYQ6Uo7IGUbWL72BNW?node-id=2093-638

## Cross-check
| Code | In brief | On flowchart | Figma mobile | Figma web |
|---|---|---|---|---|
| A1 | ✓ | ✓ | ✓ | ✓ |
| A2 | ✓ | ✓ | ✓ | ✓ |
| B1 | ✓ | ✓ | ✓ | ✓ |
| B2 | ✓ | ✓ | ✓ | ✓ |
| B3 | ✓ | ✓ | ✓ | ✓ |
| C1 | ✓ | ✓ | ✓ | ✓ |
| C2 | ✓ | ✓ | ✓ | ✓ |
| D1 | ✓ | ✓ | ✓ | ✓ |
| D2 | ✓ | ✓ | ✓ | ✓ |
| D3 | ✓ | ✓ | ✓ | ✓ |
