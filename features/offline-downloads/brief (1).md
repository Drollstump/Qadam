# Offline downloads

Version 1 · 2026-12-19 · Asset Kuanyshkaliyev

## Problem
A student preparing for the SAT often has time to practise where the internet is weak or costly:
on the bus, at a relative's house, on a phone with little mobile data. Qadam needs the internet for
every question, so the student skips practice that day.

## Goal and metric
The student downloads a module on Wi-Fi, practises without the internet, and the answers reach the
account when the phone is back online. Metric: share of active students who practise on 5+ days a
week (goes up); secondary: share of offline answers that sync within 24 hours.

## Decisions
- **Direction:** download whole modules (video lessons + questions) in the mobile app (chosen over single questions: a module
  is one tap and covers a week of practice).
- **Who uses it and why:** students who practise in the Qadam app on a phone with weak or costly
  internet; they want to keep their streak without mobile data.
- **What it does:**
  - "Download module" on the module screen. By default downloads only on Wi-Fi; on mobile data the
    student sees "Waiting for Wi-Fi" and can tap "Download on mobile data".
  - Downloads lives in Profile › Downloads: list of modules, size, storage bar, a "Remove" button on every module and "Remove all downloads".
  - Offline practice works like normal practice; an "Offline" badge shows, answers are saved on
    the phone.
  - When the phone is back online, answers sync by themselves; if two devices answered the same
    question, the latest answer wins and nothing is lost.
- **Limits:** mobile app only. On the web there is no offline: the web shows what is downloaded on
  the phone and lets the student remove it. Downloaded modules stay open for 30 days without the
  internet; after that the app must go online once to check the subscription. A module is about
  48 MB; up to 1 GB for Qadam.
- **States:** empty — no downloads yet (B1); loading — download progress (A2) and syncing (D1);
  error — not enough space (A5), download interrupted (B3), access paused (C2), sync failed (D3).

## Platforms and themes
Mobile app (375 × 812) and web (1440 × 1024). One theme (light). UI language: English.
Web shows only A1, B1, B2 and D2 (see the Platforms column).

## Flows
### A · Download a module
1. Opens a module and taps "Download module" (A1).
2. No Wi-Fi and mobile data not allowed: sees "Waiting for Wi-Fi" (A4) and taps "Download on mobile data".
3. Sees the download progress (A2).
4. Enough space: "Downloaded" (A3). Not enough space: "Not enough space" (A5).

### B · Manage downloads
1. Opens Profile › Downloads. No downloads: empty state (B1).
2. Has downloads: list with sizes and storage bar, can remove a module (B2).
3. A download stopped: the module shows "Download interrupted" with "Try again" (B3).

### C · Study offline
1. Opens a downloaded lesson with no internet. Subscription checked in the last 30 days: practice
   works with the "Offline" badge (C1).
2. Not checked for over 30 days: "Connect to keep studying" (C2).

### D · Sync progress
1. The phone is back online: "Syncing 18 answers" (D1).
2. Sync finished: "All answers synced" (D2). Sync failed: "Couldn't sync, answers are kept on this phone" (D3).

## Screens
| Code | Screen | When we show it (user action) | What's on it | States | Platforms |
|---|---|---|---|---|---|
| A1 | Module | opened Practice › Algebra module | module, 6 video lessons + 60 questions, size 48 MB, "Download module" (web: video plays online, "Downloads work in the app") | default | mobile, web |
| A2 | Downloading | tapped Download module | progress bar 50%, "3 of 6 lessons", "Cancel" | loading | mobile |
| A3 | Downloaded | waited, the download finished | success alert, "Available offline", "Start practice" | success | mobile |
| A4 | Waiting for Wi-Fi | tapped Download module without Wi-Fi | alert "Waiting for Wi-Fi", "Download on mobile data" | warning | mobile |
| A5 | Not enough space | waited, storage ran out | error alert "Not enough space · needs 24 MB more, 20 MB free", "Manage downloads" | error | mobile |
| B1 | Downloads empty | opened Profile › Downloads with no downloads | empty state, "Browse modules" | empty | mobile, web |
| B2 | Downloads | downloaded a module | storage bar, "Downloaded video lessons", every module with its own "Remove" button, "Remove all downloads" | default | mobile, web |
| B3 | Download interrupted | came back after the download stopped | error alert "Download interrupted" (2 of 5 video lessons), "Try again", "Remove" | error | mobile |
| C1 | Offline practice | opened a lesson with no internet | "Offline" badge, video player (3:40 / 8:12, downloaded), "Saved on this phone", "Start 10 questions" | default | mobile |
| C2 | Access paused | opened a lesson offline after 30 days | warning alert "Connect to keep studying", "Try again" | error | mobile |
| D1 | Syncing | connected to the internet | info alert "Syncing 18 answers", progress | loading | mobile |
| D2 | Synced | waited, sync finished | success alert "All answers synced", stats (18 answers, streak 8 days) | success | mobile, web |
| D3 | Sync failed | waited, sync failed | error alert "Couldn't sync", 6 of 18 synced, 12 kept on the phone, "Try again" | error | mobile |

## Rules and constraints
- Download only on Wi-Fi by default; mobile data needs one tap.
- Downloaded modules work offline for 30 days; then one online check.
- Sync conflict: the latest answer wins; nothing is deleted.
- A downloaded module stays on the phone until the student removes it: Profile › Downloads › "Remove" on a module, or "Remove all downloads"; also from the web (frees space when the phone is next online). After 30 days offline it is paused, not deleted. Answers stay in the account after removing.
- On the web video lessons play online only.
- Example data: student Aruzhan, module "Algebra: linear equations" (6 video lessons of about 8 min + 60 questions, 48 MB),
  Qadam uses 144 MB, 1.2 GB free; 18 answers to sync; streak 8 days.

## Open questions
| # | Question | Who decides |
|---|---|---|
| 1 | Is offline part of the Free plan or Premium only? | product owner |
| 2 | Should downloads include video explanations (bigger size)? | content team |

## Flowchart
FigJam: "Qadam — Offline downloads flow" (frames A–D) — https://www.figma.com/board/M765j88SOv0kLKFiEu2Uef?node-id=26-190

## Figma
Page **Flows**: sections «Offline downloads — mobile» (https://www.figma.com/design/bBLsPYQ6Uo7IGUbWL72BNW?node-id=2102-1827)
and «Offline downloads — web» (https://www.figma.com/design/bBLsPYQ6Uo7IGUbWL72BNW?node-id=2103-2394).

## Cross-check
| Code | In brief | On flowchart | Figma mobile | Figma web |
|---|---|---|---|---|
| A1 | ✓ | ✓ | ✓ | ✓ |
| A2 | ✓ | ✓ | ✓ | — (mobile only) |
| A3 | ✓ | ✓ | ✓ | — (mobile only) |
| A4 | ✓ | ✓ | ✓ | — (mobile only) |
| A5 | ✓ | ✓ | ✓ | — (mobile only) |
| B1 | ✓ | ✓ | ✓ | ✓ |
| B2 | ✓ | ✓ | ✓ | ✓ |
| B3 | ✓ | ✓ | ✓ | — (mobile only) |
| C1 | ✓ | ✓ | ✓ | — (mobile only) |
| C2 | ✓ | ✓ | ✓ | — (mobile only) |
| D1 | ✓ | ✓ | ✓ | — (mobile only) |
| D2 | ✓ | ✓ | ✓ | ✓ |
| D3 | ✓ | ✓ | ✓ | — (mobile only) |
