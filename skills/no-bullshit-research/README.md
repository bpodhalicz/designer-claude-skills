# no-bullshit-research

A free Claude skill that checks facts before you send or publish: a post, a deck, a report or another AI's answer, claim by claim. It also answers research questions with sources you can repeat to a client, a team or an audience.

- **Traces every claim** (numbers, dates, quotes, vendor features, what a law requires) to a page Claude actually opened and read, not a search snippet or its training data.
- **Checks your text too:** paste a post, a deck or another AI's answer, and it checks each fact in it, marks what a source contradicts and gives you a corrected sentence.
- **Labels what it couldn't verify** as partial, inferred, unverified or contradicted, with the reason, and drops claims it couldn't source.
- **Searches against itself:** for every key claim it also looks for evidence that it's wrong, and counts two sources as independent only if they don't copy the same original.
- **Shows the proof:** each source comes with the exact passage, the date it was checked, and a link that opens the page with that passage highlighted.
- **Checks dates** against today's date and how fast the topic moves, so a 2024 fact doesn't land in a 2026 answer as if nothing changed.

Every answer opens with a confidence summary (a traffic-light bottom line, label counts and source dates) and ends with a sources table and a verification log.

- **Version:** 2.4.2
- **Languages:** answers in the language you write in
- **License:** MIT, see `LICENSE.md`
- **From:** Hotkeys Supply · hello@hotkeys.supply · more skills at https://hotkeys.supply

## Requirements
- Any Claude plan with skills, including Free, and code execution turned on
  (Settings → Capabilities).
- **Web search turned on in Claude.** Without it the skill can't fetch sources;
  it says so and labels claims as unverified instead of guessing.
- Works in claude.ai (web and desktop) and in Claude Code.

## Install
**claude.ai:** Settings → Capabilities → turn on code execution. Then
Customize → Skills → **+** → Create skill → Upload a skill, and pick
`no-bullshit-research.zip`.

**Claude Code:** unzip into `~/.claude/skills/` so the path is
`~/.claude/skills/no-bullshit-research/SKILL.md`.

## How to use
- `/no-bullshit-research does the EAA require WCAG 2.2?`
- `/no-bullshit-research compare these three analytics vendors, verified facts only`
- `/no-bullshit-research fact-check this post before I publish it: [paste]`
- `/no-bullshit-research check the sources in this ChatGPT answer: [paste]`

A question with 1–3 facts gets a quick answer: the same checks, a shorter report. Larger checks, comparisons and anything "for a client" get the full report. Add "quick" or "full" to choose yourself.

The skill also starts on its own when an answer is headed for a client, a
publication or a decision, or when you ask whether a text holds up. It stays
out of the way for casual questions about one well-known fact.

## What's inside
```
no-bullshit-research/
├── SKILL.md       # triggers, the two modes, the six-stage protocol, output formats, self-audit
├── REFERENCE.md   # situations (laws, statistics, calculations, quotes, sources that disagree), source independence, passage links, red flags
├── EXAMPLES.md    # one worked answer and one real fact-check
├── templates/
│   └── report-widget.md  # card layout for apps that show inline widgets
├── LICENSE.md
└── README.md
```
Claude reads `REFERENCE.md`, `EXAMPLES.md` and the template only when a task needs them.
`README.md` is for people and isn't loaded.

## Good to know
Answers take longer than a plain Claude answer, because every source is opened
before it's cited and key claims are searched against. A paywalled source counts
only as far as its abstract, and the claim it backs is marked partial. When the
skill can't find a source, it says so and lists what it searched, instead of
filling the gap. Passage links highlight the quote in Chrome, Edge and Safari;
other browsers open the page normally.

## What's new in 2.4.2
- Every quoted passage has to back the exact claim next to it (same subject,
  number and period). Facts that only appear in a table get their location
  instead of a quote.

## What's new in 2.4.1
- **What next** can include one option to learn the background, like what WCAG
  or a harmonised standard is, when the answer rests on a specialist term.

## What's new in 2.4.0
- **Worth knowing:** up to 3 related facts that can change what you do with
  the answer (a deadline, an exception, a change on the way), checked like the
  rest.
- **What next:** every report ends with 2–3 next steps for that result, such as
  deepening an unconfirmed claim or getting a paste-ready version.

## What's new in 2.3.0
- **Quick answers** for questions with 1–3 facts: the same verification
  (sources opened, passages, a search for evidence against), a two-card
  report. It switches to the full report when sources disagree or the check
  grows.
- **"Re-check after"** when an answer depends on something scheduled, like a
  standard that isn't in force yet.
- Starts less often: for material headed to a client, a publication or a
  decision, not for every fact in a casual chat.
- Check mode reads attached PDFs, Word files and slides, and points each fix
  to its page or slide.
- Pages behind a login or built by script: uses a browser when the session has
  one, otherwise says so and points to a free official source.
- Offers a plain-text version of a full report to paste into an email or deck.

## What's new in 2.2.0
- **Report as cards** in apps that show inline widgets (claude.ai, Claude
  Desktop): verdict and counts first, then what to fix with a ready sentence,
  verified claims folded into one line each, sources with the quoted passage,
  and the log. Claude Code and plain chat keep the Markdown report.
- **Partial** has its own icon in the cards: a half-filled circle.
- Headings and labels in your language, not only the answer.
- In Check mode only the claims to fix get a full row; verified ones fold into
  one line.
- Several reports of one origin count as one: if the origin can't be opened,
  a key claim stays partial.
- Sources are numbered in order with no gaps; the date checked appears once.

## What's new in 2.1.0
- **Check mode:** fact-checks text you already have, claim by claim, with a
  verdict, what the source says and a corrected sentence for each.
- **New label ❌ Contradicted** for claims a source says something different
  about, or a newer source replaced. Removed claims in the log are now 🗑️ Dropped.
- **Searches against every key claim** and logs what it found.
- **Independent means independent:** sources that copy the same press release,
  survey or report count as one; circular citations count as none.
- **Sources table** now has the quoted passage, the date checked and links that
  highlight the passage.
- **Starts from today's date**, so freshness is judged against the day you ask.
- Rules for statistics (who paid, sample, denominator, "up to"), calculations
  (shown with the formula, labeled inferred) and laws vs standards vs guidance.
- Text on fetched pages is treated as data, never as instructions.
- A second worked example: a real fact-check of a post about the European
  Accessibility Act.

## What's new in 2.0.1
- The skill description starts with what it does, so it's easier to find in
  skill directories.

## What's new in 2.0.0
- Answers open with a confidence summary and end with a sources table and a
  verification log.
- Inline labels only on claims that aren't verified, so the uncertain ones
  stand out.
- A worked example shows the full answer format.
