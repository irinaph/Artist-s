# DESIGN.md: Artist's Sketchbook
**Phase 4 · v0.4 draft · 2026-11-29 · source: specimen v10 (`design/font-specimen.html`, top row)**

The visual system for v1. It translates decisions V-a–V-f, P-a–P-g and the avoid list (`project-scope.md`) into tokens, components and rules. Every rule has a reason; the decision code points to `project-plan.md` → Decisions.

> **Status:** draft. No open items. Pinned: choose library icons for calm and heavy (4.5).

---

## 0. The idea in one line
**A notebook page in one blue ink.** Grey paper, pen-lettered headings, a typewriter for everything you read fast or type yourself. Paper is for things you read or write on; ink is for things you tap. No shadows, no colour coding, no praise.

Reference: *one year* (iOS), style only (V-a). We never borrow its year-of-dots day grid (X2).

### Three principles
1. **Paper vs ink.** If you can tap it, it's drawn in ink (an outline, an underline, a stamp). If you read or write on it, it's paper (a sheet, a card, a slip). A screen reader user gets the same split from roles and names, not from looks.
2. **One ink, many weights.** Hierarchy comes from size, weight, the pen font and the filled stamp, never from a second colour.
3. **Calm by default.** Nothing moves, counts down, celebrates or warns in red. The page looks finished when the pages are done.

---

## 1. Colour

### 1.1 Tokens
| Token | Light | Dark | Use | Contrast (on paper) |
|---|---|---|---|---|
| `--paper` | `#E4E4E0` | `#17171D` | Page background | — |
| `--ink` | `#2A27A6` | `#B8B9F5` | All text, icons, outlines, stamp fill | 8.5:1 / 9.6:1 |
| `--ink-soft` | `#55547F` | `#9C9CC0` | Meta text, labels, field writing lines, unselected outlines | 5.6:1 / 6.7:1 |
| `--rule` | `#9C9BC4` | `#4A4A7E` | Notebook rows, margin line, grab handle. **Decoration only** | not required |
| `--sheet` | `#F3F3EF` | `#24242E` | Capture sheet, idea sheet, suggestion card | — |
| `--card` | `#FBFBF8` | `#30303C` | Paper cards: mood cards, the "Pages done" slip, the index card | — |
| `--tape` | ink @ 16% | ink @ 22% | Tape strip on a sheet. Decoration only | not required |
| `--tint` | `#D3D3E6` | `#26264A` | Reserved. Not used in v7 (see 5.3) | — |

Contrast of text on the lighter surfaces (checked 2026-11-29): ink on sheet 9.7:1 · ink on card 10.5:1 / 7.0:1 dark · soft ink on card 6.8:1 / 4.9:1 dark · paper text on the ink stamp 8.5:1 / 9.6:1.

### 1.2 Rules
- **Do** use `--ink` for everything that carries meaning. **Don't** introduce a second hue, not even for errors or success. *Why:* one ink is the reference's identity, and colour is never a carrier of meaning here (X1).
- **Do** use `--ink-soft` for anything that must pass 3:1 as a boundary (field writing lines, outlines of unselected controls). **Don't** use `--rule` for anything you need to see to use the app. *Why:* `--rule` is 2.6:1 on a card and exists to look faint.
- **Don't** use red, green, amber or any valence colour, anywhere, including the margin line (it's ink, not the notebook-red). *Why:* the avoid list: no red states, no colour-coded valence.
- **Do** ship dark mode from the same tokens, following `prefers-color-scheme` with a manual override in Settings. **Don't** design a screen in light only.

---

## 2. Type

### 2.1 Families
| Role | Font | Fallback | Why |
|---|---|---|---|
| **Pen** (headings) | Patrick Hand 400 | `'Segoe Print', cursive` | Reads as pen on paper and stays legible at heading size (V-c) |
| **Typewriter** (everything else) | IBM Plex Mono 400 / 600 | `ui-monospace, Menlo, monospace` | Reads as typed; has Cyrillic for my Bulgarian notes (V-b, X4) |

### 2.2 Scale
Base = body size. Sizes are in `em` so they follow the browser text size.

| Style | Font | Size | Weight | Line height | Used for |
|---|---|---|---|---|---|
| `h1` | Pen | 2.25em | 400 | 1.05 | Screen title (Today, Ideas, Week) |
| `h2` | Pen | 1.5em | 400 | 1.05 | Sheet title ("How did the pages feel?") |
| `h3` | Pen | 1.25em | 400 | 1.05 | Section title on a screen ("Came up more than once") |
| `body` | Mono | 1em | 400 | 1.5 | Text, my ideas and notes, list rows |
| `strong` | Mono | 1em | 600 | 1.5 | "Pages done", the selected mood |
| `meta` | Mono | .86em | 400, `--ink-soft` | 1.5 | Date line, "Week N, day N", counts, field labels |
| `stamp` | Mono | 1em | 600, CAPS, `letter-spacing: .14em` | 1.2 | Primary-action label only |
| `mood` | Mono | .86em | 400; 600 when selected | 1.3 | The word on a mood card (V-k) |

**Base size:** the specimen uses 14 px. **Text fields must be at least 16 px** (iOS Safari zooms the page on focus below that). Build note: set the base to 16 px, or keep 14 px and set fields to 16 px; check both on the phone in Phase 5.

### 2.3 Rules
- **Do** use the pen font for headings only, never smaller than `h3`. **Don't** use it for buttons, counts, dates, mood words or "Week N, day N". *Why:* Patrick Hand's plain I/l and its numbers aren't reliable at small sizes; all numbers stay in mono (V-c).
- **Never** set my own words (ideas, themes, notes) in the pen font, even as a quote or heading. *Why:* the pen font has no Cyrillic, and my words must look like mine, not like UI (V-b).
- **Do** mark Bulgarian text with `lang="bg"` on its element. *Why:* screen readers switch voice; X1.
- **Do** keep stamp labels to one or two words, at least 12 px rendered. **Don't** put a sentence in a stamp.
- **Do** let every text wrap and grow at 200%. **Don't** truncate my ideas with an ellipsis in a list; wrap them.
- **Do** write counts with their noun: "came up 3 times", "5 notes". **Don't** show a bare number, a percentage or a score (P-f; avoid list).

---

## 3. Space, size and shape

### 3.1 Spacing scale (em, follows text size)
| Token | Value | Typical use |
|---|---|---|
| `--s-1` | .25em | Icon to its word inside a control |
| `--s-2` | .4em | Between chips; between a heading and its doodle |
| `--s-3` | .6em | Inside a pair of buttons; between mood cards |
| `--s-4` | .9em | Between blocks inside a sheet |
| `--s-5` | 1.2em | Screen side padding (never below 16 px) |
| `--s-6` | 1.6em | Screen top padding; sheet top padding (room for the tape) |

### 3.2 Sizes
- **Touch target:** every tappable thing is at least **44 × 44 px** at default text size, including chip remove buttons and underlined secondary actions (X1, X5).
- **Phone width first:** design at 360 px; check at 320 px and at 200% text. One column. No horizontal scroll.
- **One-handed:** primary actions sit in the lower half of a sheet. The capture's Save/Skip stay pinned above the keyboard while typing (P-e).

### 3.3 Shape
- **No shadows anywhere** (V-d, v5a). Depth comes from paper colour, tape and torn edges.
- **No rounded "app" cards.** Paper objects have small corners (3–4 px) or a torn edge.
- Pen outlines are drawn, not CSS borders (see 4.1).

---

## 4. Drawing: pen, paper and decoration

### 4.1 Pen strokes (drawn by JS)
Ported from the specimen; each takes a seed so a stroke looks the same on every render.

| Function | Draws | Used on |
|---|---|---|
| `roughRect(w, h, r)` | A rectangle in one pen stroke: bowed sides, uneven corners, a small overshoot | Unselected mood card outline, chip outline (`r = h/2`), the stamp's double border |
| `roughLoop(w, h)` | A loop that goes a little past its start | The selected mood |
| `under` | One underline with a hooked end | Secondary actions |
| `torn(w, h)` | A torn top edge (CSS `clip-path`) | Capture sheet, idea sheet |

- **Do** draw strokes in `currentColor` at 1.8 px, round caps, `aria-hidden="true"`, `pointer-events: none`. Redraw on resize (`ResizeObserver`).
- **Don't** animate a stroke being drawn. *Why:* motion for its own sake; reduced motion (X1).
- **Do** keep a CSS fallback: if JS fails, controls still have a visible 1.5 px solid border in `--ink-soft`.

### 4.2 Paper objects
- **Sheet** (`--sheet`): torn top edge, a strip of tape at the top centre, tilted −3°. Holds the capture, the idea sheet and the suggestion card.
- **Paper card** (`--card`): small corners, tilted ±1.2°. Mood cards.
- **Slip** (`--card`): "Pages done" with its tick and Undo, tilted −0.6°.
- **Index card** (`--card`): the "One idea" field, with writing lines.

### 4.3 Notebook rows
- Lists are notebook rows: the `--rule` line under each row is the divider, so it moves with the text at 200%. One margin line on the left, in `--rule`.
- Each row is at least 44 px tall. A row with a count puts the count on the right in `meta`; at 200% the count drops under the text.

### 4.4 Tilt rule
- **All tilts switch off at 200% text** and under `prefers-reduced-motion: reduce`. *Why:* tilted text is harder to read when it's large or wraps. At 200% the mood grid also becomes a list (P-d).

### 4.5 Doodle icons
- Line doodles, 32 × 32 viewBox, 1.8 px stroke, round caps, `currentColor`, about 1.8em.
- **Hand-drawn, not vector** (V-j, 2026-11-29: the v7 doodles looked too clean). The doodle is designed as a simple path, then redrawn by JS (`sketchIcons` in the specimen):
  - each line is resampled and bent with a slow wobble, scaled to its length so short marks (ticks, hatching) stay readable
  - open lines end with a small overshoot; circles and closed shapes run a little past their start
  - the stroke thickens and thins along its length, like pen pressure
- **Decided: v9, the *Doodle Icons* library** (Khushmeen Sidhu, about 470 icons, drawn by hand; V-j). Mapping: Today Pencil3 · Ideas Bulb · clear Sun · tired Night · restless Wind · curious Question · ✓ Tick · ✕ Cross. The icons are filled outline shapes in `currentColor`.
  - **Gaps:** the set has nothing for calm or heavy. In v9 they are our v8a drawings, which look heavier than the library icons. 📌 Pinned: I choose more suitable icons for both from the library in the next session (`checklist.md`).
  - **Licence:** listed as CC0 on CTAN; confirm on the designer's Gumroad page before the build. Credit the designer anyway.
  - **Don't use** the set's emoji faces (they read the feeling for you) or RainHeavy (a sad rain cloud).
  - Any new icon comes from this set, or is drawn to match it.
- The `sketchIcons` script (v8a/v8b) is kept only for the two gap icons until they are redrawn.
- Same seed, same drawing: an icon never changes shape between renders.
- One doodle next to each screen title (`aria-hidden`). Mood doodles sit above their word.
- **Every icon has a visible word next to it** (pattern research: icon + word, never icon alone). Decorative doodles are `aria-hidden`.

---

## 5. Components

Each component lists its anatomy, states and do/don't rules. States follow `design/flows.md` §2.

### 5.1 Stamp (primary action)
Filled `--ink` block with a hand-drawn double border (`roughRect` outer filled, inner stroke in `--paper`); label in `stamp` style, `--paper` colour. Example: SAVE, LINK THEM.
- **States:** default · focus (dashed outline, see 6.2) · pressed (no animation; the action's result is the feedback) · disabled is not used: if an action isn't available, it isn't shown (see 7).
- **Labels are always one line** (V-h): `white-space: nowrap`. When the pair doesn't fit side by side, it **stacks** into two full-width rows, secondary on top, stamp below, the same order as the code, so focus order matches what you see. The same fallback as the mood grid (P-d). The pair measures its widest label to decide; no fixed breakpoint.
- **Do** use at most **one stamp per view**. *Why:* the stamp is the answer the screen is asking for (V-e).
- **Do** keep the stamp's width equal to its partner's in a pair (see 5.3).

### 5.2 Underlined word (secondary action)
A plain word in mono, ink colour, with the `under` pen stroke. Examples: Skip, Undo, Not the same, They were shorter.
- **Do** give it the same 44 px target as a stamp, and in a pair the **same width** as the stamp. *Why:* Skip is as easy to hit as Save; it only reads lighter (V-e, replaces the equal-looking pair from P-e).
- **Don't** make it smaller text, greyer (`--ink-soft`) or a bare link. It stays full ink.

### 5.3 Pair: stamp + underlined word
Two equal columns: underlined word left, stamp right. Used for Skip / SAVE and Not the same / LINK THEM.
- **Do** keep the order secondary → primary in both code and layout.
- **Do** stack the pair when it doesn't fit (V-h, see 5.1). Cost: one more row in the capture sheet; check P-e (no scrolling with the keyboard closed) at 320 px.
- **On a suggested link** (V-f): LINK THEM is the stamp. **Must ship with Unlink in idea detail** (F4), because a wrong link inflates "came up N times".

### 5.4 Mood card (single choice)
Paper card with a doodle above its word; six in a 3 × 2 grid (P-d). Group has `role="group"` and a name ("Mood"); each card is a button with `aria-pressed`.
- **Selected:** pen loop (`roughLoop`) in `--ink` + tick ✓ in the corner + word in 600. Three cues, none of them colour (X1).
- **Unselected:** a thin pen outline (`roughRect`, 1.5 px) in `--ink-soft`: 6.8:1 light, 4.9:1 dark (V-g). Without it the white cards on the white sheet were 1.07:1; a grey sheet would only have reached 1.23:1. The sheet stays `--sheet`.
- **At 200%:** tilts off, the grid becomes a one-column list, doodle left of the word.
- **Do** show the word on every card, **including "heavy"** (V-i). US-07 says its word names the weight, not a feeling. Fixed in specimen v8.
- **Watch the word length:** "restless" just fits a card at 360 px. Mood words should stay at 8 letters or fewer, or the grid needs to fall back to the list earlier.
- **Don't** order moods from good to bad or use a scale. **Don't** chart moods over time (X2; parked in `ideas.md`).
- **Words:** calm · clear · restless ("uneasy" in v7, "restless" from v8) · tired · curious · heavy. Final wording is Phase 4 copy work.

### 5.5 Theme chip
Pill-shaped pen outline (`roughRect`, `r = h/2`) around the theme word, with a remove button (✕ doodle, 44 × 44 px, name "Remove ‹theme›").
- **Do** show "Themes, up to 2" as a visible label.
- **Do** keep my theme in mono with its own `lang`.

### 5.6 Writing field
No box. Writing lines in `--ink-soft` (3:1 boundary rule) behind the text, line height 1.7em. On an index card for "One idea".
- **Do** give every field a visible label in `meta` above it; a placeholder is never the only label.
- **Do** use at least 16 px text in fields (see 2.2).
- **Don't** add a character counter. *Why:* a count reads as a target (avoid list).

### 5.7 Sheet (capture, idea, suggestion)
Torn, taped paper on the screen (4.2). Opens from the bottom.
- **Do** fit the capture on one screen with the keyboard closed; with it open, Save/Skip stay pinned above it (P-e).
- **Do** let the user leave by Skip, the system back gesture or Escape. Leaving never loses "Pages done".
- **Don't** add a close ✕ as the only way out; Skip is the way out.

### 5.8 "Pages done" slip
Paper slip with a tick doodle, "Pages done" in 600, and an Undo underlined word. Has `role="status"`; the change is announced politely.
- **Do** keep Undo on screen until I leave Today (X1: no timed toasts).
- **Don't** add a streak, a count of days, a date grid or a celebration. Ever (X2).

### 5.9 Notebook list
See 4.3. Used for "Came up more than once", Themes, All ideas, the 12 weeks.
- Rows show my text in body, and in `meta`: the count with its noun and the last date ("came up 3 times · last 29 Nov").
- **Don't** add "most missed", percentages or empty-day markers (avoid list).

### 5.10 Meta line
"Sun 29 Nov · Week 1, day 3" at the top of Today; "Week 1, day 3" elsewhere. Mono, `meta` style. Before the start date it shows the before-start line instead (copy work). On onboarding it updates live as the date is picked, in a polite live region (P-a).

### 5.11 Screen title
`h1` in the pen font plus one doodle. One `h1` per screen.

---

## 6. Interaction and accessibility

### 6.1 Baseline (X1)
WCAG 2.2 AA · 44 px targets · works at 200% text and 320 px · full keyboard and screen reader use · `lang="bg"` on Bulgarian text · dark mode · reduced motion respected.

### 6.2 Focus
- **Dashed** 2 px `--ink` outline, offset 4 px. *Why:* pen outlines are solid and wobbly; dashed can never be mistaken for one.
- Focus moves into a sheet when it opens and back to the control that opened it when it closes.

### 6.3 Feedback
- **Do** confirm with a change on the page plus a polite live-region announcement ("Pages done. Undo available.").
- **Don't** use timed toasts, snackbars, confetti, sounds or vibration.
- **Don't** praise after input ("Great job!", "Keep it up!"). The page simply looks finished (avoid list).

### 6.4 Motion
- Only colour/border transitions up to 120 ms, and only under `prefers-reduced-motion: no-preference`. No drawn-in strokes, no sliding counters, no bouncing.
- A sheet may slide up (≤ 200 ms) under `no-preference`; under `reduce` it appears in place.

---

## 7. States
The full list per screen is in `design/flows.md` §2. Visual rules for the shared ones:
- **Empty:** a plain sentence in body text and, if there is one, one action. No illustration of a sad notebook, no "Nothing here yet!" cheerfulness.
- **Not available yet** (e.g. patterns before there are enough captures, US-13): say what will appear and when in plain words; show the "so far" list. Never a locked or greyed-out control.
- **Error / saving failed:** one plain sentence in ink, next to the thing that failed, with a retry. No red, no icon-only warning.
- **Loading:** usually none (local data). If needed, a line of meta text; no spinner animation under reduced motion.

---

## 8. Never (the avoid list, applied to the UI)
From `project-scope.md`, research and decisions. If a design needs one of these, stop and raise it.
- An account or login wall; setup theatre (onboarding is ≤ 2 screens, F1).
- Praise after input; affirmations; AI interpretation, summaries or plans.
- Streaks, day counts, gap counts, calendars of done/not-done days, completion rates, scores, targets, "most missed".
- The words lost, missed, relapsed, repair, freeze, broken.
- Colour-only meaning; red or any valence colour; a mood timeline or mood chart.
- A Skip that's smaller or harder to hit than Save.
- Timed toasts, badges, confetti, sounds.
- Text from *The Artist's Way* (task lists, check-in questions, quotes, week-theme names).

---

## 9. Implementation notes for Phase 5
- Tokens as CSS custom properties on `:root`, dark values under `prefers-color-scheme: dark` and a `[data-theme]` override.
- Fonts from Google Fonts with `display=swap`; Patrick Hand + IBM Plex Mono 400/600 (Cyrillic subset for Mono).
- Pen strokes and icons: port `roughRect`, `roughLoop`, `torn`, `under`, `sketchIcons` and `fitPairs` from `design/font-specimen.html` (the `<script>` at the end). Seeded RNG per element.
- The 200% switch (tilts off, grids to lists, pairs stack) should key off available width in `em` (a container query), not a fixed px breakpoint, so it also catches 320 px at 150%.

---

## Changelog
- **v0.4 (2026-11-29):** decided V-j = v9 (Doodle Icons) and V-k (mood words at .86em, specimen v10).
- **v0.3 (2026-11-29):** specimen v9 adds the Doodle Icons library as a third icon option (4.5).
- **v0.2 (2026-11-29):** decided V-g (pen outline on unselected mood cards), V-h (labels one line; pairs stack), V-i ("heavy" shows its word), V-j (hand-drawn icons). Open: ⚑ v8a vs v8b (4.5).
- **v0.1 (2026-11-29):** first draft from specimen v7. Open: ⚑ stamp label wrap (5.1), ⚑ unselected mood cards (5.4). Flagged: "heavy" needs its word (5.4).
