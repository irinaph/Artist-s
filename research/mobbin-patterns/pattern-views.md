# Mobbin patterns: pattern and insight views (F4 + Ideas tab)

**Moment:** F4, the Ideas tab: recurring ideas, all ideas, themes, idea detail, linking (manual and opt-in AI pairs), merging themes (`design/flows.md` §1 F4, §2.4, §2.5).
**Checked against:** the avoid list and X1–X5 in `project-scope.md`.
**Method:** 7 Mobbin searches on iOS (journaling insights, the leader by name, tag lists with counts, tag detail, backlinks, merging duplicates). Judged from the screenshots. None of the apps used in `persona-walkthrough.md` (5 Minute Journal, ABY, WHOOP, timespent, Jomo, Insight Timer, How We Feel, stoic., Finch, Cal AI, QUITTR, Alma, Runna, Liven, pillowtalk, Atoms, Oura) is repeated here.

**The market leader is not on Mobbin.** `research/competitors.md` names *Morning Pages – Daily Journal* as the leader (479 ratings; AI emotion and topic insights through OpenAI; green/red/grey mood chart). Two searches, one by name, returned no screens from it. As the contrast example, this file uses **Apple Journal's Insights**, the closest journaling "Insights" screen on Mobbin. It is a **stand-in**, not the leader. If the leader's real Insights screen is needed, it has to come from App Store screenshots.

## Screens

### 1. Apple Journal: Insights (CONTRAST, stand-in for the leader's Insights)
- Mobbin: https://mobbin.com/screens/7cfc6e1a-f787-48e9-9cdc-58d08fe05ed2?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/ztc8CBrw
- **Borrow:** almost nothing. At most, the section headings (Streaks / Stats / Calendar) show that a long screen needs plain labels so a screen reader can jump between sections (X1).
- **Avoid:** a giant "Current Streak 4 Days" hero at the top, then counts of days journaled and words written (X2 streaks, page-day totals; avoid list "streaks anywhere", "proof of practice"), and meaning carried by red/purple tiles (X1 color-only). The page measures how much you wrote and says nothing about what you wrote.

### 2. Ahead: My Mind Map / Signs of Insecurity (CONTRAST)
- Mobbin: https://mobbin.com/screens/a03ee6bd-3b1f-4ed9-b279-78e788532dc9?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/Rvtk9vZf
- **Borrow:** the lower list: a numbered item in plain words with "Noticed 2 times" under it. This is close to our "came up N times" for recurring ideas (US-12, C2).
- **Avoid:** insights locked until "Hit a 7 day streak", with "Streak days logged: 1/7" and a flame counter (X2 streaks, targets; avoid list "streaks anywhere"), and a promise to "uncover your patterns, triggers and personality traits" (avoid list "AI interpretation"; scope "never interprets").

### 3. Letterboxd: Tags list (BORROW)
- Mobbin: https://mobbin.com/screens/9cf6caa2-4911-404f-b15b-b70199d8f022?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/rxY8WrET
- **Borrow:** the plainest possible themes view: one row per tag, the count on the right as a number, a sort control at the top, each row opens its items. This fits "Themes, counted, as context" and the "So far" list (US-13, C2) with no chart.
- **Avoid:** the counts are small grey text on a dark background, and the rows look shorter than 44 px (X1 contrast and 44 px targets, X5). A screen reader would also need "4 lists", not a bare "4".

### 4. Evernote: Tags with search (BORROW)
- Mobbin: https://mobbin.com/screens/53403fb8-216f-438a-8234-a52f637f6c72?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/cfCsuJb3
- **Borrow:** a search field above the tag list and a plain "1 TAG" count line. This is the model for the **Same idea as…** searchable list (F4 step 4) and for finding a theme to merge.
- **Avoid:** the count is in small grey parentheses "(3)" (X1 contrast; read aloud as "open paren 3"). Write "3 notes" instead. The floating add button sits bottom right, fine for a right thumb only (X5).

### 5. Deepstash: ideas list with a source line (BORROW, with care)
- Mobbin: https://mobbin.com/screens/ee1c1350-3785-4b08-bfe7-edcc0ad7ff55?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/J212muQo
- **Borrow:** each idea is a short title with an icon + word context line under it ("On a walk", "Pondering"). This is the pattern for **All ideas** with their source (after pages / after a date / on its own), with the word always next to the icon (C3, X1).
- **Avoid:** popularity numbers ("111 reads", "Saved 1.9k times") and a count in the header. In a private app the only counts should be how often my own idea came up, never reach or performance (avoid list "completion rates and scores").

### 6. Obsidian: Backlinks / Linked mentions (BORROW)
- Mobbin: https://mobbin.com/screens/fe9a1dac-c5a8-472b-9cca-6f91dff4761d?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/70izbfbo
- **Borrow:** a linked note shows the **full original text** it came from, under its own title and count. This matches idea detail: every wording kept in full, each with its own date and context (F4 step 3).
- **Avoid:** the jargon ("Backlinks", "Unlinked mentions"), the side-panel density and the small icon row (X5 one-handed, X1 44 px). Our version is "Same idea as…" and a plain list of wordings, not a graph.

### 7. Klook: Possible duplicate travelers (BORROW the structure, AVOID the weighting)
- Mobbin: https://mobbin.com/screens/07d578ab-cf23-42f8-82ba-cf86585cbffc?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/GkW4zxry
- **Borrow:** the closest match to our **AI pair** (S1b): the system proposes "these may be the same", shows what the merged result would be, and offers confirm **and** a "they're different" answer. Nothing merges until I confirm.
- **Avoid:** the two answers are not equal: a big orange Confirm against an underlined text link for "different" (avoid list "small Skip"; C4 equal cards). The orange warning banner and "We've automatically matched" read as a problem to fix (X2 no judgment). Our **Link** / **Not the same** need the same size and weight.

### 8. Savee: Merge boards (BORROW)
- Mobbin: https://mobbin.com/screens/8e20fdc6-679c-47f1-bad0-a4186f91194f?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/SURVO02Q
- **Borrow:** in one bottom sheet: the target at the top, checkboxes for what joins it, each with its count, and one plain sentence saying what will happen ("Inspiration will become a sub-board of Abstract"). This is the shape for **Merge themes** (US-14): select 2+, pick the name to keep, read the result, confirm.
- **Avoid:** no undo is visible, and the selected state is a small white tick on dark (X1 contrast; state should be stated in text too). Our merge keeps undo on screen (§2.5), not in a timed toast (X1 "no timed toasts").

### 9. Pinterest: Merge sections confirm (CONTRAST)
- Mobbin: https://mobbin.com/screens/a8426b22-11e4-4673-bce0-bac94d0b5724?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/rho17EmN
- **Borrow:** the consequence in one sentence before the action ("all the Pins in Art will move to Videos").
- **Avoid:** a red primary button and "Art will be deleted" with no undo (X1 red valence, avoid list "red valence"). Merging my themes should feel reversible and calm, because it is: we keep originals and offer undo.

## The leader's own Insights (App Store, added 2026-11-29, decision P-g)
*Morning Pages – Daily Journal, iPhone screenshots from its App Store listing (https://apps.apple.com/us/app/morning-pages-daily-journal/id1223874080), saved 2026-11-29 in `leader-appstore/`. These are the publisher's marketing screenshots, kept for private research and the case study's critique. This is the real contrast example; Apple Journal above stays as a second one.*

| Screen | File | Borrow | Avoid |
|---|---|---|---|
| **Insights, month view** | `leader-appstore/02-Insights.jpg` | Section headings with an icon (Mood, Emotions, Topics), so a screen reader can jump between them | A daily mood bar chart (X2 mood timeline) that also marks the days with no entry as grey ticks (it shows the gaps X2 forbids). Emotion bubbles are AI-derived from my words (avoid list: AI interpretation) and colored by emotion. A Day/Week/Month/All switch turns reflection into reporting. |
| **Emotion detail ("Bittersweet")** | `leader-appstore/03-Bittersweet.jpg` | The occurrence row: a date plus my own sentence, opening the entry. That's our idea detail (every wording, dated) | A "98% relevance" score on a feeling (avoid list: scores). A generic definition paragraph the app writes about my feeling (AI interpretation). White text on a yellow-to-blue gradient (X1 contrast). |
| **Profile** | `leader-appstore/05-Profile.jpg` | Nothing | A large "current writing streak" card that praises a record and says to keep going. Total words, longest streak and average writing time (X2 streaks, page-day totals; avoid list: proof of practice, praise after input). |
| **Achievements** | `leader-appstore/07-Achievements.jpg` | Nothing | Badges for number of pages and for streaks, with locked grey ones still to earn (X2 targets, streaks anywhere). |

**What this adds:** the leader's pattern view is a chart of a mood the AI assigned, next to a streak and badges. Ours is a list of ideas I named myself, linked only when I confirm, with no gaps shown. The one thing worth keeping is the occurrence row: a date and my own words.

## Takeaways for F4
- **Lists, not dashboards.** Every borrow example is a plain list: a word, a count with its noun, and a row that opens (Letterboxd, Evernote, Ahead's lower list). Every contrast example puts a streak or a big metric first (Apple Journal, Ahead's top). Recurring ideas → all ideas → themes as three text lists is enough for v1 (C2).
- **Counts only of my own content.** "Came up 3 times" and "5 notes" are fine; reads, words written, days journaled and percentages are not (X2, avoid list). Write the noun after the number so screen readers make sense of it (X1).
- **Keep the original wording visible when grouping.** Obsidian shows the full source text under a link; idea detail should show every wording in full, each with its date, mood word and source, never a summary (scope: AI never summarises).
- **Suggested link = equal answers + a preview.** Klook's duplicate sheet is the right structure for "Possible links", but **Link** and **Not the same** must be equal in size and weight, with no warning colour.
- **Merge = one sheet with a consequence sentence and visible undo.** Savee's layout plus Pinterest's sentence, minus the red button and the missing undo.

## Open questions for the designer
1. The leader's real Insights screen is not on Mobbin. Do you want App Store screenshots of it for the case study, or is the Apple Journal stand-in plus the written description in `competitors.md` enough?
2. Should the count on a recurring idea say "came up 3 times" or list the dates instead ("Nov 3, Nov 9, Nov 20")? Dates add context without turning the number into a score, but they take more room at phone width (X5).
