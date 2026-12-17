---
id: post.vfx.keying.en
site: post
type: article
lang: en
route_role: core
translation_key: post.vfx.keying
translation_status: reviewed
title: 'Keying: Edge First, Color Second'
summary: Keying checks edges before color. If the edge is mush, grading cannot save
  it.
slug: keying
aliases:
- keying
canonical_site: post
canonical_path: /en/article/keying/
status: published
diagram: /images/diagrams/en/keying.svg
diagram_alt: 'Structure diagram for Keying: Edge First, Color Second.'
diagram_caption: Watch "Check hair, fingers, and a transparent glass edge." and "Do
  a rough and then a fine pass,"; judge whether removing one shot makes the scene
  faster rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
sources: [S106, S110, S111]
related: [post.sound.loudness, post.color.lut, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<p>Keying starts with the edge, then color. If the edge is mushy, grading cannot save it.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="keying-core">
  <img src="/images/diagrams/en/keying.svg" alt="Structure diagram for Keying: Edge First, Color Second.">
  <figcaption>Watch "Check hair, fingers, and a transparent glass edge." and "Do a rough and then a fine pass,"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-keying-deep-check">
  <img src="/images/diagrams/en/post-keying-check-en.svg" width="1280" height="720" alt="Keying: Edge First, Color Second three-step field check diagram">
  <figcaption>Compare these three checks before starting: Check hair; Do a rough and then a fine pass. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Do not force one keyer on glass, gauze and smoke. Split layers

Conclusion:Keying checks edges before color. If the edge is mush, grading cannot save it.

<p><strong>Keying node order</strong></p>
<ol><li>Do a primary grade first and even out the screen's brightness and colour cast. Do not key a badly underexposed plate.</li><li>Key coarse to fine: get the large matte, then fix edges, hair and transparent objects.</li><li>Add 1–2px edge blur, then spill suppression; finish with light wrap so background light returns to the edge.</li></ol><p>Do not force one keyer on glass, gauze and smoke. Split layers; keep the practical element when you can.</p>

<p><strong>Keying log</strong></p>
<p>For every green-screen setup log screen type, subject distance, shutter, ISO, edge-light position, keyer and edge blur. After a screen or lens change, shoot a 10-second test before the take.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Check the edge first: hair, fingers, a clear cup | This page solves one concrete problem and does not replace other pages |
| Field conditions | Field practice: Check hair, fingers, and a transparent glass edge | Do not fix flaws at 400 percent that nobody sees at delivery size |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Check the edge first: hair, fingers, a clear cup. Key coarse then fine, feather one or two pixels, and fix spill last.</p>

<ol><li>Check hair, fingers, and a transparent glass edge.</li><li>Do a rough and then a fine pass, adding one to two pixels of feather.</li><li>Fix spill and review at delivery size, not at 400 percent.</li></ol>

<p>Light the green screen evenly. Keep the subject 1.5–2m from it and keep shadows off the screen. Light the background first, then the subject; add an edge or rim light to separate hair and shoulders.</p><p>Do not push the shutter too high: 1/50 keeps natural motion blur. For heavy keying, 1/100 reduces edge smear but hardens motion. Test one take before committing; do not use one setting for the whole day.</p>

## Worked example

Conditions: Keying checks edges before color.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Check hair, fingers, and a transparent glass edge | At delivery size, hair, fingers and transparent objects have no hard cut, jagged edge or black line |
| 2 | Do a rough and then a fine pass, adding one to two pixels of feather | Edges track the subject in motion; no frame jumps or sticks |
| 3 | Fix spill and review at delivery size, not at 400 percent | No green bounce on face and shoulders; a white collar stays white |

Recompute: key in 2 passes and add 1 to 2 pixels of feather; all 3 edge types (hair, fingers, glass) must hold at delivery size, and 400% zoom is not the acceptance view.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Hair turns into a hard block and fine strands disappear | Raise matte detail and roto fine strands separately | Do a rough and then a fine pass, adding one to two pixels of feather | At delivery size hair edges have no hard cut or jagged line. |
| Edges chatter in motion, jumping one frame and sticking the next | Check shutter and motion blur and fix frame by frame | Hair becomes a hard block: raise matte detail, do not just lower tolerance | Edges track the subject through motion without jumps. |
| Green spill reaches the face and a white collar turns green | Lower screen brightness first, then suppress the spill | Do not fix flaws at 400 percent that nobody sees at delivery size | No green bounce on face or shoulders; a white collar stays white. |

## Failure and fix

<p>Do not fix flaws at 400 percent that nobody sees at delivery size.</p>

<ol><li>Hair becomes a hard block: raise matte detail, do not just lower tolerance; roto the fine strands separately.</li><li>Edges chatter in motion: check shutter and motion blur; fix per frame, not with overall blur.</li><li>Green spill on the face: lower screen brightness first, then suppress spill; do not desaturate the whole face.</li><li>Transparent objects vanish: split the layer and keep refraction and edge highlights.</li></ol>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Hair, fingers, and transparent edges show no hard cut or jagged line"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("The edge tracks through motion without jitter or drift"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not fix flaws at 400 percent that nobody sees at delivery size.</li></ul>

## Reusable output

<a href="../../assets/templates/keying-record.en.md" download>Download the Keying: Edge First, Color Second work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Hair turns into a hard block and fine strands disappear", with "Raise matte detail and roto fine strands separately" as the first action and "At delivery size hair edges have no hard cut or jagged line." as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Check hair, fingers, and a transparent glass edge.". If any of the three items does not match, return to step one and write down why.

## Check

<ul><li>At delivery size, hair, fingers and transparent objects have no hard cut, jagged edge or black line.</li><li>Edges track the subject in motion; no frame jumps or sticks.</li><li>No green bounce on face and shoulders; a white collar stays white.</li><li>Log keyer, node order, edge blur and spill strength; redo after a lens or screen change.</li></ul>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Hair, fingers, and transparent edges show no hard cut or jagged line.</li><li><strong>2.</strong> The edge tracks through motion without jitter or drift.</li><li><strong>3.</strong> At delivery size there is no green spill or black fringe.</li></ul>

<ul><li>Hair, fingers, and transparent edges show no hard cut or jagged line.</li><li>The edge tracks through motion without jitter or drift.</li><li>At delivery size there is no green spill or black fringe.</li></ul>


> Intent split: this page covers the practical details of "Keying: Edge First, Color Second"; start with <a href="https://post.tvcn.org/article/tracking/">Tracking: Put the Point on Something Real</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Check hair, fingers, and a transparent glass edge.". Note one timecode and one difference before keeping it.</p>

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Keying: Edge First, Color Second checked the conclusion and limits sections, 0 boundary bullets, 15 table rows, 0 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-post-cmx-img-9561" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-cmx-img-9561-400.webp 640w, /assets/media/derived/photo-post-cmx-img-9561-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-cmx-img-9561-800.webp" alt="Licensed stock context photo related to Keying: Edge First, Color Second (not a test of this page)" width="1280" height="1024" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Keying: Edge First, Color Second. <span class="media-credit">Photo: . Telecineguy at en.wikipedia · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-student-crew-sound-engineer-and-pole-picker" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-400.webp 640w, /assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-student-crew-sound-engineer-and-pole-picker-800.webp" alt="Licensed stock context photo related to Keying: Edge First, Color Second (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Keying: Edge First, Color Second. <span class="media-credit">Photo: WANGYIFAN2024 · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S106] [Frame.io: Frame.io Blog](https://blog.frame.io/). Official entry registered on 2026-12-16. Checks Checks post collaboration and editing workflow articles; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210135546/https://blog.frame.io/)
- [S110] [ACESCentral: ACES Documentation](https://docs.acescentral.com/). Official entry registered on 2026-12-16. Checks Checks ACES colour pipeline and delivery; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210212520/https://docs.acescentral.com/)
- [S111] [Blackmagic Design: DaVinci Resolve Training](https://www.blackmagicdesign.com/products/davinciresolve/training). Official entry registered on 2026-12-16. Checks Checks editing, grading and delivery training; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261210124331/https://www.blackmagicdesign.com/products/davinciresolve/training)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->

