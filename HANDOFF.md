# Handoff: DESIGN.md v0.4 + icons decided + copy draft → copy approval, then key screens
*Written 2026-11-29 at the end of the DESIGN.md session. Replaces the earlier 2026-11-29 handoff.*

## Where we are
- **Phases 0–3** are done. The paper prototype is still running; its **week-1 read is due around 2026-12-04**.
- **Phase 4:** `DESIGN.md` v0.4 is drafted with no open items. The specimen is at **v10**. The copy draft `design/copy.md` v0.1 is **waiting for my approval**.
- **Git:** all work is on `claude/festive-mendel-aow0oa` (pushed). It contains `claude/beautiful-feynman-7be8xx` and the earlier branches. **Not merged into `main` yet.**

## Done in this session (approved 2026-11-29, don't reopen)
- **`DESIGN.md`** v0.1 → v0.4: tokens with contrast ratios, type scale, spacing, drawing functions, 11 components with do/don't rules, focus, feedback, states, the avoid list applied to the UI.
- **Specimen rows v8–v10** (https://claude.ai/artifact/BXUdRzAVZFagdy1TGPj117, private; `design/font-specimen.html`):
  - v8: scripted hand-drawn icons (v8a/v8b), outlined mood cards, one-line labels
  - v9: the **Doodle Icons** library (chosen)
  - v10: smaller mood words (chosen)
- **Decisions V-g–V-k** (one line each in `project-plan.md` → Decisions):
  - **V-g** Unselected mood cards get a thin pen outline in the secondary ink (6.8:1 / 4.9:1). A grey sheet only reached 1.23:1.
  - **V-h** Button labels are always one line; a pair that doesn't fit stacks (underlined word on top, stamp below).
  - **V-i** "heavy" shows its word.
  - **V-j** Icons: the **Doodle Icons** library by Khushmeen Sidhu (v9). Mapping in `DESIGN.md` §4.5.
  - **V-k** Mood words at the meta size, .86em.
- **Found and fixed:** specimen v7 showed "heavy" without its word (against US-07).

## Pinned for the next session
- 📌 **I choose icons for calm and heavy from the Doodle Icons library myself.** They're still our own drawings in v10.
  - The paths come from the npm package `doodle-icons` (the build's `index.js`).
  - Render a contact sheet of the candidates in the ink colour, then add a specimen row v11.
  - Not usable: emoji faces (they read the feeling for me), RainHeavy (a sad rain cloud), Tree/Tree2 (org charts).

## Next tasks
1. **Around 2026-12-04:** paper-prototype week-1 read (`research/paper-prototype.md`). Update:
   - US-13, US-11, US-27/28, US-05
   - `project-scope.md`
   - `design/flows.md` §2.4
   - fold P-a–P-e into US-01/02 and US-06
   - US-06/P-e for V-e (Skip is now lighter); the S1b/C4 stories for V-f
   - **flows.md F2 still says the "wordless heavy" and "an equal pair": update for V-e and V-i**
2. **Approve `design/copy.md`** (★ = recommendation per line) → log as K-a, K-b… in Decisions.
3. **Key screens** (the week-1 slice + the comeback), built with the approved copy, as a new board `design/screens.html` in the specimen style:
   - Onboarding 1 and 2 (with the live week line)
   - Today: before start · fresh · Pages done + capture open · after "heavy" · with "Yesterday's pages"
   - Add an idea sheet
   - Ideas: empty · "so far" · with repeats and a suggested link
   - Comeback card on Today
   - Each screen in light and dark, plus a 200% check; versioning rule as before
4. Then: Mobbin reference per screen, playable prototype, fresh-eyes review (`checklist.md` Phase 4).

## Waiting for my decision
- The ★ lines in `design/copy.md`.
- Calm and heavy icons (pinned above).

## Build notes collected for Phase 5
- Text fields at least 16 px (iOS zooms on focus below that).
- Port `roughRect`, `roughLoop`, `torn`, `under`, `fitPairs` and the Doodle Icons paths from the specimen.
- Confirm the Doodle Icons licence on the designer's Gumroad page (listed as CC0 on CTAN).

## Environment notes
- Same as before: use the **"Artist-s"** cloud environment.
- npm and Google Fonts are reachable here. Playwright screenshots of the specimen work (write the script to a file; heredocs in Bash can trip the safety check).

## First prompt for the new session
> Read HANDOFF.md, then CLAUDE.md, and tell me where we are. If it's 2026-12-04 or later, start with the paper prototype's week-1 read; otherwise start with the pinned calm/heavy icons, then the copy approval.
