# Study reminder

Version 1 · 2026-12-19 · Asset Kuanyshkaliyev (rehearsal run before the final)

## Problem
A student preparing for the SAT practises well for a few days and then skips
days. Today they rely on their own memory; Qadam only shows the streak after
they open the app, when the day may already be lost.

## Goal and metric
The student gets one reminder a day at the time they chose, and the reminder
opens a short warm-up in one tap. Metric: share of students with a reminder on
who practise on at least 5 days a week (goes up).

## Decisions
- **Direction:** a daily reminder at a chosen time that opens a 5-question
  warm-up directly (chosen over streak-loss warnings and a weekly email digest:
  it removes the step "open the app and find what to do").
- **Who uses it and why:** a student who already studies in Qadam and misses
  days; they want a nudge at a time that suits them.
- **What it does:** in Profile › Reminders the student picks a time and turns
  the reminder on; every day at that time a notification arrives; tapping it
  opens today's warm-up of 5 questions.
- **Limits:** one reminder a day; time chosen from a list in 30-minute steps;
  no reminder if the device or browser blocks notifications; the warm-up is
  always 5 questions.
- **States:** empty = no reminder yet (A1); loading = saving shows the button's
  loading state on A1, the warm-up shows a skeleton (B1); error = notifications
  blocked (A3), warm-up failed to load (B3).

## Platforms and themes
Mobile app (375 × 812) and web (1440 × 1024). One theme (light). UI language: English.
On web the reminder is a browser notification.

## Flows
### A · Turn on reminder
1. The student opens Profile › Reminders and sees "No reminder yet" (A1).
2. Chooses a time (default 19:00) and taps "Turn on reminder"; the button shows loading.
3. Notifications allowed → "Reminder is on" with the time and "Change time" (A2).
4. Notifications blocked → an error with how to allow them and "Try again" (A3).

### B · Practise from the reminder
1. At the chosen time the notification "Time for today's warm-up" arrives.
2. The student taps it; the warm-up loads (skeleton, B1).
3. Loaded → "Today's warm-up · 5 questions" with "Start warm-up" (B2).
4. Failed → an error with "Try again" (B3).

## Screens
| Code | Screen | When we show it (user action) | What's on it | States | Platforms |
|---|---|---|---|---|---|
| A1 | Reminders | opened Profile › Reminders | empty state "No reminder yet", time dropdown, "Turn on reminder" | empty; loading on the button | mobile, web |
| A2 | Reminder on | tapped Turn on reminder, notifications allowed | success alert "Reminder is on", time 19:00, "Change time", "Turn off" | success | mobile, web |
| A3 | Notifications blocked | tapped Turn on reminder, notifications blocked | error alert with how to allow notifications, "Try again" | error | mobile, web |
| B1 | Loading warm-up | tapped the reminder | skeleton of the warm-up card | loading | mobile, web |
| B2 | Today's warm-up | waited, warm-up loaded | 5 questions · about 5 min, streak badge, "Start warm-up" | default | mobile, web |
| B3 | Warm-up failed | waited, warm-up failed to load | error alert, "Try again" | error | mobile, web |

## Rules and constraints
- One reminder a day; time list from 06:00 to 23:30 in 30-minute steps; default 19:00.
- Warm-up: 5 questions, about 5 minutes.
- Error copy A3: "Notifications are blocked. Allow them in your device settings, then try again."
- Error copy B3: "We couldn't load your warm-up. Check your connection and try again."

## Open questions
| # | Question | Who decides |
|---|---|---|
| 1 | Should the reminder skip days when the student has already practised? | product owner |
| 2 | Do we add an email reminder for students who block notifications? | product owner |

## Flowchart
FigJam: "Qadam — Study reminder flow" (frames «A · Turn on reminder», «B · Practise from the reminder») — https://www.figma.com/board/M765j88SOv0kLKFiEu2Uef?node-id=19-77

## Figma
Page **Flows** in SAT preparation (Copy): sections «Study reminder — mobile» and «Study reminder — web» —
https://www.figma.com/design/bBLsPYQ6Uo7IGUbWL72BNW?node-id=2081-29

## Cross-check
| Code | In brief | On flowchart | Figma mobile | Figma web |
|---|---|---|---|---|
| A1 | ✓ | ✓ | ✓ | ✓ |
| A2 | ✓ | ✓ | ✓ | ✓ |
| A3 | ✓ | ✓ | ✓ | ✓ |
| B1 | ✓ | ✓ | ✓ | ✓ |
| B2 | ✓ | ✓ | ✓ | ✓ |
| B3 | ✓ | ✓ | ✓ | ✓ |
