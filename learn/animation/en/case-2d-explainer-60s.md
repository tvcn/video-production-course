---
id: animation.case.case-2d-explainer-60s.en
site: animation
type: case
lang: en
route_role: core
translation_key: animation.case.case-2d-explainer-60s
translation_status: reviewed
translation_reviewed: 2026-12-16
title: "Case breakdown: 8-layer structure of a 60-second 2D explainer animation"
summary: "A 60-second 2D explainer built in four 15-second sections with at most eight layers: one action per section, with subtitles and graphics handed off as separate layers."
slug: case-2d-explainer-60s
aliases: [case-2d-explainer-60s]
canonical_site: animation
canonical_path: /en/article/case-2d-explainer-60s/
status: published
difficulty: beginner
stage: animation
format: case-study
diagram: /images/diagrams/en/cr-case-2d-explainer-60s-en.svg
diagram_alt: "Four-step check diagram for Case breakdown: 8-layer structure of a 60-second 2D explainer animation"
diagram_caption: "See four 15-second sections and the eight-layer stack: one action per section and subtitles on a separate layer."
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
---
<!-- DEEP_DIVE_START -->
<p>Task: a two-person team has 4 days to make a 60-second 2D explainer in four 15-second sections, keeping the film to eight layers or fewer and delivering an editable layered project.</p>
<!-- DIAGRAM_START -->
## Diagram
<figure data-media-id="case-2d-explainer-60s-core">
  <img src="/images/diagrams/en/cr-case-2d-explainer-60s-en.svg" width="1280" height="720" alt="Four-step check diagram for Case breakdown: 8-layer structure of a 60-second 2D explainer animation">
  <figcaption>See four 15-second sections and the eight-layer stack: one action per section and subtitles on a separate layer.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer
Answer: split 60 seconds into four 15-second sections, each explaining one action; fix the stack at eight layers background, character, prop, arrow, subtitle, title, number and mask, with subtitles editable on their own.

## When to use it
| Condition | How to confirm | Not suitable |
|---|---|---|
| 60-second film in 4 sections within 8 layers | Storyboard and layer panel | Explainers needing complex 3D space |
| 2 characters with subtitles on a separate layer | Layered project check | Interview animation with sentence-level lip-sync |

## How to do it
1. Split 60 seconds into four 15-second sections; each states one action and one number, with only four keywords in the whole film.
2. Create eight named layers, give characters two loop actions of no more than 24 frames each.
3. Keep each subtitle under 45 characters in the lower safe area; hide the subtitle layer and export one clean version.
4. Export a 24fps 1080p master, check layer count, subtitles and safe areas section by section, then deliver the layered project.
<a href="../../assets/templates/case-2d-explainer-60s-record.en.md" download>Download the record template (Markdown)</a>

## Worked example
Conditions: 60 seconds, 4 sections, 24fps, 8 layers max. Recalc: 4 sections x 15 seconds = 60 seconds and 4 x 24fps x 15 = 1440 frames; at 45 characters per subtitle the film carries at most 180 characters; exports are 2 videos plus 1 project. Retest: every section shows 8 layers in the panel.

## Decision table
| Situation | First action | How to verify |
|---|---|---|
| A section of the 60-second 2D explainer introduces 2 new terms | Cut one term and move the next to the following section | Each section keeps 1 action and 1 number |
| Subtitle runs past 45 characters | Cut adjectives, keep the action and number | Subtitle stays within 2 lines at phone width |
| Character loop jumps | First and last frames are misaligned | Start and end positions differ by no more than 2 pixels |
| Clean version still shows title and number | Only the subtitle layer was hidden | Clean version keeps characters and props only |

## Failure and fix
- Symptom: Arrow points at the wrong prop; Cause: Keyframes are off by 3 frames; Fix: Shift the arrow in-point 3 frames later and recheck.
- Symptom: Subtitle covers a hand; Cause: Placed outside the lower safe area; Fix: Move it up 40 pixels and check on phone width.
- Symptom: Export exceeds 80 MB; Cause: Bitrate set to 16 Mbps; Fix: Re-export at 8 Mbps and check text sharpness.

<figure data-media-id="animation-case-2d-explainer-60s-deep-check">
  <img src="/images/diagrams/en/animation-case-2d-explainer-60s-check-en.svg" width="1280" height="720" alt="Case breakdown: 8-layer structure of a 60-second 2D explainer animation — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "A section of the 60-second 2D explainer introduces 2 new terms", with "Cut one term and move the next to the following section" as the first action and "Each section keeps 1 action and 1 number" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Film runs 60 seconds in four 15-second sections, 1440 frames total" and note the date, conditions and observed result while running "Split 60 seconds into four 15-second sections; each states one action and one number, with only four keywords in the whole film.". If any of the three items does not match, return to step one and write down why.

## Acceptance
- [ ] Film runs 60 seconds in four 15-second sections, 1440 frames total
- [ ] Exactly 8 layers with subtitles on their own layer
- [ ] Each section covers 1 action and 1 number
- [ ] Each subtitle stays under 45 characters and clear of the subject
- [ ] All 3 deliverables: master, clean version and layered project
- [ ] Loop start and end frames differ by no more than 2 pixels

## Same-site next reads
<a href="../case-loop-game-asset/">Case breakdown: delivering an 8-frame looping game prop at 24fps</a> · <a href="../path-2d-short/">7-day 2D short film learning path</a>
<p>Further reading: <a href="https://animation.tvcn.org/en/article/2d-animation/">2D animation basics</a> · <a href="https://animation.tvcn.org/en/article/animation-principles/">12 animation principles</a></p>
## Retest record

| Field | Record |
|---|---|
| Date | Logged 2026-12-16; retest every 6 months or when conditions change |
| Conditions | 60-second film in 4 sections within 8 layers (confirm by: Storyboard and layer panel) |
| Equipment and setting | Split 60 seconds into four 15-second sections |
| Observed result | Film runs 60 seconds in four 15-second sections, 1440 frames total |
| Failure condition | Symptom: Arrow points at the wrong prop; Cause: Keyframes are off by 3 frames; Fix: Shift the arrow in-point 3 frames later and recheck. |



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-5" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-5-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-5-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-5-800.webp" alt="Licensed stock context photo related to Case breakdown: 8-layer structure of a 60-second 2D explainer animation (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: 8-layer structure of a 60-second 2D explainer animation. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca-400.webp 640w, /assets/media/derived/photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-damon-shelton-capturing-the-last-of-us-motion-ca-800.webp" alt="Licensed stock context photo related to Case breakdown: 8-layer structure of a 60-second 2D explainer animation (not a test of this page)" width="1280" height="850" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Case breakdown: 8-layer structure of a 60-second 2D explainer animation. <span class="media-credit">Photo: Official GDC · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: this is a TVCN teaching exercise. Values, steps and filenames are exercise settings, not field measurements or client results; method limits follow the linked TVCN guides.
<!-- SOURCES_END -->
