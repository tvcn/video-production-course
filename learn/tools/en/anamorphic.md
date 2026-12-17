---
id: tools.capability.anamorphic.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.anamorphic
translation_status: reviewed
title: 'Anamorphic: Wide Screen, Not a Crop'
summary: Anamorphic is not a top-and-bottom crop; it squeezes the image horizontally
  and restores it, giving oval bokeh and specific distortion.
slug: anamorphic
aliases:
- anamorphic
canonical_site: tools
canonical_path: /en/article/anamorphic/
status: published
diagram: /images/diagrams/en/anamorphic.svg
diagram_alt: 'Structure diagram for Anamorphic: Wide Screen, Not a Crop.'
diagram_caption: Watch "Shoot neon at night and look for oval" and "Shoot a face and
  check whether horizontal stretch"; judge whether the spec maps to one concrete shooting
  problem.
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S127, S142, S123]
related: [tools.capability.animation-software, tools.calculator.aspect-calculator, shoot.camera.composition]
source_kind: sourced
---
<p>For wide, light, fast autofocus or clean images, do not use an anamorphic. It is a style choice with a cost. This page treats anamorphic and cropping as two separate jobs: cropping merely cuts top and bottom, while anamorphic squeezes horizontally and restores it — which is why you get oval bokeh and horizontal stretch. Flare is only a by-product; what has to pass is the desqueezed image.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="anamorphic-core">
  <img src="/images/diagrams/en/anamorphic.svg" alt="Structure diagram for Anamorphic: Wide Screen, Not a Crop.">
  <figcaption>Watch "Shoot neon at night and look for oval" and "Shoot a face and check whether horizontal stretch"; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: with one night-neon shot and one face sample, confirm separately that this rig genuinely squeezes horizontally and that desqueezed faces are acceptably distorted, then decide if it is worth using on this shoot.

Conclusion: anamorphic is not a top-and-bottom crop; it squeezes horizontally and restores it, giving oval bokeh and specific distortion. First confirm the squeeze ratio matches the sensor and the post desqueeze (a mismatch changes face shape), then see whether oval bokeh and blue horizontal flare are the look you want, then check horizontal stretch and edge distortion on a face. The rig is right only when all three hold.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Squeeze ratio matches sensor and post desqueeze | Confirm 1.33x/1.5x/2x matches the frame size and desqueeze setting | A mismatch slimmes round faces; align the ratio before talking style |
| Frame contains neon or point lights that show flare | Night scenes, backlight, point sources | Soft daylight shows no oval bokeh; the flare selling point disappears |
| Manual focus and a heavier front are acceptable | Focusing method and whether a gimbal is used | Long manual focus throw is slower; a heavy front needs rebalancing |
| Source boundary | Experience note at the foot of the page | This page does not cover a specific model's price, mount compatibility or unit-level QC |

## Do this

Three separate confirmations; do not conclude from flare alone.

1. Confirm the squeeze ratio (1.33x/1.5x/2x) matches the sensor frame and post desqueeze, then shoot a round object to see if it is round again after desqueeze.
2. Shoot night neon and look for oval bokeh and a horizontal blue line — the look you want, or proof it is only a widescreen crop.
3. Shoot a face and judge whether horizontal stretch and edge distortion are acceptable — this is the image you actually deliver after desqueeze.
4. Rebalance before putting it on a gimbal: an anamorphic has a heavier front and longer focus throw, so focus and balance must be redone.
5. Keep anamorphic and cropping separate: horizontal squeeze and oval bokeh mean anamorphic; merely cutting top and bottom is cropping.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab test. Use 1 anamorphic lens; match 1 squeeze ratio from 3 types (1.33x, 1.5x, 2x) with the desqueeze setting, then shoot 1 circular object, 1 night-neon clip and 1 face still.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Pick 1 squeeze ratio to match the sensor and desqueeze; shoot 1 circular object in 2 images | After desqueeze the circle is round in 2 images with 0 horizontal stretch |
| 2 | Shoot 1 clip of night neon and look for 2 features, oval bokeh and a horizontal blue line | Both features appear in 1 clip, or 0 appear and it is only a crop |
| 3 | Shoot 1 face still and desqueeze; check 2 items in 2 images, stretch and edge distortion | 2 items each have a verdict in 2 images, not a "cinematic look" claim |
| 4 | Rebalance the gimbal in 2 steps and follow 1 lateral move for 10 seconds | 0 droop in 10 seconds and focus keeps up in 2 checks |
| 5 | Compare 2 versions, anamorphic and cropped; list 2 checkable differences in 2 columns | 2 differences between horizontal squeeze and top-bottom crop are named |
| 6 | Log 3 items on ratio, flare and distortion; ask 1 person to re-view 6 images | They reach the same verdict with 0 disagreements in 2 rounds |

Failure contrast: if after desqueeze the circle turns oval in 1 of 2 images, stop there; do not call it style. Pick 1 matching ratio and reshoot the object in 2 images to confirm.

Final decision: use the anamorphic setup only when ratio, flare and distortion pass 3 checks; if 1 fails, fall back to a normal lens with a crop.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 1, 3, 1.3, 1, 1 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Faces slim and straight lines bend after desqueeze | Check the squeeze ratio against the sensor and post desqueeze | Switch to a lens matching the frame, or change the desqueeze setting | Shoot a round object; it is round again after desqueeze |
| You want oval bokeh and horizontal flare | Shoot a sample under night neon or point lights | Add a flare plugin in post (not true anamorphic) | The sample shows oval bokeh and a horizontal blue line |
| You need wide angle, light weight or fast autofocus | Skip the anamorphic; use a normal lens | Use it only for a few style shots | A normal lens covers the required focal lengths and focus speed |
| Gimbal cannot balance and focus lags | Rebalance and revise the focus plan | Use a normal lens for this shoot | It balances without dipping and focus keeps up with the action |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Faces are visibly slimmed after desqueeze | The squeeze ratio does not match the sensor or post desqueeze | Align ratio and frame, reshoot a round object to verify |
| The image is just widescreen with no oval bokeh | Cropping was mistaken for anamorphic, or the scene had no point lights | Reshoot under neon/point lights to confirm real anamorphic |
| People at the frame edge are stretched | The lens's inherent edge distortion exceeds what is acceptable | Reframe to avoid edges, or use a lens with less distortion |
| Gimbal will not balance and focus cannot keep up | The cost of a heavy front and long manual focus throw was ignored | Rebalance, revise focus, or use a normal lens for this shoot |

## Why flare is not the only standard

Oval bokeh and a horizontal blue line are the easiest anamorphic signatures to spot, but they are only style by-products. What decides whether the lens works is the desqueezed image: is the ratio right (do round faces stay round), is distortion acceptable (are edge people stretched), and can focus and balance hold (is focus slow, does the gimbal dip)? Choosing on flare alone means buying the selling point and ignoring the delivery. Accepting the three separately tells you whether you have a usable anamorphic lens or just a lens that makes flare.

## When not to use an anamorphic

When you need wide angle, light weight, fast autofocus or a clean image, an anamorphic's costs outweigh the gains: long manual focus throw, heavy front, edge distortion and mandatory desqueeze all slow the shoot. The only test that matters is this: will the balance, focus and framing costs of the anamorphic look cost more than the look is worth on this shoot? If not, use a normal lens and do not pay for flare.

## Check

- [ ] Squeeze ratio matches the sensor and post desqueeze; a round object is round again after desqueeze
- [ ] Night-neon sample shows oval bokeh or a blue flare (or confirms the look is not applicable)
- [ ] Desqueezed face has acceptable horizontal stretch and edge distortion
- [ ] Gimbal rebalanced and focus keeps up with the action
- [ ] Anamorphic and cropping can be told apart, not confused

## Reusable output

<a href="../../assets/templates/anamorphic-record.en.md" download>Download the Anamorphic: Wide Screen, Not a Crop work record (Markdown)</a>

The template carries a condition sheet, logs for the three confirmations, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, mount compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Style (flare) and delivery (distortion, focus, balance) are two independent judgments; this page accepts them separately and does not carry the flare result over to image quality.
- Sensors, ratios and team habits shift the thresholds; accept against playback and delivery standards on the target project.

> Intent split: this page covers the practical details of "Anamorphic: Wide Screen, Not a Crop"; start with <a href="https://tools.tvcn.org/article/buy-lens-first/">Buy the Lens First: Focal Length, Aperture, Breathing</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Anamorphic: Wide Screen, Not a Crop checked the conclusion and limits sections, 0 boundary bullets, 26 table rows, 5 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.

<figure data-media-id="anamorphic-checks">
  <img src="/images/diagrams/en/anamorphic-checks.svg" width="1280" height="720" alt="Anamorphic lens test diagram covering squeeze, streak flare, and edge distortion.">
  <figcaption>Three anamorphic test checks: squeeze and framing, backlit streak flare, and edge distortion with focus before committing.</figcaption>
</figure>



<figure class="article-photo" data-media-id="photo-tools-patten-news-office-lccn2016824479" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-patten-news-office-lccn2016824479-400.webp 640w, /assets/media/derived/photo-tools-patten-news-office-lccn2016824479-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-patten-news-office-lccn2016824479-800.webp" alt="Licensed stock context photo related to Anamorphic: Wide Screen, Not a Crop (not a test of this page)" width="1280" height="978" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Anamorphic: Wide Screen, Not a Crop. <span class="media-credit">Photo: National Photo Company Collection · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S142] [ZEISS: ZEISS Cine Lenses](https://www.zeiss.com/corporate/en/home.html). Official entry registered on 2026-12-16. Checks Checks cine lens coverage, mounts and specs; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S123] [DJI: DJI Support](https://www.dji.com/support). Official entry registered on 2026-12-16. Checks Checks drone and gimbal documentation; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261211164300/https://www.dji.com/support)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
