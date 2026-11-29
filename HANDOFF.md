# Handoff: Phase 4 visual direction decided → write DESIGN.md next
*Written 2026-11-29 at the end of the visual-direction session. Replaces the earlier 2026-11-29 handoff.*

## Where we are
- **Phases 0–3** are done. The paper prototype is still running; its **week-1 read is due around 2026-12-04**.
- **Phase 4:** the visual direction is decided (V-a–V-f). Next is `DESIGN.md`.
- **Git:** all work is on `claude/beautiful-feynman-7be8xx` (pushed). It already contains the previous session's branch. **Not merged into `main` yet.**

## Done in this session (approved 2026-11-29, don't reopen)
- **Specimen board**, rows v1–v7 (versioning rule: never overwrite): `design/font-specimen.html` → https://claude.ai/artifact/BXUdRzAVZFagdy1TGPj117 (private). **v7 at the top is the chosen direction.**
- **Decisions V-a–V-f** (one line each in `project-plan.md` → Decisions):
  - **V-a** Visual reference: *one year* (iOS): pen lettering, doodle icons, one blue ink on grey paper, typewriter body. Not its year-of-dots day grid (X2). Bear and Muse were considered and dropped.
  - **V-b** Bulgarian notes stay. The pen font is for English UI headings only; my own text always uses the body font, which has Cyrillic.
  - **V-c** Heading font: **Patrick Hand**. Body: **IBM Plex Mono** (Cyrillic).
  - **V-d** UI elements = specimen **v5a**: pen-drawn outlines on tappable things; chosen mood circled + ✓ + bold; capture sheet is a torn, taped page; "Pages done" on a paper slip; the idea on an index card with writing lines; moods are small tilted paper cards; **no shadows**.
  - **V-e** Buttons = specimen **v6a**: the main action is a filled rubber stamp, secondary actions are pen-underlined words. **This changes the equal Save/Skip pair** from the pattern research: Skip keeps the same width and 44 px target, but reads lighter.
  - **V-f** On a suggested link, **"Link them" is the primary stamp**, "Not the same" is underlined. **Overrides C4.** Mitigation: Unlink in idea detail (`design/flows.md` F4).

## Tokens and rules already in the specimen (carry into DESIGN.md)
- **Colours (light / dark):**
  - paper `#E4E4E0` / `#17171D`
  - ink `#2A27A6` / `#B8B9F5` (8.5:1 / 9.6:1)
  - secondary ink `#55547F` / `#9C9CC0` (5.6:1 / 6.7:1)
  - ruled lines `#9C9BC4` / `#4A4A7E` (decoration only)
  - sheet `#F3F3EF` / `#24242E`; paper card `#FBFBF8` / `#30303C`; tape is ink at 16% / 22%
- **Type rules:**
  - The pen font is for headings only (h1 about 2.25 em). Buttons, counts, mood words, dates and "Week N, day N" use mono.
  - My own words never use the pen font.
  - Stamp labels: capitals, letter-spacing .14 em, at least 12 px, one or two words. **They wrap at narrow widths ("LINK / THEM"); decide no-wrap or shorter labels.**
- **Shapes and decoration:**
  - Notebook rows are the list dividers, plus a margin line in ink, never red.
  - Pen outlines and loops are drawn by JS (`roughRect`, `roughLoop`, `torn` in the specimen).
  - Tilts switch off at 200% text, and the mood grid becomes a list (P-d).
- **States and focus:**
  - Focus is a dashed ink outline, so it's never mistaken for a pen border.
  - The selected mood is marked by an outline + ✓ + bold, never colour alone.
  - Writing lines in fields use the secondary ink (3:1 boundary rule).
- **Open accessibility note:** in v5a light, the white mood cards nearly vanish on the white sheet. Suggested fix, not yet decided: give the sheet the grey paper colour.

## Next tasks
1. **Around 2026-12-04:** paper-prototype week-1 read (`research/paper-prototype.md`). Update:
   - US-13, US-11, US-27/28, US-05
   - `project-scope.md`
   - `design/flows.md` §2.4
   - fold P-a–P-e into US-01/02 and US-06
   - **also update US-06/P-e for V-e (Skip is now lighter) and the S1b/C4 stories for V-f**
2. **Phase 4: `DESIGN.md`** from v7: colours, type, spacing, components, and do/don't rules for each. Include:
   - the rules from the pattern research: icon + word, never colour alone; no praise; no timed toasts; counts always with their noun
   - the "Tokens and rules" above
   - the avoid list from `project-scope.md`

   It could become a Claude Design "Design System" artifact.
3. **Then:** key screens on the canvas, and the copy work: onboarding lines, the "Week N, day N" line, the before-start line, and mood words. "uneasy" is a placeholder for "restless".

## Waiting for my decision
- The sheet colour fix for the mood cards (see the accessibility note above).
- Whether stamp labels can wrap.

## Environment notes
- Same as before: use the **"Artist-s"** cloud environment.
- Mobbin MCP works.
- Google Fonts (`fonts.googleapis.com`) is reachable here; Playwright screenshots of the specimen work through the proxy.

## First prompt for the new session
> Read HANDOFF.md, then CLAUDE.md, and tell me where we are. If it's 2026-12-04 or later, start with the paper prototype's week-1 read; otherwise start DESIGN.md from specimen v7.
