# SAT practice

Version 1 · 2026-12-09 · Asset Kuanyshkaliyev

## Problem
A student preparing for the SAT needs short, focused practice on weak
topics. Full practice tests take hours, so they skip practice on busy days.

## Goal and metric
A student can start a short practice set in one click and see what to
fix right after it. Metric: share of students who finish a started set.

## Platforms and themes
Desktop web (1440) first, mobile app later. One theme (light). UI language: English.

## Flows
### A · Start practice
1. The student opens Practice and sees Math preselected.
2. Clicks "Start practice"; the set loads.
3. If loading fails, sees an error with "Try again" and "Back to practice".

### B · Answer questions
1. Sees a question with four options; "Check answer" is disabled.
2. Selects an answer; "Check answer" becomes active.
3. Clicks "Check answer": correct (green + explanation) or incorrect
   (red + right answer + explanation).
4. "Next question" opens the next question (back to B1).
5. When 1 minute is left, a warning banner appears.

### C · Results
1. Clicks "Finish set" and sees the results.
2. Clicks "Review mistakes" to go through wrong answers; "Done" returns to the dashboard.

## Screens
| Code | Screen | When we show it | What's on it | States |
|---|---|---|---|---|
| A1 | Choose practice | opened Practice | subjects, topics, set options, "Start practice" | — |
| A2 | Loading set | clicked "Start practice" | skeleton cards | loading |
| A3 | Set failed to load | the set failed to load | error alert, "Try again", "Back to practice" | error |
| B1 | Question | the set loaded | question, 4 options, timer, question map | default |
| B2 | Answer selected | selected an answer | selected option, active "Check answer" | selected |
| B3 | Correct | clicked "Check answer", answer is right | green option, explanation, "Next question" | success |
| B4 | Incorrect | clicked "Check answer", answer is wrong | red + green options, explanation | error |
| B5 | 1 minute left | 1 minute left on the timer | warning banner above the question | warning |
| C1 | Results | clicked "Finish set" | score, accuracy, predicted SAT, time per question | success |
| C2 | Review mistakes | clicked "Review mistakes" | wrong questions with your and correct answer, "Done" | default |

## Rules and constraints
- Set size: 10 questions (~15 min) or 20 questions (~25 min).
- "Timed, like the real SAT" is on by default.
- Unanswered questions count as wrong when time runs out.

## Open questions
| # | Question | Who decides |
|---|---|---|
| 1 | What happens when the timer reaches 0: auto-finish or a modal? | product owner |
| 2 | Can the student exit mid-set and continue later? | product owner |

## Flowchart
FigJam: "Qadam — SAT practice flow (final)" — https://www.figma.com/board/M765j88SOv0kLKFiEu2Uef
Figma: page "Practice flow" in https://www.figma.com/design/bBLsPYQ6Uo7IGUbWL72BNW
