# Mobbin patterns: onboarding / starting the course (F1)
**Phase 3 input · 2026-11-29 · v1** · iOS, Mobbin. None of these screens is in `persona-walkthrough.md` (Runna and stoic. appear there, but with other screens).
Checked against the avoid list and X1–X5 in `project-scope.md`, and F1 / §2.11 in `design/flows.md`.

## Screens

### 1. Withings Health Mate: "Let's start" program start sheet
[Mobbin](https://mobbin.com/screens/8528f041-a798-4b98-9c62-5a2f4fa85ce4?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/QzfO1f70
- **Borrow:** a short radio list where each option shows its real date under the label ("Today / 18 Feb"), plus an "Other" row that opens the picker: text, not color, carries the choice (X1).
- **Avoid:** "Next Monday (recommended)" as the push. Our default is Today, and we don't nudge a delay (F1 step 2).

### 2. pliability: "When do you want to start your plan?"
[Mobbin](https://mobbin.com/screens/cdfe7481-4401-4d93-bfe7-62a5f6e01e40?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/N1Ja91Dc
- **Borrow:** two large full-width rows (Today preselected, each with its date) and one thumb-zone Continue: one-handed and fast (X5).
- **Avoid:** the progress bar at about 80% that signals a long setup (setup theatre). With 2 screens we need no progress bar. It also offers no past date (S-b).

### 3. Runna: plan start date with Today / Tomorrow / Monday chips + Custom
[Mobbin](https://mobbin.com/screens/14199beb-8ed7-4cc1-8ea9-b12fc9b17171?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/93bTatUx
- **Borrow:** the line "you can change this later" under the question. That fits our Settings correction (F10) and takes pressure off the choice.
- **Avoid:** small pill chips under 44 px and a help "?" icon that only adds things to read (X1, 44 px; setup theatre).

### 4. Equinox+: "Choose a start date" day carousel
[Mobbin](https://mobbin.com/screens/33415aaf-4736-4d22-964c-5372e804fc2e?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/ITTLqp1B
- **Borrow:** one plain line on what the date controls ("your weekly schedule lands on the same weekday"). For us: the check-in falls on the same weekday each week (T1, day 7).
- **Avoid:** a swipe-only horizontal date carousel: hard with a screen reader and one thumb, and it can't reach 12 weeks back (X1, X5, S-b).

### 5. Apple Fitness: "Get Started" with inline "Starts: Today ▾"
[Mobbin](https://mobbin.com/screens/84412bcd-5df2-4e55-a18f-d4a303c766ca?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/NH5Qa8P8
- **Borrow:** the default shown as a sentence you can tap to change ("Starts: Today ▾"). A compact option for screen 2 if Today plus one link is enough.
- **Avoid:** building the whole weekly schedule on the start screen, and the copy "if missed" (setup theatre; "missed" is on the avoid list, X2).

### 6. Telegram: scheduled call "Starts in 1 day, tomorrow at 6:00 PM"
[Mobbin](https://mobbin.com/screens/22459ba2-b4c3-4902-92e2-54db7db6690d?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/VAok0kcF
- **Borrow (before-start state):** the relative time and the absolute date together ("in 3 days · Monday 7 Dec"), plus a "start now" action, so a future date never locks me in (T6).
- **Avoid:** the gradient-filled headline text (contrast risk, X1) and the red "leave" circle as the way out (red valence). Our "Start today instead" is a plain text link.

### 7. stoic.: "Tomorrow's activities will be ready in 9hr 21min 47sec"
[Mobbin](https://mobbin.com/screens/62a9fc87-4ce2-4424-8c7e-6ab5f997b760?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/JtMgddom
- **Borrow:** a calm, mostly empty waiting screen where the + to add something still works (T6: everything works before the start).
- **Avoid:** the ticking seconds countdown and the flame streak counter in the corner (X2, streaks anywhere; pressure). The before-start Today shows a date, never a timer.

### 8. Journal (Apple): "Welcome to Journal"
[Mobbin](https://mobbin.com/screens/5cb2effa-18fe-480e-878d-3b0c9a312d6d?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/SDXHe1dU
- **Borrow:** one screen, three icon + text lines (one of them on privacy: entries can be locked and kept private), one Continue, no account (X3). Close to what Onboarding 1 needs.
- **Avoid:** the line that sells "journaling streaks" (X2). Our three lines: pages stay on paper, the app keeps short notes privately, starting again is normal (C1).

### 9. Life Reset: "Welcome to Life Reset" 66-day program card
[Mobbin](https://mobbin.com/screens/cac90fe3-f3a7-4153-95c1-f95e9563fd8d?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/OSWCU85p
- **Borrow:** the start date printed on a card-like object, which shows the date belongs to my course. Could echo the printed notebook card (US-03).
- **Avoid:** the grid of 66 empty day boxes (a streak calendar that later shows gaps, X2) and asking for my name first (X3, no account and no personal data). The rest of this app's flow is a 12-screen quiz: setup theatre.

### 10. Tonal: "What is your Tonal status?"
[Mobbin](https://mobbin.com/screens/0dc5e059-e8a4-4e11-a0bd-bd6cd20d5814?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp) · image: https://mobbin.com/api/mcp/short/skg9UWyL
- **Borrow:** status options in my own words with one plain subline each. This is the only pattern found for "I'm already part way in", a model for an "I already started" row.
- **Avoid:** it sits under a "Create Account" header (account wall, X3). And the disabled grey Continue with low contrast (X1).

## Takeaways for F1
- **Rows with real dates beat calendars.** The best start screens (Withings, pliability) use 2–3 big rows, each showing its actual date, with the default preselected. For us: **Today** (preselected) · **I already started…** · **A later date…**, the last two opening one picker. This works one-handed and with a screen reader (X1, X5).
- **No app supports a past start date.** Every example only goes forward. The "already started" row (S-b) is our own pattern. Confirm the result in words before Start ("That puts you in week 3, day 4"), and cap the picker at 84 days back.
- **Say what the date controls, and that it can change.** One line each, taken from Equinox+ and Runna: the check-in lands on this weekday every week · you can change it in Settings. That replaces any explainer screen.
- **Before-start Today = a date, not a timer.** Show relative + absolute ("Week 1 begins Monday 7 Dec, in 3 days") and a "Start today instead" link (Telegram). No ticking countdown and no empty day grid (stoic., Life Reset; X2).
- **No progress bar, no quiz, no name.** Every program app wrapped the date in 8–20 screens of goals, profile questions and "your plan is ready". F1 asks for one thing: the date (setup theatre, X3).

## Open questions for the designer
1. On screen 2, should the week/day preview ("week 3, day 4") appear live as I pick a past date, or only as a line above Start? Live is clearer but adds a live region to announce (X1).
2. For a future date: allow any date, or cap it (e.g. 4 weeks ahead) like the 12-week cap backwards?
3. Is Apple Fitness's compact form ("Starts: Today ▾" + Start) enough for screen 2, or do we keep the three-row list? The list is easier to find for the "already started" case; the compact form is faster for the common case.
