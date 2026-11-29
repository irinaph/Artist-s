# Mobbin patterns: one-tap check-in + capture sheet (F2, F3)
**Phase 4 input · 2026-11-29 · iOS** · Moment: "Pages done" tap on Today (F2) and the optional 10 s capture sheet over Today (F2 step 2 / F-c: mood as icon + word, 1–2 themes, one idea). None of the 27 screens from `persona-walkthrough.md` is repeated; Insight Timer, How We Feel and stoic. (the apps already reviewed for the capture moment) were left out completely. Oura appears here with a tag screen, not the weekly screen reviewed before.

Rules checked: avoid list (praise after input · small Skip · color-only or red valence · streaks · AI interpretation) and X1 (AA, never color-only, 44 px, live regions, no timed toasts), X2 (no judgment, no red states), X5 (one-handed).

## Screens

### 1. adidas Running · Feeling picker sheet (after a run)
- Mobbin: https://mobbin.com/screens/45b7dfd8-e215-46c0-a698-ebb07932f179?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/Hb3SV0cr
- **Borrow:** a plain vertical list of outline icon + word rows inside a bottom sheet; each row is a full-width target, and the low option ("Injured") has a hatched icon, so it differs by shape, not color (C3, X1 never color-only).
- **Avoid:** "RESET" and "DONE" are tiny uppercase text links in the sheet header, well under 44 px and far from the thumb (X1 44 px, X5, small Skip).

### 2. Pillow · "How did you feel when you woke up?" sheet
- Mobbin: https://mobbin.com/screens/908bc570-8daa-4222-ab72-6ec70f5e5dae?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/jDCCjli9
- **Borrow:** the date sits under the sheet title, a good model for the "for yesterday" state (title names the day, date not editable); and an "I don't know" row with the same weight as the moods, a wordless way out like our "heavy" mark.
- **Avoid:** there is no Save or Skip at all, only a small X, and a settings toggle ("Mood reporting") lives inside the capture sheet. Keep settings out of the sheet; Skip must be a real button as big as Save (small Skip).

### 3. Calm · "How are you feeling?" sheet over Home
- Mobbin: https://mobbin.com/screens/bc935c1b-4324-47b7-b121-1b82474d8f8d?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/cxlaEw3m
- **Borrow:** a 3 × 2 grid of icon + word tiles fits in the bottom half of the screen, reachable with one thumb, with the home screen still visible above (F-c "Today visible underneath", X5).
- **Avoid:** the only way out is a small X top-left, and the big button is a disabled "Continue", which reads as "you must pick". Our Save is enabled on mood alone and Skip sits next to it at the same size (small Skip, X1 44 px).

### 4. Beli · "How was it?" rating sheet
- Mobbin: https://mobbin.com/screens/d83d975a-fb4b-4228-926b-c05abb656f5a?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/AqgLKZaK
- **Borrow:** only the count: three options, one row, decided in a second. Short choice lists keep the capture near 10 s.
- **Avoid:** the options are green, yellow and red circles with no icon and faint grey labels. Pure color carries the meaning and the low end is red (X1 color-only, X2 red valence).

### 5. Oura · "What's going on?" tag sheet
- Mobbin: https://mobbin.com/screens/268d6262-a98a-4704-a6cb-1b1d25a691db?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/UV9wBeAD
- **Borrow:** the chosen tag appears as a chip with its own × at the top, then a search field, then suggestions. That is the shape of our themes combobox: typed text plus my own past themes, a chosen theme removable in one tap (US-06, X1 combobox).
- **Avoid:** a wall of 30+ stock suggested tags. Ours suggests only my own past themes, stops after two, and shows none on the first capture (§2.2 states); a long wall breaks the 10 s budget.

### 6. Noom · "What might be contributing to your mood?" sheet
- Mobbin: https://mobbin.com/screens/e16aeaf3-10c2-40cd-b1cb-11077e7a4391?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/cNggbrre
- **Borrow:** chips and a free-text field in one sheet, and the main button stays above the keyboard while typing, so Save (and Skip) never disappear behind it (X5).
- **Avoid:** selected chips differ from unselected only by fill color, with no check or outline change (X1 color-only); the question frames the entry as a cause of mood, which leans toward interpretation (not a mental-health tool). Also no Skip.

### 7. Todoist · Task completed with confetti and Undo snackbar
- Mobbin: https://mobbin.com/screens/09f39b7b-c17a-4f87-97e5-4a1af75c3938?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/4p482dDS
- **Borrow:** the Undo is a large labelled control that also says what happened ("Completed"), not an icon alone; close to our "the undo line says what happened" state.
- **Avoid:** confetti plus "Congrats, 1st task completed!" (praise after input, counting firsts); the Undo lives in a snackbar that times out (X1 no timed toasts). Our Undo stays on the button until the day turns over.

### 8. pliability · "Awesome work!" completion screen
- Mobbin: https://mobbin.com/screens/0c76ab03-16fd-4e8f-8609-9f3a90b27da8?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/iEl7LNAz
- **Borrow:** nothing visual; it is the contrast case.
- **Avoid:** the headline praises before anything is saved ("Awesome work!") and the way out ("Discard Activity") is small text under a big white primary button (praise after input, small Skip). It also states the outcome before the save is confirmed (S-d).

### 9. Squarespace · Add product with an image that failed to upload
- Mobbin: https://mobbin.com/screens/ea15b0ff-1880-4826-ba6f-8505c80637f6?utm_source=claude&utm_medium=ai-assistant&utm_source_platform=mcp
- Image: https://mobbin.com/api/mcp/short/6oNr4uhD
- **Borrow:** the failure is shown in place, on the item that failed, with a retry next to it, and every other field keeps its value. This is the shape of our "save failed" state: input kept in the sheet, plain line + Retry, nothing lost (§2.0, S-d).
- **Avoid:** the error is pink-red tint with red text and an unlabelled retry icon (X2 red state, X1 icon without a name for screen readers). Ours: neutral color, the words "Not saved yet" and a "Retry" button with text.

## Takeaways for F2/F3
- **Mood rows, not mood faces.** Use a short list or 3 × 2 grid of outline icon + word (adidas, Calm), with the selected state shown by a check mark and a border change as well as color (fixes Noom and Beli). Include the wordless "heavy" as an icon with an accessible name, the way Pillow treats "I don't know".
- **Save and Skip as one equal pair, pinned above the keyboard.** Every app here hides its way out (X, tiny text link, or nothing). Two same-size buttons side by side at the bottom of the sheet, staying visible while typing (Noom's pinned button), is the clearest gap we can fill.
- **Themes = Oura's chosen-chip-plus-search shape, cut down.** Chosen themes as chips with ×, a combobox fed only by my own past themes, no stock suggestions, and the field stops at two.
- **After tapping, state the fact, never the feeling.** The live region and button say "Pages done ✓" only after the save is confirmed; no confetti, "Congrats", "Awesome" or counts (Todoist, pliability). Undo lives on Today, not in a snackbar.
- **Failure in place.** If the save fails, the sheet stays open with my input and a text "Retry" next to a neutral "Not saved yet" line (Squarespace's shape, without the red).

## Open questions for the designer
1. **Mood layout:** vertical list (adidas, Pillow: bigger rows, easy for screen readers, takes more height) or 3 × 2 grid (Calm: compact, leaves room for themes and idea in the same sheet without scrolling)? Recommendation: grid, if every tile stays ≥ 44 px at 200 % text; otherwise list.
2. **Sheet height:** should the whole capture (mood, themes, idea, Save/Skip) fit in one sheet without scrolling at phone width, or is scrolling acceptable once the keyboard is up? It affects whether Today can still be seen under the sheet (F-c).
