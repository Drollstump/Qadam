# Offline downloads

Version 1 · 2026-12-19 · Dilnaz Urbayeva

## Problem
A student preparing for the SAT often has time to practise where the internet is weak or costly:
on the bus, at a relative's house, on a phone with little mobile data. Qadam needs the internet for
every question, so the student skips practice that day.

## Goal and metric
The student downloads a module on Wi-Fi, practises without the internet, and the answers reach the
account when the phone is back online. Metric: share of active students who practise on 5+ days a
week (goes up); secondary: share of offline answers that sync within 24 hours.

## Decisions
- **Direction:** download whole modules in the mobile app (chosen over single questions: a module
  is one tap and covers a week of practice).
- **Who uses it and why:** students who practise in the Qadam app on a phone with weak or costly
  internet; they want to keep their streak without mobile data.
- **What it does:**
  - "Download module" on the module screen. By default downloads only on Wi-Fi; on mobile data the
    student sees "Waiting for Wi-Fi" and can tap "Download on mobile data".
  - Downloads lives in Profile › Downloads: list of modules, size, storage bar, "Remove".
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
4. Enough
