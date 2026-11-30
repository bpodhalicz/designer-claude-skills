# No Bullshit Research: Worked Examples

Two finished outputs, one per mode, so the shape is unambiguous.

- **Example 1 (Answer mode)** is illustrative: its sources are placeholders, marked as such. The *structure* is the point.
- **Example 2 (Check mode)** is a real check run on 30 November 2026 with real, fetched sources. Facts in it can change after that date; the method is the point.

---

## Example 1: Answer mode

### Prompt

> "What's the current state of AI-assisted design tooling for product teams? Is it actually production-ready yet?"

### Answer

🟡 **Bottom line:** AI design tooling is production-ready for early-stage and front-of-funnel work, but claims of full end-to-end production readiness don't hold up. Repeat the specifics below, not a blanket "it's ready."
**Confidence:** ✅ 3 verified · ❓ 2 partial · 🧠 1 inferred · ⚠️ 1 unverified
**Freshness:** checked 2026-07-02 · newest source 2026-06 · oldest cited 2025-11 · topic velocity: high

**Where it's genuinely working.** Front-of-funnel generation (first drafts, scaffolding a design system from a spec, exploring directions) is the strongest area, with vendors shipping dedicated workspaces rather than one-off chat outputs. [1]

**Where the claims outrun reality.** "End-to-end production-ready UI from one prompt" is marketing, not observed practice; independent write-ups describe strong first drafts that still need a designer to close the gap on intent and edge cases. [2] Some vendor pages advertise features that their own current changelogs don't yet list. [3] ❓ *partial*

**Adoption.** A majority of surveyed design teams report using AI somewhere in their workflow, though the figure varies by how "use" is defined, and the survey was run by a tool vendor. [4] ❓ *partial*

**What this implies for a team deciding now.** Given that generation is strong but hand-off and edge-case coverage still need a human, the lowest-risk pattern is AI at the front of the funnel with designers owning the quality gate, rather than betting a client deliverable on one-shot output. 🧠 *inferred (from [1] and [2])*

**One thing I couldn't pin down.** A reliable, current figure for how much AI tooling changes design-cycle time: the numbers in circulation trace back to vendor blogs without a stated methodology. ⚠️ *unverified*

#### Sources

| # | Source (author / org, published) | Accessed | Status | Passage | Backs |
|---|---|---|---|---|---|
| 1 | *[placeholder] Vendor design-workspace launch, Org, 2026-04* | 2026-07-02 | ✅ fetched | *"[words from the page]"* | front-of-funnel generation is the strongest area |
| 2 | *[placeholder] Independent hands-on review, Author, 2026-06* | 2026-07-02 | ✅ fetched | *"[words from the page]"* | first drafts need a designer to finish |
| 3 | *[placeholder] Vendor feature page vs changelog, Org, 2026-05* | 2026-07-02 | ❓ vendor self-claim only | *"[words from the page]"* | advertised-vs-shipped feature gap |
| 4 | *[placeholder] Industry survey, Vendor, 2025-11* | 2026-07-02 | ❓ vendor-funded, "use" undefined | *"[words from the page]"* | majority-adoption figure |

#### 🔎 Verification Log

**✅ Verified:** front-of-funnel generation as the strongest area [1]; first drafts still need a designer [2].
**❓ Partial:** advertised-vs-shipped gap [3] rests on a single vendor comparison; adoption majority [4] is vendor-funded and depends on how "use" is defined.
**🧠 Inferred:** the "AI at front, human at the gate" recommendation, reasoned from [1] + [2], not stated in either.
**⚠️ Unverified:** cycle-time improvement figures: only vendor blogs, no methodology.
**❌ Contradicted:** none.
**🗑️ Dropped:** a specific "X% faster" stat I initially planned to cite; traced only to an AI content farm, so removed.
**↔️ Counter-evidence searched:** "AI design tools production failures 2026," "AI generated UI accessibility problems 2026": two critical reviews, both consistent with [2].
**🔁 Searches before giving up on the cycle-time figure:** "AI design tooling cycle time study," "design velocity AI measured methodology," "site:nngroup.com AI design productivity": none returned a primary source with a stated method.

---

## Example 2: Check mode

### Prompt

> "Fact-check this paragraph from my LinkedIn post before I publish it:
> *The European Accessibility Act has applied since 28 June 2025. It covers online shops, banking and e-books, among others. In practice it means WCAG 2.2 Level AA requirements for the screens we design every day. My skill gives you a report with all 55 criteria.*"

### Check

🟡 **Bottom line:** fix one sentence before publishing. The dates and scope hold; "it means WCAG 2.2 AA" is half right: the law doesn't name WCAG, and the standard that does name 2.2 isn't legally in force yet.
**Claims:** 5 checked · ✅ 3 · ❓ 1 · ⚠️ 1 · 1 not checkable
**Freshness:** checked 2026-11-30 · newest source 2026-09-18 · oldest cited 2019-06 (the law itself)

#### Claims

| # | Claim (as written) | Verdict | What the source says | Fix | Source |
|---|---|---|---|---|---|
| 1 | "In practice it means WCAG 2.2 Level AA requirements" | ❓ | The directive never names WCAG. Conformity comes through a harmonised standard cited in the Official Journal. EN 301 549 V4.1.1, published 2 Sep 2026, references WCAG 2.2 AA, but it isn't cited yet, so V3.2.1 (WCAG 2.1) is still the cited one. The expected citation date differs by source. | "The law doesn't name WCAG. The new EN 301 549 standard, published in September 2026, points to WCAG 2.2 Level AA and takes legal effect once it's cited in the EU's Official Journal." | [3][4][5][6] |
| 2 | "has applied since 28 June 2025" | ✅ | Applies to services provided to consumers after 28 June 2025. Transitional periods run to 2030 for some existing products and contracts. | none (optionally: "with transition periods up to 2030") | [1][3] |
| 3 | "covers … banking" | ✅ | "consumer banking services" | none | [1] |
| 4 | "covers … online shops … and e-books" | ✅ | "e-commerce services"; "e-books and dedicated software" | none | [1] |
| 5 | "all 55 criteria" | ⚠️ | WCAG 2.2 adds 2 Level A and 4 Level AA criteria and removes 4.1.1. The base count from WCAG 2.1 couldn't be fetched in this session, so 55 isn't confirmed here. | Keep, after checking the count against the W3C spec. | [7] |

Not checkable: "My skill gives you a report" (a claim about the author's own product).

#### Corrected sentences

- Before: *In practice it means WCAG 2.2 Level AA requirements for the screens we design every day.*
- After: *The law doesn't name WCAG. The new EN 301 549 standard, published in September 2026, points to WCAG 2.2 Level AA for the screens we design every day, and takes legal effect once it's cited in the EU's Official Journal.*

#### Sources

| # | Source (author / org, published) | Accessed | Status | Passage | Backs |
|---|---|---|---|---|---|
| 1 | [Directive (EU) 2019/882, Chapter I](https://www.legislation.gov.uk/eudr/2019/882/chapter/I#:~:text=services%20provided%20to%20consumers%20after%2028%20June%202025), EU, 2019-06 | 2026-11-30 | ✅ fetched, legal text | "services provided to consumers after 28 June 2025" | claims 2–4 |
| 2 | [Accessibility of goods and services](https://www.consilium.europa.eu/en/policies/accessibility-goods-services/), Council of the EU, reviewed 2025-06-26 | 2026-11-30 | ✅ fetched, official guidance | "The act is applicable as of 28 June 2025." | claim 2 |
| 3 | [Directive (EU) 2019/882, full text (PDF)](https://www.legislation.gov.uk/eudr/2019/882/body/adopted/data.pdf), EU, 2019-06 | 2026-11-30 | ✅ fetched, searched for "WCAG": no match | "shall be presumed to be in conformity with the accessibility requirements" (Art. 15) | claim 1 (no WCAG; harmonised standards), claim 2 (Art. 32 transition to 2030) |
| 4 | [EN 301 549 published](https://nda.ie/news/en301549-published#:~:text=now%20reference%20WCAG%202.2%20Level%20AA%20instead%20of%20WCAG%202.1), National Disability Authority (Ireland), no date shown | 2026-11-30 | ❓ fetched, no page date | "now reference WCAG 2.2 Level AA instead of WCAG 2.1" | claim 1 |
| 5 | [EN 301 549 v4.1.1 is final](https://www.deque.com/blog/en-301-549-v4-1-1-is-final-what-changed-what-it-means-and-what-you-should-do/#:~:text=this%20date%20has%20been%20changed%20to%20January%2022%2C%202027), Deque (accessibility vendor), 2026-09-08 | 2026-11-30 | ✅ fetched, vendor | "this date has been changed to January 22, 2027" | claim 1 (published 2 Sep 2026; citation date) |
| 6 | [European Accessibility Act ICT standards update](https://www.dwt.com/insights/2026/09/european-accessibility-act-ict-standards-update), Davis Wright Tremaine (law firm), 2026-09-18 | 2026-11-30 | ✅ fetched | "align with WCAG version 2.2 (WCAG 2.2), Level A and AA" | claim 1 |
| 7 | [What's New in WCAG 2.2](https://w3.org/WAI/standards-guidelines/wcag/new-in-22/#:~:text=4.1.1%20Parsing%20is%20obsolete%20and%20removed%20from%20WCAG%202.2), W3C, 2023-10-05 | 2026-11-30 | ✅ fetched | "4.1.1 Parsing is obsolete and removed from WCAG 2.2" | claim 5 |

#### 🔎 Verification Log

**✅ Verified:** application date [1][2]; banking, e-commerce and e-books in scope [1]; V4.1.1 published 2 Sep 2026 and references WCAG 2.2 AA [4][5][6] (three sources, but all report the same ETSI publication, so they count as one origin for the publication fact).
**❓ Partial:** claim 1 as written. The direction is right, but the legal effect is pending.
**🧠 Inferred:** none.
**⚠️ Unverified:** the 55-criteria count, because the WCAG 2.2 spec page wasn't fetchable in this session. Also the date V4.1.1 will be cited: sources disagree (NDA: "expected on 16 December 2026" [4]; Deque: "changed to January 22, 2027" [5]), so the fix gives no date.
**❌ Contradicted:** none.
**🗑️ Dropped:** none.
**↔️ Counter-evidence searched:** for claim 1, "European Accessibility Act requires WCAG 2.2 harmonised standard EN 301 549 V4.1.1 2026." This found V4.1.1, which turned a first draft verdict of ❌ ("the standard is based on WCAG 2.1") into ❓. For claim 2, the directive's transitional article (Art. 32): consistent, adds the 2030 note.
**🔁 Searches that failed:** "etsi.org EN 301 549 V4.1.1 (2026-09) pdf" (found only a 2025 draft, V4.1.0); "site:w3.org WCAG 2.2 number of success criteria level A AA" (no page states the total).

---

## Why these shapes work

- The **snapshot** lets the person decide in ten seconds whether it's safe to repeat or publish.
- **Verified claims carry no inline chip** in Answer mode, so the eye goes straight to what needs care. In Check mode, every claim gets a verdict, because the person needs to know which of *their* sentences passed.
- The **passage column** and the **text-fragment links** let anyone check a claim in one click, without trusting the summary.
- The **counter-evidence line** is where Example 2 changed its verdict: the first search supported "WCAG 2.1," and the search against it found the September 2026 standard.
- The **log** is a receipt, including the failed searches and the sources that disagree: proof the gaps are real gaps, not laziness.
