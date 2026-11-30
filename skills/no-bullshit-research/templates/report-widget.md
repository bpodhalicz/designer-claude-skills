# Report as cards (inline HTML widget)

Use when the app can render an inline HTML widget (for example a `show_widget` visualizer). Same content and order as the Markdown formats in `SKILL.md`; only the presentation changes. Everything below is a spec, not decoration to improvise on. Read this file in the same run before rendering; never rebuild the layout from memory.

## General

- One widget for the whole report. Outside it: at most one short line before it, and after it only what the widget can't hold (a question to the person).
- Start with a visually hidden `<h2 class="sr-only">` that states the verdict and the counts in one sentence.
- Host tokens only, no hex: `--surface-1`, `--surface-2`, `--border`, `--border-strong`, `--bg-success`, `--bg-warning`, `--bg-danger`, `--bg-accent`, `--bg-neutral`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-warning`, `--text-danger`, `--text-accent`, `--font-voice`, `--font-sans`, `--font-mono`, `--radius`. They work in light and dark mode.
- Two font weights (400, 500), sentence case, minimum font size 11px, no shadows or gradients.
- No emoji in the widget. Labels use the host's outline icon font (Tabler, `<i class="ti ti-…" aria-hidden="true">`) plus a word. Colour is never the only carrier of meaning.
- All words in the widget (card titles, labels, pills, the log) are in the conversation's language. Quotes from sources stay in their original language.
- No tables. Every list is a stack of rows with a fixed left column, so nothing scrolls sideways on a phone.

## Labels

| Label | Pill background / text | Icon | Word (EN / PL) |
|---|---|---|---|
| Verified | `--bg-success` / `--text-success` | `ti-check` | verified / potwierdzone |
| Partial | `--bg-warning` / `--text-warning` | `ti-circle-half-2` | partial / częściowo |
| Inferred | `--bg-accent` / `--text-accent` | `ti-bulb` | inferred / wywnioskowane |
| Unverified | `--bg-neutral` / `--text-secondary` | `ti-help` | unverified / niepotwierdzone |
| Contradicted | `--bg-danger` / `--text-danger` | `ti-x` | contradicted / sprzeczne |
| Counter-evidence search (log) | `--bg-accent` / `--text-accent` | `ti-arrows-exchange` | searched against / szukanie przeciw |
| Failed searches (log) | `--bg-neutral` / `--text-secondary` | `ti-search-off` | failed searches / nieudane |
| Dropped (log) | `--bg-neutral` / `--text-secondary` | `ti-trash` | dropped / odrzucone |

Pill: 12px, weight 500, padding 4px 10px, fully rounded, icon and word with a 5px gap.

The verdict pill in the first card's header uses the traffic light: 🟢 → success colours, `ti-circle-check`, "safe to repeat" / "safe to publish"; 🟡 → warning colours, `ti-alert-triangle`, "repeat with caveats" / "fix N sentences"; 🔴 → danger colours, `ti-alert-octagon`, "don't repeat yet" / "don't publish yet". Translate the words.

## Spacing (don't tighten)

- Cards: `background: var(--surface-2)`, `border: 0.5px solid var(--border)`, `border-radius: 12px`, padding 24px 24px 20px, 16px between cards.
- Card header: title `h2` 18px, weight 500, line-height 1.3, leading icon 20px with a 10px gap; a count or verdict pill right-aligned. 8px below the header to the one-line description.
- Card description ("what this card shows"): 12.5px, `--text-secondary`, line-height 1.5, 20px below it.
- Body text 14px, line-height 1.65. The bottom line in the first card 15.5px, line-height 1.7.
- Rows: 18–20px vertical padding, `0.5px solid var(--border)` hairline above each row. Grid with a fixed left column (120px for verdict rows, 160px for log rows, 32px for source numbers) and a 16px gap.
- Inside a row: a small label (12.5px, `--text-secondary`) 4px above its text; 14px between blocks.
- Quotes (the person's sentence, a source's passage): `--font-voice`, 16px (15px for source passages), line-height 1.55. The person's sentence sits on `--surface-1` with `--radius` corners and padding 12px 14px, 16px below it.
- Source chips: `--font-mono` 11px, `--bg-neutral`, padding 2px 7px, radius 6px, 4px apart, on their own line 8px below the text they back.
- Count tiles: `--bg-neutral`, radius `--radius`, padding 12px 14px, number 22px weight 500, the label pill 8px below it; a responsive grid (min 110px per tile), 10px gap, 20px above and below.

## Cards, Check mode

1. **Check** (icon `ti-shield-check`). Header pill: the verdict. Description: what was checked, in one line. Then the bottom line, the count tiles (verified, partial, contradicted, unverified; add inferred only if non-zero), and the freshness line with `ti-calendar`: checked date, newest and oldest source, topic velocity.
2. **To fix** (icon `ti-pencil`), only if anything isn't verified. Header pill: the count. Description: "What could hurt you after publishing comes first." One row per claim, ordered by importance: left column the verdict pill and, 10px below, the area in a small label (dates, numbers, law, product…); right column the person's sentence as a quote, then "What the sources say" with source chips, then "Fix" with the corrected sentence in weight 500.
3. **Verified** (icon `ti-circle-check`). Header pill: the count. One compact row per claim: the claim in a few words on the left, its source chips on the right, 12px vertical padding. Under the rows, "Not checkable:" and the items, in one small line.
4. **Sources** (icon `ti-books`). Description: "Click a title to open the page with the passage highlighted." One row per source: number chip, then the title as a link (text-fragment URL where it applies), a small line with organization · date · status pill, then the passage as a voice-font quote. If there are more than 5 sources, show the 5 that back the most important claims and a "+ N more sources" line, then list the rest in the same format after it.
5. **Verification log** (icon `ti-receipt`). Description: "What else was checked and what couldn't be confirmed." One row per log line that has content, with the log pill on the left. The unverified, dropped and counter-evidence rows are always shown; write "none" when empty.

## Cards, Answer mode

1. **Answer** (icon `ti-shield-check`). Header pill: the verdict. Description: the question, quoted. Then the bottom line, count tiles and the freshness line, as in Check mode.
2. **The answer** (icon `ti-message-circle`). The answer itself in short blocks, each with a bold lead-in phrase (weight 500) and 14px between blocks. A claim that isn't verified carries its label pill at the end of its sentence; source chips follow the block.
3. **Sources** and 4. **Verification log**, as in Check mode.

## Before rendering

- [ ] The counts in the tiles match the rows and the log.
- [ ] Every pill has an icon and a word; no emoji anywhere in the widget.
- [ ] Every passage is quoted word for word from the fetched page. If you only have a summary of the page, not its exact words, show no quote: put what the source states in the small line under the title instead, so nothing that looks like a quote is paraphrased.
- [ ] Source numbers run 1, 2, 3… in order of first use, with no gaps.
- [ ] All labels are in the conversation's language.
