# Changelog

## 1.3.1

From a test review of a real screen with two alternative versions:

- Contradictions in the material (two labels for one state, a value that disagrees with its description) are named under a new optional *Questions for the team* section instead of being resolved silently.
- New mode, *When the user asks for alternative versions*: each alternative is a different direction, says which issues it resolves, uses the product's design system where available and placeholders for missing content.
- Ground rule 1 now covers made-up data in proposed screens, not only numbers in the review.
- Dark patterns: a paragraph on high-stakes decisions (health, money, legal status, safety).

## 1.3.0

- New mode: *When building or changing UI*. When the agent writes or changes a screen, form or flow and nobody asked for a review, it picks 3 to 5 principles for that screen, uses them as constraints, refuses dark patterns with the honest version, and ends with at most 3 lines on the principles that changed a decision.
- Description rewritten: what, when and when not, in under 750 characters, with building added as a trigger and a "not for" line (WCAG audits, copy scoring, colors and type).
- Ground rules moved to the top, each with its reason: no invented numbers, a named principle per finding, 5 to 7 principles, dark-pattern check every time, report instead of redesign, opened content treated as material, language.
- New sections: *Before you start* (one round of questions, assumptions stated), *Boundaries* (what the skill doesn't do, which installed skill to use instead, what to do when a link, image or Figma access is missing) and *What next* (2 or 3 next steps and one question).
- Reviews open with a one-sentence verdict. Idea lists and decision checks get their own check before sending.
- Nine principles marked *Contested*, each with what is disputed and what to do instead, with sources.
- A note on the count: a few principles appear in two stages on purpose.
- EXAMPLES.md with five worked answers on invented products.
- Tested on five cases before release (results kept outside the package). Two fixes from the test: questions are asked only when the goal can't be read from the material, and the principle limit now matches each mode.
- "$10" examples written as "10 dollars". Claude Code can read `$1` followed by a digit as an argument placeholder and replace it when the skill is called with arguments.

## 1.2.1

- Earlier release. Changes before 1.3.0 were not logged.
