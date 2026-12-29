---
id: main.method.method-dark-footage.en
site: main
type: template
lang: en
route_role: core
translation_key: main.method.method-dark-footage
translation_status: ai_edited
title: The Shadows Are Dirty
summary: Lower ISO, add ambient light, and do not lift shadows hard; lifted black
 is noise.
slug: method-dark-footage
aliases:
- method-dark-footage
canonical_site: main
canonical_path: /en/article/method-dark-footage/
status: published
diagram: /images/diagrams/en/method-dark-footage.svg
diagram_alt: Structure diagram for The Shadows Are Dirty.
diagram_caption: 'Visual walkthrough of The Shadows Are Dirty: Set ISO to its native base; accept a slightly darker image; after that, Add a quarter stop to the shadow with a small lamp or reflector; do not light the face straight on.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Editorial
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S100, S104]
related: [main.method.method-deadline, main.method.method-ending-weak, context.history.16mm]
verified: 2026-11-23
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<p>Noisy shadows: lower ISO, add a little ambient light, and do not force the shadows up. Lifted blacks are noise.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="method-dark-footage-core">
 <img src="/images/diagrams/en/method-dark-footage.svg" alt="Structure diagram for The Shadows Are Dirty.">
 <figcaption>Visual walkthrough of The Shadows Are Dirty: Set ISO to its native base; accept a slightly darker image; after that, Add a quarter stop to the shadow with a small lamp or reflector; do not light the face straight on.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="main-method-dark-footage-deep-check">
 <img src="/images/diagrams/en/main-method-dark-footage-check-en.svg" width="1280" height="720" alt="The Shadows Are Dirty three-step field check diagram">
</figure>

## The practical answer
<p><strong>Lower ISO, add ambient light, and do not lift shadows hard; lifted black is noise.</strong></p>
<p>For "The Shadows Are Dirty", check three directions first.</p>

## Three causes

## On-set diagnosis

<ol><li>Open the waveform: check black level and whether shadows hold more than 5% detail.</li><li>Judge after transforming Log, not on the flat image.</li><li>Compare high and low bitrate versions to see whether blocking is compression or noise.</li></ol>

## Fix

<p>Dirty shadows usually mean too little light on set and too much lifting in post. Expose skin first, then decide how black the shadows should be.</p><ol><li>Add soft light to the face; let the background go dark before underexposing skin.</li><li>Drop to native ISO and use ND to control highlights.</li><li>Apply the correct LUT/transform before judging black level.</li><li>Denoise shadows only until blocking disappears; keep some grain.</li></ol>

## Boundary

## Alternative

<p>If "Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector; do not light the face straight on"; only upgrade after both hold.</p>

## 60-second test

<p>Run one 60-second test against check 1: ISO is at its native base and shadows show no chroma noise. If check 2 (The shadow got a little fill but blacks remain black) does not change, do not add gear or budget.</p>

## Scope and limits

Do not use "cinematic" as an excuse for underexposure; crushed shadows do not come back

## How to do it

<ol><li>Set ISO to its native base; accept a slightly darker image.</li><li>Add a quarter stop to the shadow with a small lamp or reflector; do not light the face straight on.</li><li>Lift shadows only slightly in post and keep blacks black; do not excavate the noise.</li></ol>

## Worked example

Do a single test run on this page's example subject: Set ISO to its native base; accept a slightly darker image" is not the main problem, start with "Add a quarter stop to the shadow with a small lamp or reflector

Check the figures: drop ISO to native, shoot 30 seconds across 3 stops to compare noise; accept 1 stop darker rather than raising ISO into colour noise, and pick 1 usable take before the real shoot.

## Failure and fix

<p>Do not use "cinematic" as an excuse for underexposure; crushed shadows do not come back.</p>

<p>With "The Shadows Are Dirty", these three moves make it worse. Pick one replacement action for The Shadows Are Dirty and do not change three variables at once.</p><div class="table-scroll"><table class="data-table"><thead><tr><th>Failure</th><th>Why it gets worse</th><th>Replace with</th></tr></thead><tbody><tr><td>Lift the whole image</td><td>Noise and blocking grow together</td><td>Raise midtones and hold black</td></tr><tr><td>Maximum denoise</td><td>Skin turns plastic and hair smears</td><td>Local denoise; keep texture</td></tr><tr><td>Use high ISO</td><td>Shadows get dirtier and highlights clip sooner</td><td>Add light instead of gain</td></tr></tbody></table></div>

## Reusable output

<a href="../../assets/templates/method-dark-footage-record.en.md" download>Download the The Shadows Are Dirty work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | ISO is at its native base and shadows show no chroma noise. | Pass / fail, with date |
| Check 2 | The shadow got a little fill but blacks remain black. | Pass / fail, with date |
| Check 3 | Post lifts shadows only slightly and does not excavate noise. | Pass / fail, with date |

<figure class="article-photo" data-media-id="photo-main-camera-operator-at-construction-site" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-main-camera-operator-at-construction-site-400.webp 640w, /assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-main-camera-operator-at-construction-site-800.webp" alt="Licensed stock context photo related to The Shadows Are Dirty (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Shadows Are Dirty. <span class="media-credit">Photo: Panelxf · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S100] [Blackmagic Design: DaVinci Resolve Color](https://www.blackmagicdesign.com/products/davinciresolve/color). Reference checked 2026-12-16. Covers film education programs and archive entry; it does not replace a field test, and current specs or terms on the official site prevail.
- [S104] [LEE Filters: Colour Effect Filters](https://www.leefilters.com/lighting/colour-effect-1.html). Reference checked 2026-12-16. Covers Academy rules and film archive entry; it does not replace a field test, and current specs or terms on the official site prevail.

<!-- SOURCES_END -->
