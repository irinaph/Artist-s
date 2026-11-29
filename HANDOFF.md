# Handoff: Phase 3 (UX flows), flows decided → Mobbin pattern research
*Written 2026-11-29 at the end of the time-model + flows session. Replaces the 2026-11-28 handoff.*

## Where we are
- **Phases 0–2** done (paper prototype still running; its week-1 read doesn't block Phase 3).
- **Phase 3 (UX flows):** `design/flows.md` **v1.0**, all decided:
  - §0 **Time and state model** (T1–T6)
  - §1 **Core flows** F1–F10, the 3-tab map (F-a–F-d)
  - §2 **States per screen** (S-a–S-d)
  - **Open:** the Mobbin pattern research (3 researchers) → artifact "Habit App Patterns".
- **Stories:** `research/user-stories.md` **v1.3** (updated for T1–T6 and S-a–S-d).
- **Git:**
  - `main` contains everything up to `claude/brave-gauss-ueqt2x` (merged 2026-11-28).
  - This session's work is on `claude/beautiful-newton-gtad9h`, pushed; merge into `main` when I decide.
  - The `archive`, `research` and `workshop-video` branches are old uploads that `main` already holds in its folders. Don't merge them; they'd only add duplicate files at the root.

## Done in this session (don't reopen)
- **Paper prototype visual** in Claude Design: https://claude.ai/artifact/GHzSSkA6uX3aDqrkdxD2a3 (private). Three artboards:
  - the margin note
  - five valid margins
  - the end-of-week log
- **T1–T6 (time model):**
  - "pick up" restarts the week I was in from its day 1
  - a new day starts at 4 a.m.
  - activity = anything saved
  - a skipped check-in stays until the next day 7 and covers everything since the last one opened
  - the course-complete look back replaces the week-12 check-in
  - everything works before the start date
  - plus one invitation slot on Today: comeback → course complete → check-in → carried-forward idea
- **F-a–F-d (flows):**
  - tabs Today · Ideas · Week, with Settings inside Week
  - artist dates in the Week tab
  - the capture is a sheet over Today
  - the home-screen and card prompt is one dismissible line on Today
- **S-a–S-d (states):**
  - the carried-forward idea shows as a label, text one tap away
  - the start date can be up to 12 weeks back
  - one "Carry on in week N" card when both comeback choices land on the same week
  - no ✓ before a save is confirmed

All are logged in `project-plan.md` → Decisions.

## Read these first
1. `CLAUDE.md`, then `checklist.md` (Phase 3)
2. `design/flows.md` (§1.0 map, §2 states)
3. `project-scope.md` (the avoid list, constraints)
4. `research/persona-walkthrough.md` (27 Mobbin screens already reviewed: don't repeat them)

## Next tasks
1. **Mobbin pattern research:** 3 parallel researchers, one per moment. Each brings back 6–10 screens with Mobbin links and one line per screen: what to borrow and what to avoid, checked against the avoid list and X1–X5.
   - **onboarding / starting a program:** F1, ≤ 2 screens, start date
   - **one-tap check-in + capture as a sheet:** F2, F3, mood icon + word
   - **pattern and insight views:** F4, text-first, not color-only, linking/merging; the market leader's Insights as the contrast example
   - → artifact **"Habit App Patterns"**. Before starting, check the Mobbin connector is connected; it was listed but untested this session.
2. **Around 2026-12-04:** read the paper prototype's week 1 and update:
   - US-13 (threshold), US-11 (14 days), US-27/28, US-05
   - `project-scope.md`
   - the Ideas-tab states in `design/flows.md` §2.4
3. Then **Phase 4:** pick ONE visual reference app → `DESIGN.md`.

## Waiting for my decision
- Merging `claude/beautiful-newton-gtad9h` into `main`.

## Environment notes
- **Claude Design** works through the Artifact "Design" type. No design system exists on the account yet; `DESIGN.md` in Phase 4 could become one.
- **Walkthrough screen previews** live only in https://claude.ai/artifact/LcjnxUEJY4QxoNzEN5xth7 (private).
- **750words.com** blocks automated visits.
- **The Phase 5 spike** must check that the icon and the QR code open the same saved data, and that the page can call Claude (S1b).

## First prompt for the new session
> Read HANDOFF.md, then CLAUDE.md, and tell me where we are. Then run the Mobbin pattern research: 3 parallel researchers (onboarding, check-in + capture sheet, pattern/insight views) against design/flows.md → artifact "Habit App Patterns".
