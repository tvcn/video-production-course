---
id: shoot.exposure.log-footage.en
site: shoot
type: article
lang: en
route_role: core
translation_key: shoot.exposure.log-footage
translation_status: reviewed
title: 'Log Footage: Shoot for the Grade'
summary: Log is not 'flat looks pro'; it preserves highlights and shadows for post,
  if exposure and color are handled.
slug: log-footage
aliases:
- log-footage
canonical_site: shoot
canonical_path: /en/article/log-footage/
status: published
diagram: /images/diagrams/en/log-footage.svg
diagram_alt: 'Structure diagram for Log Footage: Shoot for the Grade.'
diagram_caption: Watch "Expose the face slightly above middle gray and" and "Keep
  highlights below the ceiling; do not blow"; judge whether highlights, skin and sound
  survive together.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Shoot Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [shoot.lighting.mixed-light, shoot.multicam.multicam-live, post.color.color]
source_kind: sourced
sources:
- S31
- S52
- S53
- S50
---
<!-- DEEP_DIVE_START -->
<p>Log is not "brighter is better." Expose with one to one-and-a-half stops of highlight headroom, midtones in the middle of the waveform; shadows may underexpose but must not crush. Use false color or zebra, not the monitor LUT.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="log-footage-core">
  <img src="/images/diagrams/en/log-footage.svg" alt="Structure diagram for Log Footage: Shoot for the Grade.">
  <figcaption>Watch "Expose the face slightly above middle gray and" and "Keep highlights below the ceiling; do not blow"; judge whether highlights, skin and sound survive together.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="shoot-log-footage-deep-check">
  <img src="/images/diagrams/en/shoot-log-footage-check-en.svg" width="1280" height="720" alt="Log Footage: Shoot for the Grade three-step field check diagram">
  <figcaption>Compare these three checks before starting: Expose the face slightly above middle gray…; Keep highlights below the ceiling. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Apply the conversion LUT first, then primary and look.

Conclusion:Log is not 'flat looks pro'; it preserves highlights and shadows for post, if exposure and color are handled.

<p><strong>Log protects highlights, then midtones</strong></p>
<p>Apply the conversion LUT first, then primary and look. Do not use one LUT across different cameras and ISOs.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Expose the face slightly above middle grey and use the waveform to keep highlights off the ceiling | Log is not free latitude. Noise still exists at high ISO; light the scene rather than lifting in post |
| Field conditions | Field practice: Expose the face slightly above middle grey and use the waveform to keep highlights off the ceiling | Do not treat a flat image as a style; without correct exposure and color management, Log is harder to rescue |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Log is not free latitude. Noise still exists at high ISO; light the scene rather than lifting in post.</p>

## Do this

<p>Expose the face slightly above middle grey and use the waveform to keep highlights off the ceiling. Shoot a color chart before the take so post has a reference.</p>

<p>Log is not a "flat look"; it reserves highlight and shadow range for post, provided exposure and color management are right. Shoot for the grade.</p><ol><li>Expose the face slightly above middle gray and confirm on the waveform.</li><li>Keep highlights below the ceiling; do not blow the sky for a brighter face.</li><li>Shoot a color chart before rolling to give post a transform reference.</li></ol>

## Worked example

Conditions: Log is not 'flat looks pro';

| Step | Operation | Observable result |
|---|---|---|
| 1 | Expose the face slightly above middle gray and confirm on the waveform | Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped |
| 2 | Keep highlights below the ceiling; do not blow the sky for a brighter face | A color chart was shot for every setup and post can apply one transform |
| 3 | Shoot a color chart before rolling to give post a transform reference | You can state the exposure intent of the Log take instead of "we'll fix it later |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

Worked example: 10 bit S-Log exposed at 2 stops keeps 2 additional stops of highlight detail; a 14 stops scene fits with 4 stops of latitude left.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Log is not free latitude. | Expose the face slightly above middle gray and confirm on the waveform | Keep highlights below the ceiling; do not blow the sky for a brighter face | Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped |
| Do not treat a flat image as a style; without correct exposure and color management, Log is harder to rescue | Shoot a color chart before rolling to give post a transform reference | Check 1 is only staged ("Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped | A color chart was shot for every setup and post can apply one transform |
| Log is not 'flat looks pro'; | Apply the conversion LUT first, then primary and look. | Do not treat a flat image as a style; without correct exposure and color management, Log is harder to rescue | You can state the exposure intent of the Log take instead of "we'll fix it later |

## Failure and fix

<p>Do not treat a flat image as a style; without correct exposure and color management, Log is harder to rescue.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("A color chart was shot for every setup and post can apply one transform"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not treat a flat image as a style; without correct exposure and color management, Log is harder to rescue.</li></ul>

## Reusable output

<a href="../../assets/templates/log-footage-record.en.md" download>Download the Log Footage: Shoot for the Grade work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Log is not free latitude.", with "Expose the face slightly above middle gray and confirm on the waveform" as the first action and "Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Expose the face slightly above middle gray and confirm on the waveform.". If any of the three items does not match, return to step one and write down why.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped.</li><li><strong>2.</strong> A color chart was shot for every setup and post can apply one transform.</li><li><strong>3.</strong> You can state the exposure intent of the Log take instead of "we&#x27;ll fix it later."</li></ul>

<ul><li>Skin sits slightly above middle gray, shadows are not crushed, and highlights are unclipped.</li><li>A color chart was shot for every setup and post can apply one transform.</li><li>You can state the exposure intent of the Log take instead of "we'll fix it later."</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Shoot three 10-second takes by the same window, changing only "Expose the face slightly above middle gray and". Compare highlights, skin and background; keep the one that is editable.</p>





<figure class="article-photo" data-media-id="photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-dieter-h" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-dieter-h-400.webp 640w, /assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-dieter-h-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-1992-04-24-filmklappe-filmschindel-gedanken-dieter-h-800.webp" alt="Licensed stock context photo related to Log Footage: Shoot for the Grade (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Log Footage: Shoot for the Grade. <span class="media-credit">Photo: Bernd Schwabe · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-shoot-wilfredlucasonset" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-shoot-wilfredlucasonset-400.webp 640w, /assets/media/derived/photo-shoot-wilfredlucasonset-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-shoot-wilfredlucasonset-800.webp" alt="Licensed stock context photo related to Log Footage: Shoot for the Grade (not a test of this page)" width="1280" height="1021" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Log Footage: Shoot for the Grade. <span class="media-credit">Photo: Unknown authorUnknown author · Public Domain · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Data Security: Client Privacy and Leaks](https://context.tvcn.org/en/article/data-security/) upstream, [Pacing Is Not Speed; It Is When They Want the Next Line](https://post.tvcn.org/en/article/edit-pacing/) downstream and [Waveform: Exposure You Can Measure](https://shoot.tvcn.org/en/article/waveform/) sideways.

## References and further reading

- [S31] [ARRI: Cine Systems](https://www.arri.com/en/cine-systems) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Log protects highlights, then midtones" section against ARRI camera, lens and lighting documentation, not a general shooting tutorial; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261026115840/https://www.arri.com/en/cine-systems)
- [S52] [ARRI: ALEXA 35](https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against ALEXA 35 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260514141416/https://www.arri.com/en/camera-systems/cameras/legacy-camera-systems/alexa-35)
- [S53] [Sony: FX6](https://pro.sony/ue_US/products/handheld-camcorders/ilme-fx6v) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against FX6 official specs, not independent testing; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
<!-- SOURCES_END -->

