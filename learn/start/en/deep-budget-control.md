---
id: main.deep-budget-control
site: main
type: article
lang: en
route_role: core
translation_key: main.deep-budget-control
translation_status: reviewed
title: 'Budget Control: Quote, Reserve, Overrun'
summary: 'A budget is not one total. Separate the quote, the reserve and the change order so overruns have a place to show up.'
slug: deep-budget-control
aliases:
- deep-budget-control
canonical_site: main
canonical_path: /en/article/deep-budget-control/
status: published
diagram: /images/diagrams/en/deep-budget-control.svg
diagram_alt: 'Check whether quote, reserve and collection are separate gates. If one is swallowed by a single total, the overrun moves somewhere you cannot see.'
diagram_caption: 'Check whether quote, reserve and collection are separate gates. If one is swallowed by a single total, the overrun moves somewhere you cannot see.'
difficulty: intermediate
stage: deep-guide
format: handbook
depth: deep
deep_minutes: 8
authors:
- TVCN Editorial
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [main.method.method-budget-overrun, main.path.path-producing, tools.producing.budget-map]
verified: 2026-11-26
source_kind: sourced
sources:
- S38
- S41
---
<p>Budgets rarely fail because one line is expensive. They fail because the quote turned several variables into a single total. On day three the client adds a location, money moves out of post, and nobody can reconstruct what the original number was meant to cover.</p>
<!-- DIAGRAM_START -->
<h2 id="diagram">Diagram</h2>
<figure class="diagram" data-media-id="deep-budget-control-core">
  <img src="/images/diagrams/en/deep-budget-control.svg" alt="Check whether quote, reserve and collection are separate gates. If one is swallowed by a single total, the overrun moves somewhere you cannot see.">
  <figcaption>Check whether quote, reserve and collection are separate gates. If one is swallowed by a single total, the overrun moves somewhere you cannot see.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="method-budget-overrun-core">
  <img src="/images/diagrams/en/method-budget-overrun.svg" width="1280" height="720" alt="Comparison diagram of budget control and overrun actions.">
  <figcaption>Compare the overrun actions in <a href="https://tvcn.org/en/article/method-budget-overrun/">Budget Overrun</a>: check which line is cut first, then match the quote, reserve and overrun cells here; saying control costs is not executable.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:A small team takes a three-minute brand film: four delivery versions, two shoot days, one actor and one location

Conclusion:A budget is not one total. Separate the quote, the reserve and the change order so overruns have a place to show up.

<p><strong>On location</strong></p>
<p>A small team takes a three-minute brand film: four delivery versions, two shoot days, one actor and one location. The producer quotes a flat 80,000 and writes zero reserve. On day three the client adds a night scene; 12,000 comes out of post. The film ships, one grade is skipped, and everyone still says they did not lose money.</p>

<p><strong>What to look for</strong></p>
<ul><li><strong>Variables have no unit price:</strong> actor reschedule, extra location and extra versions have no number, so they become "we will figure it out later".</li><li><strong>Reserve below 10%:</strong> the problem is not thin margin; there is no slot for change, so the first change eats post.</li><li><strong>Payment and delivery milestones do not match:</strong> if 70% is collected only after delivery, the team has no leverage by the third revision.</li></ul>

<p><strong>What to do</strong></p>
<ol><li>Split the budget into four blocks: controlled cost, variable unit prices, risk reserve and management fee. Keep them separate; do not merge them into one total.</li><li>Price every variable: extra location 8,000, extra version 2,000, actor reschedule 3,000. State what is included and excluded.</li><li>Set the reserve at 15% first, then work backwards to shoot days. The reserve is not profit; do not touch it before wrap.</li><li>Bill by milestone: 30% on signing, 30% on first call, 25% on rough cut, 15% on delivery. Tie each milestone to an inspectable deliverable.</li><li>Put every addition on a change order: what changes, what it costs, how many days it adds, who approves. Verbal approval does not count.</li></ol>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and acceptance column | This works for custom projects with changes and multiple deliverables. It is not for fixed-price catalogue work, and it does not replace a contract, tax advice or insurance. If the client budget is fixed, cut scope before cutting the reserve; if scope cannot be cut, state in writing that changes are billed separately |
| Field conditions | Field practice: Variables have no unit price: actor reschedule, extra location and extra versions have no number, so they become "we will figure it out later" | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>This works for custom projects with changes and multiple deliverables. It is not for fixed-price catalogue work, and it does not replace a contract, tax advice or insurance. If the client budget is fixed, cut scope before cutting the reserve; if scope cannot be cut, state in writing that changes are billed separately.</p>

## Do this

Variables have no unit price: actor reschedule, extra location and extra versions have no number, so they become "we will figure it out later"

## Worked example

Conditions: A budget is not one total.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Variables have no unit price: actor reschedule, extra location and extra versions have no number, so they become "we will figure it out later" | Every variable on the quote has a unit price and a clear included/excluded note |
| 2 | Reserve below 10%: the problem is not thin margin; there is no slot for change, so the first change eats post | The risk reserve is at least 15% and has not been scheduled away |
| 3 | Payment and delivery milestones do not match: if 70% is collected only after delivery, the team has no leverage by the third revision | There are at least three payment milestones, each tied to an inspectable deliverable |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 10, 15, 3, 70 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This works for custom projects with changes and multiple deliverables. It is not for fixed-price catalogue work, and it does not replace a contract, tax advice or insurance | Variables have no unit price: actor reschedule, extra location and extra versions have no number, so they become "we will figure it out later" | Reserve below 10%: the problem is not thin margin; there is no slot for change, so the first change eats post | Every variable on the quote has a unit price and a clear included/excluded note |
| This works for custom projects with changes and multiple deliverables. It is not for fixed-price catalogue work, and it does not replace a contract, tax advice or insurance | Payment and delivery milestones do not match: if 70% is collected only after delivery, the team has no leverage by the third revision | Sealing everything into one total: it feels simple to the client and professional to the team | The risk reserve is at least 15% and has not been scheduled away |
| A budget is not one total. | A small team takes a three-minute brand film: four delivery versions, two shoot days, one actor and one location | Shooting before the paper exists: once the scene is shot and the client says it was not included, the team has no evidence and concedes | There are at least three payment milestones, each tied to an inspectable deliverable |

## Failure and fix

<ul><li><strong>Sealing everything into one total:</strong> it feels simple to the client and professional to the team; the first change becomes a favour, the second becomes free work.</li><li><strong>Spending the reserve:</strong> if the 15% is scheduled away, the real change can only borrow time from post.</li><li><strong>Shooting before the paper exists:</strong> once the scene is shot and the client says it was not included, the team has no evidence and concedes.</li></ul>

## Reusable output

<a href="../../assets/templates/deep-budget-control-record.en.md" download>Download the Budget Control: Quote, Reserve, Overrun work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<ul><li>Every variable on the quote has a unit price and a clear included/excluded note.</li><li>The risk reserve is at least 15% and has not been scheduled away.</li><li>There are at least three payment milestones, each tied to an inspectable deliverable.</li><li>The most recent change has a signed change order.</li><li>Apply the Budget Control: Quote, Reserve, Overrun check to one new case and write down the evidence.</li></ul>

<!-- DEEP_DIVE_START -->
## Deep dive
<p><strong>About 8 minutes.</strong> This section places the same judgement in two different conditions, then gives a counterexample and a reusable model. It does not repeat the page; it decides when to change the method.</p>
### Condition A: fixed client budget
<p>When the budget is fixed, do not squeeze the reserve out of the same quote. Split scope into three layers: must shoot, can cut, can add. Lock cost on the must-shoot layer, write the cut layer as options, and price the add layer separately. Then a negotiation cuts options, not the reserve.</p><p>Schedule the same way: the must-shoot layer owns the core days, and options sit in a floating half-day. The floating half-day is not empty; it absorbs change. If no change arrives, shoot B-roll, but do not pre-fill it.</p>
### Condition B: open budget
<p>When the budget is open, the risk is not lack of money but unlimited scope. Put a scope ceiling on the quote: number of scenes, versions and shoot days. Crossing the ceiling triggers a change order instead of another "make it better" pass. List the management fee separately so the client sees coordination as a cost.</p><p>Open budgets usually overrun in post because every department wants one more improvement. The producer needs a stop point: on rough-cut day, comments are limited to three kinds, missing information, structural error and technical fault. Taste notes go into the next budget.</p>
### Counterexample: 15% reserve still overruns
<p>One project held 15% and still overran by 20,000. The reserve was not too small; it was treated as spendable budget. The director added a shot for 8,000, the client added a version for 7,000, both came out of the reserve, and neither was logged. By the third change the reserve was empty.</p><p>The fix is not 25%. Put a gate on the reserve: every change paid from it must name the risk it was originally held for. If nobody can name it, the change is not approved. A reserve is insurance, not a pool; insurance does not pay out on request.</p>
### Reusable model
<p><strong>Quote = controlled cost + variable unit price × expected count + risk reserve + management fee.</strong> Controlled cost is spent whether or not the shoot happens; variable unit price rises when the client changes something; reserve covers the unknown; management fee covers coordination, scheduling, communication and wrap. Keep the four visible so the client knows what they are cutting and the team knows what cannot move.</p><p>Review monthly: number of changes, average change value, reserve usage. If reserve usage exceeds 80% on two projects in a row, the quote structure needs fixing, not more effort from the team.</p>
<!-- DEEP_DIVE_END -->
<figure class="article-photo" data-media-id="photo-main-recording-session-takes-place-with-camera-and-co" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-recording-session-takes-place-with-camera-and-co-400.webp 640w, /assets/media/derived/photo-main-recording-session-takes-place-with-camera-and-co-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-recording-session-takes-place-with-camera-and-co-800.webp" alt="Licensed stock context photo related to Budget Control: Quote, Reserve, Overrun (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Budget Control: Quote, Reserve, Overrun. <span class="media-credit">Photo: Shixart1985 · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
For the rights side of the budget, read [Copyright Chain](https://context.tvcn.org/en/article/deep-copyright-chain/) first.

## Further reading

- [S38] [State Taxation Administration: Official site](https://www.chinatax.gov.cn/) — accessed 2026-11-26. Used to check the terms, method or rule in the "What to look for" section; not the page's field numbers, gear models or conclusions, and not a substitute for a test or contract. · [Archived snapshot](https://web.archive.org/web/20261213084331/https://www.chinatax.gov.cn/)
- [S41] [Writers Guild of America: WGA contract and credit resources](https://www.wga.org/) — accessed 2026-11-26. Used to check the terms, method or rule in the "Limits" section; not the page's field numbers, gear models or conclusions, and not a substitute for a test or contract. · No public snapshot (checked 2026-12-16)
<!-- SOURCES_END -->
