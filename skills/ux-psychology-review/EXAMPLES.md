# Examples

Five worked answers, one per mode plus an edge case. All products, names and screens are invented. Read the one closest to the request when you're unsure how a finished answer should look. Match the structure, not the wording.

<example>
## 1. Review a design

**Input.** The user shares a screenshot of the paywall in "Stride", a running app, and asks: "Is this paywall ok? We launch next week." The screenshot shows three plans (Monthly, Annual, Lifetime) with Annual pre-selected and labelled "Best value"; a timer "Offer ends in 09:59" above the plans; a large "Start 7-day free trial" button; a small grey ✕ in the top corner; and under the button a link "No thanks, I'll stay slow".

**Output.**

### Verdict
Ready after two Must fix items: the timer and the decline link.

### Context
Paywall after onboarding, final polish before launch, reviewed from one screenshot. Not seen: what happens when the trial ends, and whether the timer is tied to a real offer.

### Strengths
- Annual plan pre-selected → Default Effect → most people get a sensible choice without comparing three cards.
- "Start 7-day free trial" as the only filled button → Visual Hierarchy → the next step is obvious.

### Issues
| # | Element | Principle | What it does to the user | Priority | Basis |
|---|---------|-----------|--------------------------|----------|-------|
| 1 | "Offer ends in 09:59" timer | Scarcity | Pushes a rushed decision; if the timer resets, the pressure is fake | Must fix | Assumed (assumes no real end date behind it) |
| 2 | "No thanks, I'll stay slow" | Reactance | Shames people for declining; some leave annoyed rather than convinced | Must fix | Observed |
| 3 | Small grey ✕ | Fitts's Law | Hard to find and hit; people who want to leave feel trapped | Should fix | Observed |
| 4 | Three plans with Lifetime last | Hick's Law | A third option adds a comparison most people don't need at this moment | Could improve | Observed |

### Dark pattern flags
- Fake urgency → timer → show a real end date, or remove the timer.
- Confirmshaming → "No thanks, I'll stay slow" → "Not now".

### Recommendations
1. Tie the timer to a real end date or remove it → Scarcity → #1.
2. Change the decline link to a neutral "Not now" → Reactance → #2.
3. Make the ✕ the same size as other icons, in a visible colour → Fitts's Law → #3.
4. Test moving Lifetime behind "More plans" → Hick's Law → #4. `[metric to confirm]`: trial starts.

**What next**
- Check with the team whether the timer reflects a real offer before launch.
- Test the neutral decline link against the current one, measuring trial starts and refund requests.

What will you change before next week?
</example>

<example>
## 2. Generate ideas

**Input.** "Ledgerly is an invoicing app for freelancers. People sign up but many never send their first invoice. Ideas?"

**Output.**

Restated as behaviour: what gets a new user from sign-up to a first sent invoice sooner?

1. **Endowed Progress Effect.** Show setup as a short checklist with "Account created" already ticked. Starting with progress makes finishing feel closer. Test: an analytics event for checklist completion, A/B against no checklist.
2. **Default Effect.** Pre-fill the first invoice with the user's details, today's date and payment terms of 14 days, editable. Fewer blank fields means fewer reasons to stop. Test: time from sign-up to the first sent invoice.
3. **Aha! Moment.** Let people send a sample invoice to themselves in one tap, so they see what the client gets before entering real data. Test: usability test with five freelancers who haven't used the app.
4. **Zeigarnik Effect** *(Contested: the memory effect hasn't replicated reliably; the practical gain is easier resuming).* Save drafts automatically and show "Finish your draft for Studio K" on the next visit. Test: the share of drafts that get sent.

Tradeoff: reminder emails about an unsent draft help once; repeated ones turn into nagging. Send one, then stop.

**What next**
- Pick the idea that's cheapest to build and set up its analytics event first.
- I can explain the Endowed Progress Effect in more detail if it's new to the team.

Which idea would your team ship first?
</example>

<example>
## 3. Check a team's decision

**Input.** A research summary: "5 of 6 interviewees asked for dark mode, so dark mode is our priority next quarter. Participants were recruited from our power-user community channel."

**Output.**

Decision: dark mode is next quarter's priority. Evidence offered: 5 of 6 interview answers.

- **False Consensus [61].** Signal: the sample came from the power-user community, and the summary speaks for all users. Check: do newer or occasional users ask for it? Step: add 5 interviews with people recruited outside the community.
- **Confirmation Bias [29].** Signal: the summary quotes only requests for the feature, with no "against" or "surprising" section. Check: what did participants complain about most when not asked about features? Step: add a section with the top unprompted problems.

Looks solid: the request is consistent across the interviews, and the method is stated.

Verdict: holds after checks.

**What next**
- Run the extra interviews before committing the quarter.
- Compare dark mode with the most frequent unprompted problem on effort and value.

When does the quarter plan need to be final?
</example>

<example>
## 4. Build or change UI

**Input.** In a coding agent: "Build the plan picker step for our onboarding. We have Free, Pro and Team."

**Output.** The agent builds the step in the project's code, then adds:

Psychology notes
- Assumed job: a new user picks a plan to finish onboarding; the main action is "Continue".
- Default Effect → Free is pre-selected, so nobody pays by accident; Pro is marked "Recommended for freelancers".
- Visual Hierarchy → one filled "Continue" button; the plan comparison sits behind "Compare plans".
</example>

<example>
## 5. Edge case: a request outside the skill

**Input.** "Check the contrast on our checkout and tell me if it passes WCAG." No accessibility skill is available in the session.

**Output.**

Checking contrast against WCAG is outside this skill: it reviews design through psychology principles, not accessibility criteria, so I won't give a pass or fail here. An accessibility audit tool or skill can measure the ratios.

What I can review from the psychology side, if you share a screenshot of the checkout: Visual Hierarchy (whether the pay button is the most visible element) and Fitts's Law (whether targets are large enough and well separated). Should I go ahead with that?
</example>
