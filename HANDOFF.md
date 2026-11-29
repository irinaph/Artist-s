# Handoff: Phase 3 done → paper-prototype read, then Phase 4 (UI direction)
*Written 2026-11-29 at the end of the pattern-research session. Replaces the earlier 2026-11-29 handoff.*

## Where we are
- **Phases 0–3** are done. The paper prototype is still running; its week-1 read is due around 2026-12-04.
- **Phase 3 (UX flows)** is complete:
  - `design/flows.md` **v1.0**: the time model T1–T6, flows F1–F10 with F-a–F-d, states S-a–S-d, plus **§1.2 P-a–P-g** from the pattern research
  - the Mobbin pattern research
  - the flow charts in Claude Design
- **Stories:** `research/user-stories.md` v1.3. It doesn't include P-a–P-g yet; see Next tasks.
- **Git:**
  - This session's work is on `claude/sweet-goldberg-j6kdhh` (pushed) and **not merged into `main` yet**. Merge it first, or start the next session from this branch.
  - The `archive`, `research` and `workshop-video` branches are old uploads. Don't merge them.

## Done in this session (approved 2026-11-29, don't reopen)
- **Mobbin pattern research**: 3 parallel researchers, 28 iOS screens, notes in `research/mobbin-patterns/`:
  - `onboarding.md`
  - `checkin-capture.md`
  - `pattern-views.md`
- **The leader's own Insights** (Morning Pages – Daily Journal, App Store screenshots) is the contrast example. The images are in `research/mobbin-patterns/leader-appstore/`.
- **Artifact "Habit App Patterns"**: https://claude.ai/artifact/69maTmdhR2Ky2uhCk2rmGG (private)
- **Flow charts in Claude Design** (13 artboards: the map, course states, the Today slot, F1–F10): https://claude.ai/artifact/PdGorSEu7erqzCNd2GwjmY (private)
  - Every box and arrow can be edited separately.
  - Arrows don't follow a box when it moves, so redraw them after moving one.
- **Decisions P-a–P-g, rationales approved** (logged in `project-plan.md` → Decisions and `design/flows.md` §1.2):
  - **P-a** The "week N, day N" line updates live as the date is picked (polite live region).
  - **P-b** A future start date can be up to 2 weeks ahead.
  - **P-c** Onboarding screen 2 is the compact "Starts: Today ▾". Its menu lists Today · I already started… · A later date…
  - **P-d** Mood options are a 3 × 2 grid of icon + word tiles, each ≥ 44 px at 200% text, or the grid falls back to a list.
  - **P-e** The capture fits in one sheet without scrolling with the keyboard closed. While typing, Save and Skip stay pinned above the keyboard.
  - **P-f** A recurring idea says "came up N times".
  - **P-g** The contrast example is the leader's own Insights, from its App Store screenshots.
- **What the research showed:**
  - No app offers a past start date, and none makes Skip as big as Save. Both are ours to design.
  - Every screen worth borrowing is a plain list with counts that name what they count.
  - The leader charts an AI-assigned mood, marks the days you didn't write, and adds streaks and badges.

## Read these first
1. `CLAUDE.md`, then `checklist.md` (Phase 4)
2. `design/flows.md` (§1.0 map, §1.2 P-a–P-g, §2 states)
3. `project-scope.md` (the avoid list, X1–X5)
4. The "Habit App Patterns" artifact (takeaways per moment)

## Next tasks
1. **Around 2026-12-04:** read the paper prototype's week 1 (`research/paper-prototype.md`), then update:
   - US-13 (threshold), US-11 (14 days), US-27/28, US-05
   - `project-scope.md`
   - the Ideas-tab states in `design/flows.md` §2.4
   - **while there, fold P-a–P-e into the stories:** US-01/02 (start date), US-06 (capture)
2. **Phase 4:** pick ONE visual reference app → `DESIGN.md`. Include the do/don't rules from the patterns research:
   - icon + word, never color-only
   - Save and Skip as an equal pair
   - no praise, no timed toasts
   - counts always with their noun
   - No design system exists on the account yet. `DESIGN.md` could become a Claude Design "Design System" artifact.
3. **Phase 4 copy work:** onboarding lines, the "week N, day N" line, and the before-start line, all in our own words.

## Waiting for my decision
- Nothing open.

## Environment notes
- **This repo has its own cloud environment, "Artist-s"** (personal). It allows:
  - apps.apple.com
  - is1-ssl.mzstatic.com (App Store images)
  - mobbin.com
  - morningpages.app
  - 750words.com
  - www.literati.tools

  Start new sessions for this repo on it. The Default environment blocks the image hosts.
- **Mobbin MCP** works: search_screens and search_flows were tested.
- **Mobbin preview images** (`mobbin.com/api/mcp/short/…`) were blocked under Default and haven't been retried on the new environment. Their links expire about 2026-12-29.
- **Claude Design** works through the Artifact "Design" type.
- **Walkthrough screen previews** are only in https://claude.ai/artifact/LcjnxUEJY4QxoNzEN5xth7 (private).
- **The Phase 5 spike** must check two things:
  - the icon and the QR code open the same saved data
  - the page can call Claude (S1b)

## First prompt for the new session
> Read HANDOFF.md, then CLAUDE.md, and tell me where we are. If it's 2026-12-04 or later, start with the paper prototype's week-1 read; otherwise start Phase 4: help me pick ONE visual reference app for DESIGN.md, using the takeaways in the "Habit App Patterns" artifact.
