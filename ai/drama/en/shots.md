---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-continuity-check.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Generate sixteen usable shots with three passes and a retry cap"
summary: "Do not force one model through every shot. Prove composition and identity at 480p, choose performance at 720p, then spend on 1080p only for shots that already cut together."
lang: en
slug: "drama-shots"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 37
diagram: "../../assets/diagrams/shots.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/shots/"
legacy_path: "/en/drama/shots/"
translation_key: "ai.drama-shots"
hero_eyebrow: "Drama / Task page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"Sixteen-row shot record with select/final files, A/B/C take history, failure classes, continuity review and actual or estimated cost.","Time":"1–2 days","Cost":"¥150–400 planning allowance per episode","Level":"Intermediate","Not for":"Expecting one prompt to produce an entire episode. This workflow operates at shot level and requires human selection."}
meta: ["Task page","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: prove it cuts before raising resolution

At least twelve of sixteen shots must be usable. Usable means the action and composition work, identity/costume/light remain continuous, the clip has usable heads and tails, and it can join its neighbours. A beautiful still is not enough.

Run 480p to remove structural errors, 720p to select performance and continuity, and 1080p only for finals. Change one variable per retest and retain failed files with parameters. Another random take is not diagnosis.

## Task map: three gates into the edit

The Shot List determines route and timing; the character pack determines refs. Draft, select and final gates remove footage that cannot cut. The diagram is a workflow illustration, not generation test data.

![Flow from Shot List and character references through one 480p draft, two 720p selects and two to three 1080p finals to audio and editing with retained batch records.](../../assets/diagrams/shots.en.svg)

— Shot List + character refs → 480p draft → 720p select → 1080p final → audio/edit. Each pass records takes, parameters, files, failure class and cost; failure returns to a one-variable draft test. The diagram is original editorial guidance, not measured output. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Choose a route by shot type

| Shot type | Starting candidate | Backup candidate | Avoid |
| --- | --- | --- | --- |
| Dialogue and emotion close-up | H3- or Seedance-class route with checked audio/reference support | Kling-class route | A route without suitable audio when speech is essential |
| Action, dance or fight | Kling-class motion route | Seedance-class route | A weak-motion local 5B route for demanding action |
| Atmosphere or establishing shot | Veo- or Runway-class cinematic route | LTX-class route | Assuming every dialogue model gives the desired lighting |
| Product, hands or label | H3- or Seedance-class reference route | Kling-class route | Asking a still-image model to output video |
| Long single take | A route whose actual account supports the required length | Split into shorter matched shots | Assuming a listed maximum is available to this account |
| Local low-cost iteration | Wan 2.2 5B or compatible quantized route | Local H3/LTX route if hardware supports it | High-resolution cloud retries before the shot design works |

## Three passes: spend in proportion to certainty

Pass one: one 480p draft per shot to test composition, action and identity. Pass two: two 720p takes for each selected draft to judge performance and continuity. Pass three: two to three 1080p takes only for final candidates. Optional 4K needs a separate delivery reason and budget.

Local H3 may be limited to 768p while higher resolutions use cloud. Verify the actual channel's export options and bill; a model's advertised maximum does not prove account access or final quality.

| Pass | Resolution | Takes per shot | Only judge | Planning cost share |
| --- | --- | --- | --- | --- |
| Draft | 480p | 1 | Composition, action, identity | 10% |
| Select | 720p | 2 | Performance, continuity, cut fit | 30% |
| Final | 1080p | 2–3 | Stability, texture, delivery | 60% |
| Optional 4K | Verified account output | 2 | Large-screen requirement and cost | Separate approval |

## A/B/C records: keep usable, rejected and failed

Log model/version, resolution, duration, refs, parameters, generation time, file and cost basis after each take. Classify failure as face, hand, flicker, physics, text, motion, continuity or account specification; bad feeling is not a reviewable category.

Select by cut fit, not beauty alone: screen position, light direction, action landing and final frame must join the next shot. A is usable, B is rejected and C is failed in this teaching notation; all three remain archived. If several takes exist, use unique take IDs rather than relying on letters alone.

| Shot / take | Stage and input | Output file | Decision and reason | Next action |
| --- | --- | --- | --- | --- |
| S01_A | 480p; C02_side; locked-off | S01_T01_A_draft.mp4 | Draft passes planned checks: composition and visible prop action | Proceed to a 720p select |
| S01_B | 480p; same design, second test | S01_T01_B_draft.mp4 | Rejected: radio detail drifts | Retain sample; no final |
| S02_C | 720p; C01_front + C01_box | S02_T02_C_select.mp4 | Failed: hand intersects box | Simplify action and rerun a draft |
| S04_A | 720p; C01_front; 6s | S04_T01_A_select.mp4 | Selected: action landing supports S05 | Proceed to 1080p final |
| S04_B | 1080p; same select parameters | S04_T02_B_final.mp4 | Final candidate: QC pending | Compare with A before choosing |

## Decision table: retest, redesign or change route

| Draft observation | First change | Retest | If it still fails |
| --- | --- | --- | --- |
| Face does not match C01/C02 | Restore the accepted master and weight | One 480p draft | Use a tested route or change to a frontal shot |
| Extra fingers or hand/prop intersection | Remove intricate hand action | Lower motion; keep composition | Use a reaction or prop insert |
| Flicker or texture boil | Shorten to 3–5s | Lock camera and light | Change route; 4K does not repair temporal errors |
| Lip sync cannot be corrected | Shorten to one sentence per shot | Record dialogue before picture | Move to post voice and lip sync |
| Text or logo is garbled | Remove it or plan post typography | Confirm no real brand appears | Shoot a clean label |
| Action lands but face drifts | Reduce motion and add a front ref | One-variable draft retest | Use a reaction shot; do not batch finals |
| Two 720p selects do not cut | Compare eyeline and light with neighbours | Rerun one select | Change the cut point in storyboarding |
| Account lacks the target format | Lower the tier or change channel | Verify actual export settings | Record the delivery limitation |

## Complete worked example: S04 through three passes

Input: S04 is a 6s living-room over-shoulder at 9:16. C01 sets down the box and says, "It broke years ago. Why keep fixing it?" Refs are `C01_front_v03;C02_front_v02;SET01_wide`; soft window light comes from camera left. The action ends on the father so S05 can continue.

Draft: record the actual route/version, run 480p/6s once and check only box contact, C01 identity/collar and final eyeline. If the hand intersects the box, replace carry and place with set down; keep every other parameter fixed and rerun once.

Select: after the draft passes, run two 720p/6s takes with the same refs. Retain A and reject B for a specific reason such as excessive expression. Write the selected take back to the storyboard state.

Final: run two 1080p/6s takes from the accepted select, compare landing and continuity with S03/S05, and choose one final. Log both real filenames, route/version, settings, date, actual invoice amount or clearly marked estimate, and QC result.

Boundary: this example only opens the audio/edit gate for S04. The batch still needs at least 12/16 usable shots, identity continuity in at least eight character shots and a cost record for every select/final. No price or pass result is invented here.

## Boundaries: redesign instead of forcing generation

- Multi-person transfers, close body contact, continuous occlusion and fast head turns should be split or replaced with reactions.
- Readable text, labels and UI need live action or post composition; the model may provide a clean background only.
- Advertised 4K or duration is not actual account access. Verify the exported file and invoice.
- A 480p approval is not final QC, and a 4K rerun cannot repair identity or physics.
- Native video audio is reference material until dialogue, rights and loudness pass the audio page.

## Continuity review before handoff

- Character: face, hairstyle, earring and costume collar remain stable in at least eight character shots.
- Light: direction, colour temperature and intensity do not jump between neighbours.
- Props: envelope, radio and box keep the same state and screen direction.
- Set: door, window and furniture do not become a different room.
- Motion: a character moving screen right does not suddenly travel screen left without a motivated cut.

## Prerequisites

- The storyboard has frozen IDs, durations, subjects, dialogue and framing; both character packs have passed 3×3 identity review.
- Primary and backup routes are checked for actual resolution, duration, reference input, audio, commercial terms and concurrency; advertised 4K is not an account entitlement.
- A cloud account or suitable local environment is available, with at least 20GB free storage; SSD is preferred for video.
- Files follow `S01_T01_A_draft` , with 01\_brief, 02\_shots, 03\_select and 04\_records folders; failures are retained.
- Budget gates are set: one 480p draft per shot, two 720p selects, two to three 1080p finals, and at most two single-variable retest rounds.

## Steps

1. Group sixteen shots into dialogue, action, atmosphere, product and insert types.
2. Assign one primary and one backup candidate per group in the storyboard.
3. Run one 480p draft per shot and name it by shot and take.
4. Reject structural failures; retain the files and failure class.
5. Run two 720p takes for each passing draft.
6. Review identity, costume, light, prop and motion continuity.
7. Run two to three 1080p finals only for selected shots.
8. Copy select/final to 03\_select; retain rejects in 02\_shots.
9. Log route, settings, seconds, unit price and actual or estimated cost per take.
10. Export a shot manifest keyed to S01–S16 for editing.

## Copy-ready prompts / settings

**Dialogue close-up skeleton**

```text
Subject: ____ (approved character card and master reference).
Costume and accessories: fixed to the card.
Action: one action, such as look toward the door.
Frame: close-up, eye level, locked-off.
Light: soft window light from camera left; natural skin.
Style: restrained realistic drama; no glossy advertising finish.
Duration: 6 seconds, 9:16.
References: approved front and side images plus the location plate.
Negative: identity change, extra hands, generated text, brand logos, sudden zoom.
```

**Atmosphere skeleton**

```text
Location and time: ____.
No people. One physical event, such as a curtain moving in the wind.
Frame: wide, level horizon, slow push-in.
Light: one stated source and colour temperature.
Style: realistic, restrained saturation.
Duration: 5 seconds, 9:16.
Negative: people, text, camera roll, excessive sharpening, background cuts.
```

## Checks

- Sixteen select/final rows are accounted for and at least twelve shots pass cut review; failed rows have dispositions.
- Every take records route/version, resolution, duration, refs, parameters, date, file and actual or estimated cost.
- Draft, select and final stages are not skipped; finals derive from accepted 720p selects.
- Identity remains stable in at least eight character shots and refs trace to approved packs.
- Neighbouring shots match light, prop state, movement direction and cut point.
- Every clip has usable heads and tails with no black frame, sudden zoom, obvious repeated frame or unrepairable text.
- The batch log maps one-to-one to 03\_select; rejected files remain in 02\_shots.
- Actual account output, model version and commercial terms are recorded without presenting advertised specs as tests.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Face breaks or changes | Wrong ref version or excessive profile | Restore the approved master | Reduce motion or use a frontal close-up |
| Hand intersects the box | Intricate action in one shot | Change carry-and-place to set down | Use a prop or reaction insert |
| Flicker and jitter | Long shot, high motion or low resolution | Split to 3–5s and reduce motion | Change route and rerun a draft |
| Text is garbled | Sign, phone or document in frame | Redesign without readable text | Add exact type in post or shoot a blank label |
| Objects intersect | Multi-person interaction or passing | Split into two shots | Use a reaction shot |
| Costume changes | Refs and character card disagree | Fix colour, material and neckline | Add costume ref and roll back the batch |
| 720p takes do not join neighbours | Eyeline or action landing mismatch | Compare adjacent shots and alter the cut | Regenerate the junction shot |
| Invoice and log disagree | Estimates treated as actuals or retries omitted | Reconcile line by line with the bill | Freeze budget and complete failure records |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Sixteen 480p drafts | ¥20–60 | One draft per shot; planning allowance |
| Thirty-two 720p selects | ¥80–200 | Two per shot including rejects |
| Thirty-two 1080p finals | ¥100–250 | Two per shot including retries |
| Episode generation total | ¥200–450 | Before voice and editing; reconcile with actual bills |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [English shot batch record](../../assets/templates/en/shots-record.md) Sixteen-shot overview, take log, decisions, continuity, cost and retry limits
- [English route test card](../../assets/templates/en/model-test-card.md) Compare candidate routes on the same shot and record actual limits and cost

## Next

After selection, go to [/drama/audio/](../zh/audio.md). Record dialogue first, then lip sync; do not begin with music.

**相关阅读**

- [Character →](../zh/character.md)
- [Audio →](../zh/audio.md)
- [Edit →](../zh/edit.md)
- [Models →](../../models/zh/index.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Seedance 2.5 specification](https://www.seedance.tv/zh/seedance-2-5)
- [Kling API reference](https://help.aliyun.com/zh/model-studio/kling-video-generation-api-reference/)
- [ComfyUI H3 tutorial](https://docs.comfy.org/tutorials/video/minimax/minimax-h3)
