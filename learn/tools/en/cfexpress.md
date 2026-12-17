---
id: tools.capability.cfexpress.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.cfexpress
translation_status: reviewed
title: 'CFexpress: Speed and Heat'
summary: Check sustained write and heat, not peak speed; on long takes, thermal throttling
  hurts before capacity.
slug: cfexpress
aliases:
- cfexpress
canonical_site: tools
canonical_path: /en/article/cfexpress/
status: published
diagram: /images/diagrams/en/cfexpress.svg
diagram_alt: 'Work map for CFexpress: Speed and Heat: answer, steps and acceptance.'
diagram_caption: 'Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S134, S127, S131]
related: [tools.capability.cine-camera, tools.capability.cloud-render, shoot.camera.composition]
source_kind: sourced
---
<p>For low-bitrate stills or short clips, do not pay for the fastest spec. Once the card exceeds the camera's write ceiling, extra speed does not become image quality. This page treats peak speed and sustained write as two separate jobs: first match the camera's write ceiling, then test whether sustained write drops, then size capacity for a day of footage. The card is usable only when all three hold — reading the advertising number as one lump is how a long take stops midway.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="cfexpress-core">
  <img src="/images/diagrams/en/cfexpress.svg" width="1280" height="700" alt="Work map for CFexpress: Speed and Heat: answer, steps and acceptance.">
  <figcaption>Read from the answer: confirm conditions, reproduce with the steps, then use the checklist. Original TVCN teaching diagram, not a lab test or vendor claim.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="camera-choice-core">
  <img src="/images/diagrams/en/camera-choice.svg" width="1280" height="720" alt="Comparison diagram of CFexpress: Speed and Heat and How to Choose a Camera: Constraints Before Brands.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/camera-choice/">How to Choose a Camera: Constraints Before Brands</a>: check whether Delivery, duration, mobility, lenses, power, media and budget ar, then verify Check sustained write and heat, not peak speed here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with one maximum-bitrate recording and one sustained-write copy to an SSD, check separately whether the card drops mid-take and whether the camera can use its speed, then decide if a faster spec is worth paying for.

Conclusion: match the camera's write ceiling first, then test sustained write and heat, then size for dual-card backup. The advertised peak holds for seconds; a long take runs on sustained write. When the card is faster than the camera's write ceiling, the extra money does not become image quality. If any of the three fails, change the card or lower the bitrate — do not let "the box says it records for hours" override the test.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Camera supports CFexpress and the target bitrate is known | Official camera specs and the chosen recording format/bitrate | A faster card is still capped by the camera; check the camera before the card |
| Longest single take and recording density | How long the longest shot runs and how many takes in a row | Short clips and low-bitrate stills hide thermal throttling; only long takes expose it |
| Reader and copy-chain cooling | Whether the reader has a heatsink; how many cards you copy in a row | The card holds speed but the reader drops — the fault is the reader, not the card |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, firmware compatibility or unit-level QC |

## Do this

Three separate tests, each with a record. Do not change the card and the bitrate at once.

**Step one: match the camera's write ceiling**

1. Check the official camera specs for the actual bitrate of your format and which CFexpress type (A/B/C) it accepts.
2. If the card's sustained write is far above the camera's ceiling, the extra speed is unusable — buy to the ceiling, not to the peak number.

**Step two: test sustained write and heat**

3. Record ten minutes at the format's highest bitrate; note any stop and feel the card temperature.
4. Copy to an SSD and watch for a sharp drop in the sustained-write curve as the card warms.
5. If it stops or drops: swap in another card and repeat first; if it still drops, lower the bitrate — change one variable at a time.

**Step three: size for dual-card backup**

6. Size the card count from a real day's footage plus dual-card backup, not the advertised "record time."
7. Record this card's usable boundary on this camera (highest bitrate × take length that holds) as the basis for the next shoot.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab test. Use 1 CFexpress body and 2 cards with different advertised speeds; record 10 minutes at the highest bitrate and copy to 1 SSD; size the card count for 2 copies.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Look up 1 body write limit and 1 target bitrate; confirm 1 card type | The write limit has 1 clear number and the type matches |
| 2 | Record 10 minutes at top bitrate; log 2 items, stops and card temperature | 0 stops in 10 minutes and 1 temperature reading |
| 3 | Copy to 1 SSD and read 1 sustained-write curve | The curve shows 0 clear drops as the card warms |
| 4 | Swap in 1 other card and record 10 minutes at the same bitrate | 1 verdict says the drop follows the card or the body |
| 5 | Size cards from 8 hours of footage a day and 2 copies | 1 card count emerges, not an advertised recording time |
| 6 | Log 1 usable boundary (bitrate x duration) and ask 1 person to retest 10 minutes | They reproduce the boundary with 0 questions |

Failure contrast: if recording stops during the 10 minutes in step 2, switch to 1 card with enough sustained write and record 10 minutes again at the same bitrate; do not choose by advertised duration.

Final decision: keep the cheapest card that records 10 minutes without a stop, shows 0 copy drops and holds 2 copies; buy a faster grade only if it truly records longer.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 10, 1, 2, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| High-bitrate take stops midway and the card is hot | Switch to a card with adequate sustained write and better cooling | Lower the recording bitrate or frame rate | Re-record ten minutes at the same bitrate without stopping |
| The card holds, but the SSD copy slows or the reader drops | Use a cooled reader and copy cards one at a time | Let the card cool before copying | Copying several cards in a row no longer drops |
| The card's claimed speed far exceeds the camera's write ceiling | Buy a cheaper card sized to the camera's ceiling | Put the budget into capacity or a second card | Both cards record identical files at the same bitrate |
| Only low-bitrate stills or short clips | Do not buy the top spec | Prioritise capacity and reliability | Card count from a day's footage plus dual backup is enough |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| A long take stops halfway | The claimed figure was peak speed; sustained write cannot hold the bitrate | Use a card with adequate sustained write, or lower the bitrate and retest for ten minutes |
| Fine for the first minutes, then frames drop | Rising card temperature triggered thermal throttling | Use a better-cooled card, lower the bitrate, or record in segments |
| The card holds speed but the reader drops midway | The reader lacks cooling; the card is not at fault | Use a cooled reader, copy cards separately, avoid sustained full load |
| The fastest card did not improve image quality | The card is faster than the camera's write ceiling; the extra speed is unusable | Buy to the camera's ceiling; spend the saving on capacity or a second card |

## Why peak speed is not a long-take metric

The advertised peak usually holds only for a short burst, on an empty card, at low temperature; a long take runs on sustained write — whether the bitrate holds steady for the whole shot. The two are measured differently: peak reads the instant maximum, sustained write reads whether the curve drops after a few minutes. Choosing on peak shows nothing in a short clip, but stops a long take midway. So whether this card works is decided by ten minutes at your bitrate on your camera, not by the largest number on the box.

## When not to buy the top spec

For low-bitrate stills, short clips, or a camera with a low write ceiling, the extra speed of a top-spec card is unusable. Put the money into capacity and reliability instead: size the card count from a day's footage plus dual backup and pick a stable model whose sustained write is sufficient. The only test that matters is this: will the shots you lose to insufficient card speed cost more than the upgrade? If not, do not upgrade.

## Check

- [ ] Ten minutes at the format's maximum bitrate with no stop, and temperature recorded
- [ ] Sustained-write curve to the SSD shows no sharp drop
- [ ] Card speed matches the camera's write ceiling; no money paid for unusable speed
- [ ] Card count sized from a day's footage plus dual backup, not advertised record time
- [ ] Before/after records exist for each fix (card swap, bitrate reduction)

## Reusable output

<a href="../../assets/templates/cfexpress-record.en.md" download>Download the CFexpress: Speed and Heat work record (Markdown)</a>

The template carries a condition sheet, logs for the three tests, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, card-type/firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Peak speed, sustained write and heat are three independent issues; this page tests them separately and does not carry a conclusion from one over to another.
- Cameras, bitrates and team habits shift the thresholds; accept against playback and delivery standards on the target project.



<figure class="article-photo" data-media-id="photo-tools-will-thomas-photographer-on-location-in-western-nort" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-will-thomas-photographer-on-location-in-western-nort-400.webp 640w, /assets/media/derived/photo-tools-will-thomas-photographer-on-location-in-western-nort-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-will-thomas-photographer-on-location-in-western-nort-800.webp" alt="Licensed stock context photo related to CFexpress: Speed and Heat (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: CFexpress: Speed and Heat. <span class="media-credit">Photo: WillThomas · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S134] [Fujifilm: Fujifilm X Support](https://fujifilm-x.com/en-us/support/). Official entry registered on 2026-12-16. Checks Checks camera manuals and firmware downloads; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20260609234630/http://www.fujifilm-x.com/en-us/support/)
- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S131] [B&H: B&H Explora](https://www.bhphotovideo.com/explora). Official entry registered on 2026-12-16. Checks Checks gear buying and technical primers; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206062655/https://www.bhphotovideo.com/explora/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
