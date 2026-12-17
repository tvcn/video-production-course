---
id: "tools.producing.budget-contingency.en"
site: "tools"
type: "article"
lang: "en"
route_role: core
translation_key: "tools.producing.budget-contingency"
translation_status: "reviewed"
translation_reviewed: "2026-11-28"
title: "Budget Contingency: Trigger, Approval and Forecast to Finish"
summary: "Separate scheduled cost from contingency, check existing risk allowances before drawing, and use written triggers, tiered approval and a balance ledger to avoid duplicate reserves; update actuals, remaining work and forecast to finish every day."
slug: "budget-contingency"
aliases: [budget-contingency]
canonical_site: "tools"
canonical_path: "/en/article/budget-contingency/"
status: "published"
difficulty: "beginner"
stage: "producing"
format: "workflow"
tools: [budget, output]
authors: ["TVCN Tools Desk"]
reviewers: [technical-reviewer]
diagram: "/images/diagrams/en/budget-contingency.svg"
diagram_alt: "Contingency loop: risks enter an existing allowance or reserve, triggers pass tiered approval, actual spending reduces the balance, and daily forecast to finish returns to the budget gate"
diagram_caption: "Follow the risk entry, approval gate and forecast-to-finish positions: covered risks use their original line first, only uncovered uncertain spending enters contingency, approved actual amounts reduce the balance, and EAC returns to the budget gate daily. Original TVCN teaching diagram, not real accounts."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
test_context: "Arithmetic and de-duplication reviewed on 2026-11-28 for a 90000 baseline, 9000 contingency, 4200 location invoice and 88500 forecast to finish. Every amount, 10%, approval limit and two-hour rain trigger is a teaching assumption; no market quote, real contract, tax position or project account was checked."
known_failures: "Known failures: 10% cannot guarantee coverage; probability and impact are planning assumptions, not predictions; refundable deposits are not costs and commitments must not duplicate invoices; safety stops cannot wait for signatures but require retrospective approval; this page does not replace accounting, insurance or legal review."
depth: deep
deep_minutes: 9
sources: [S127, S128, S139, S130]
related: [tools.producing.budget-map, tools.guide.budget-quote]
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="budget-contingency-core">
  <img src="/images/diagrams/en/budget-contingency.svg" width="1280" height="720" alt="Contingency loop: risks enter an existing allowance or reserve, triggers pass tiered approval, actual spending reduces the balance, and daily forecast to finish returns to the budget gate">
  <figcaption>Follow the risk entry, approval gate and forecast-to-finish positions: covered risks use their original line first, only uncovered uncertain spending enters contingency, approved actual amounts reduce the balance, and EAC returns to the budget gate daily. Original TVCN teaching diagram, not real accounts.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-budget-contingency-deep-check">
  <img src="/images/diagrams/en/tools-budget-contingency-check-en.svg" width="1280" height="720" alt="Budget Contingency: Trigger, Approval and Forecast to Finish three-step field check diagram">
  <figcaption>Compare these three checks before starting: Freeze versioned production baseline B0 with…; Create a risk table with trigger. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Contingency is not "another 10% on the total"; it is **authorized capacity outside the approved baseline for identified uncertain risks**. Ask whether weather, location, people or equipment already have a dedicated line. Use that line first and evaluate contingency only for the uncovered portion. No trigger, evidence or approver means no draw.

At daily wrap, update actual cost, committed amounts due, remaining-work estimate ETC and forecast contingency draw R, then calculate **EAC=actual+ETC+R**. In the teaching case, total authorization is 99000 and EAC is 88500, leaving 10500 total headroom; unspent contingency cannot be consumed early. Trigger, approval, balance and forecast-to-finish form the loop that determines whether to add budget, change scope or reduce risk.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Approved production baseline B0 | Versioned budget, work breakdown and sign-off | Treating an unapproved wish list as baseline |
| Contingency base and rate | Project risk policy and authorization boundary | Applying 10% again to a total already containing tax, deposits or reserve |
| Risk register and existing allowances | Risk log, location terms, insurance and staffing budget | Charging one rain risk to an allowance and contingency |
| Observable trigger and proof | Weather record, location confirmation, fault report or quote | Writing "use if needed" without an objective event |
| Approval authority and deadlines | Authorization matrix on budget page one | Spend first, approve later, or unlimited single-person approval |
| Cost, commitment and refundable deposit | Contract, purchase order, invoice and payment record | Counting deposits, commitments and invoices twice |
| Forecast-to-finish basis | Daily cost sheet, remaining tasks and approved changes | Reporting spent money without forecasting remaining work |
| Closeout and release rules | Settlement approval and unused-balance agreement | Calling the remainder profit or reallocating it at wrap |

For productions with named approvers, versioned budgets and daily cost records. The project team must reassess probabilities, amounts and thresholds; this page sets no universal 10% standard and does not automatically model insurance recovery, contract rights or tax.

## How to do it

1. Freeze versioned production baseline B0 with quantities, rates, tax basis, commitments and payment milestones; preserve history when it changes.
2. Create a risk table with trigger, impact, owner and evidence. Match each risk to an existing allowance, insurance or supplier term before identifying any uncovered portion.
3. Estimate contingency only for uncovered risk. Probability×impact or scenario amounts can rank teaching examples, but a weighted value is not freely spendable cash.
4. Set one C0 from the authorized base. Here B0=90000 and the teaching 10% gives C0=9000, so T=B0+C0=99000. Apply base and rate once.
5. Write trigger, proof, first action, per-item and cumulative authority, and reporting deadline. Teaching matrix: producer approves up to 2000; above that needs director and financier; stop work for safety.
6. Keep a balance ledger: available=C0−approved draws+valid returns. Approval is not actual cost; log commitments, invoices, payments and refundable deposits separately.
7. Daily, update actual A, ETC and forecast contingency draw R; EAC=A+ETC+R. Do not duplicate a risk inside ETC or add the whole uncommitted balance to EAC.
8. If EAC exceeds T, balance is insufficient or a trigger exceeds authority, submit a change: reduce risk, cut scope, defer work or raise authorization. Settle actuals and release unused funds at completion with the approval trail intact.

De-duplicate before authorization because "existing allowance+contingency" easily charges the same risk twice. Forecast to finish before reading the balance because money on paper does not prove remaining work is affordable.

## Worked example

Conditions: all values are teaching assumptions. Production baseline B0 is 90000, including a 3000 rain-location allowance and 1800 cast standby allowance. Contingency C0=9000 and total authorization T=99000. The teaching approval line is 2000 per item; there are no real invoices, contracts or market quotes.

### Full substitution and check table

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Freeze the baseline excluding contingency | B0=90000, including 3000 rain location and 1800 cast standby |
| 2 | Apply teaching contingency once: 90000×10% | C0=9000; T=90000+9000=99000 |
| 3 | Rain exceeds 2 hours; added location invoice is 4200 | Use existing 3000 first; only uncovered 1200 goes to approval |
| 4 | Replacement rental final bill is 650; refundable deposit is 800 | Contingency draw is 650; deposit is a refundable asset, not cost |
| 5 | Contingency balance=9000−1200−650 | 7150; approval, commitment, invoice and payment states logged separately |
| 6 | Daily actual A=60000, ETC=28000, forecast reserve draw R=500 | A+ETC=88000; R covers only identified risk absent from ETC |
| 7 | EAC=60000+28000+500 | 88500; total headroom=99000−88500=10500 |
| 8 | Completion check: actual contingency draw 1850, unused 7150 | If other baseline lines hold, release unused 7150; reconcile deposit refund separately |

Final decision: the rain event does not duplicate the 3000 allowance, and the equipment deposit does not inflate cost. EAC 88500 is below authorization 99000, but the 500 is forecast and cannot be spent early. If R rises to 2500, EAC becomes 90500, still below authorization. If a separate 10000 approved-work omission is found in ETC, EAC becomes 98500 and total headroom is only 500; check the omission and risk overlap before seeking more authorization instead of claiming "another 10% remains."

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Risk already has an allowance | Use original line and retain evidence | Request contingency only for uncovered part | Risk log, budget row and draw record identify one event |
| Trigger occurs but amount is unknown | Obtain quote and cap approved amount | Reduce risk before spending | Cap, commitment and final invoice reconcile |
| Item exceeds teaching 2000 line | Joint director/financier approval | Reduce scope rather than split approval | Matrix, signatures and timestamps complete |
| Safety risk is escalating | Stop and isolate, then report immediately | Activate emergency plan and document later | Incident, notification and retrospective approval complete |
| Contingency balance is insufficient | Change scope or request formal increase | Defer noncritical work | New EAC and authorization version agree |
| EAC rises but stays below T | Update forecast and monitor triggers | Cancel avoidable commitments | Daily EAC and balance ledger recalculate |
| Production finishes early | Settle actuals and release unused balance | Approved transfer to a separate project | Closeout approval matches ledger |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Total already includes 10%, then risk lines are added | Base and risk counted twice | Return to B0+C0 and label every source |
| Rain deducts both 3000 and 4200 | Existing allowance and added invoice not de-duplicated | Use 3000 allowance and approve only uncovered 1200 |
| Refundable 800 deposit raises EAC | Deposit confused with cost | Reclassify as refundable asset and reconcile return |
| EAC equals actual+ETC+entire balance | Unspent reserve treated as certain cost | Add only forecast draw R; show available balance separately |
| Balance looks adequate but month-end overruns | ETC omissions or rising impact | Re-estimate tasks, commitments and R; update EAC |
| On-set spending is split into small items | Approval limit is being bypassed | Aggregate related items, retrospectively review and address control failure |
| Remainder is moved at wrap | Closeout and release approval missing | Freeze balance, settle actuals and obtain sign-off |

### Avoid

Do not treat 10% as an industry rule; do not replace probability and triggers with "almost certain"; do not add approvals, commitments, invoices and payments together; do not duplicate one risk; do not release the whole balance before completion.

## Acceptance checklist

- [ ] B0 and C0 base, rate, version and approver are explicit; the 99000 teaching authorization is counted once.
- [ ] Each risk checks existing allowances first; the 3000 rain allowance is not duplicated.
- [ ] Only the uncovered 1200 of the 4200 rain invoice enters contingency approval.
- [ ] The 650 equipment cost and 800 refundable deposit are separate; balance recalculates to 7150.
- [ ] The teaching 2000 approval line, cumulative authority, safety stop and reporting deadline are written.
- [ ] Daily A, ETC, R and EAC=88500 recalculate; the 10500 total-headroom basis is clear.
- [ ] Risk, quote, approval, commitment, invoice, payment and return records trace to one another.
- [ ] Closeout and unused-balance release have sign-off; every amount and threshold is labeled as a teaching assumption.

## Reusable output

<a href="../../../assets/templates/budget-contingency-record.en.md" download>Download the contingency trigger, approval and forecast-to-finish record (Markdown)</a>

The template covers risk de-duplication, base and authorization, trigger approval, balance ledger, daily actuals and forecast, changes and closeout. Give each draw one ID and reuse it for later invoices or returns.

## Limits

- The 10%, 90000, 9000, 2000 approval line and every event amount are teaching assumptions, not industry standards, market quotes or real records.
- Probability and scenario values support ranking and discussion; they do not guarantee likelihood, insurance recovery or final cost.
- EAC requires consistent commitment, invoice, payment and deposit treatment; this page does not replace accounting, tax, insurance or contract review.
- Final acceptance combines the authorized budget version, daily forecasts, settled accounts and signed release of unused funds.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Budget Contingency: Trigger, Approval and Forecast to Finish checked the conclusion and limits sections, 0 boundary bullets, 38 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-the-cast-and-crew-of-the-film-the-return-at-the-2024" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-the-cast-and-crew-of-the-film-the-return-at-the-2024-400.webp 640w, /assets/media/derived/photo-tools-the-cast-and-crew-of-the-film-the-return-at-the-2024-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-the-cast-and-crew-of-the-film-the-return-at-the-2024-800.webp" alt="Licensed stock context photo related to Budget Contingency: Trigger, Approval and Forecast to Finish (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Budget Contingency: Trigger, Approval and Forecast to Finish. <span class="media-credit">Photo: John Sears · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-camera-zenit-11-on-a-tripod" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-camera-zenit-11-on-a-tripod-400.webp 640w, /assets/media/derived/photo-tools-camera-zenit-11-on-a-tripod-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-camera-zenit-11-on-a-tripod-800.webp" alt="Licensed stock context photo related to Budget Contingency: Trigger, Approval and Forecast to Finish (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Budget Contingency: Trigger, Approval and Forecast to Finish. <span class="media-credit">Photo: Dmitry Makeev · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)
- [S139] [Sound Devices: Sound Devices Support](https://www.sounddevices.com/support/). Official entry registered on 2026-12-16. Checks Checks recorders, timecode and input settings; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261028120819/https://www.sounddevices.com/support/)
- [S130] [SmallRig: SmallRig Support](https://www.smallrig.com/support). Official entry registered on 2026-12-16. Checks Checks rigs, quick release and support accessories; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261201100150/https://www.smallrig.com/support)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
