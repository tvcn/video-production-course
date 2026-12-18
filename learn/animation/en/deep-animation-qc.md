---
id: animation.deep.deep-animation-qc
site: animation
type: article
lang: en
route_role: core
translation_key: animation.deep.deep-animation-qc
translation_status: reviewed
title: 'Animation QC: from shot to asset'
summary: Rebuild a shot on locked versions, check dependencies through output in order, and hand over a record of every failure, fix and retest.
slug: deep-animation-qc
aliases:
- deep-animation-qc
canonical_site: animation
canonical_path: /en/article/deep-animation-qc/
status: published
diagram: /images/diagrams/en/deep-animation-qc.svg
diagram_alt: Five ordered animation QC gates cover versions and dependencies, assets and rigs, camera and motion, render and compositing, and delivery records; a failure returns to its gate for a one-variable fix and retest.
diagram_caption: Start with the conditions on the left and move through five gates. A failure returns to its gate for a one-variable fix and retest; only a full pass reaches the delivery record. Original TVCN process diagram, not a software screenshot.
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 11
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
translation_reviewed: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-blockout-to-animatic, animation.deep.deep-compositing-2d3d, formats.brand.brand-film]
sources:
- S62
- S63
- S59
source_kind: sourced
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="deep-animation-qc-core">
  <img src="/images/diagrams/en/deep-animation-qc.svg" width="1280" height="720" alt="Five ordered animation QC gates cover versions and dependencies, assets and rigs, camera and motion, render and compositing, and delivery records; a failure returns to its gate for a one-variable fix and retest.">
  <figcaption>Start with the conditions on the left and move through five gates. A failure returns to its gate for a one-variable fix and retest; only a full pass reaches the delivery record. Original TVCN process diagram, not a software screenshot.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-blockout-to-animatic-core">
  <img src="/images/diagrams/en/deep-blockout-to-animatic.svg" width="1280" height="720" alt="Comparison diagram of animation QC gates and the blockout-to-animatic gates.">
  <figcaption>Compare the gate diagram on <a href="https://animation.tvcn.org/en/article/deep-blockout-to-animatic/">From Blockout to Animatic</a>: check whether every gate leaves a handoff, then match the QC sheet against version, frame spec, colour and dependencies; a note saying checked is not enough.</figcaption>
</figure>
<!-- DIAGRAM_END -->

<h2 id="task">Task and answer</h2>
<p>The task is to let another animator open the shot from the delivery package, find every dependency, repeat the checks and understand the change history on the agreed software version. QC does not begin with attractive stills. The order is <strong>versions and dependencies, assets and rigs, camera and motion, render and compositing, then delivery records</strong>. If an earlier gate cannot be reproduced, a later pass is only a temporary observation.</p>
<p>Every gate needs three kinds of evidence: what was checked, what was observed, and a file or frame that locates the result. When a check fails, change one variable, keep the failed version and retest the same frames. Deliver versions, dependencies, fixes and acceptance together, not just a rendered file.</p>

<h2 id="conditions">When to use it and version conditions</h2>
<p>Use this workflow for 2D or 3D production with a shot ID, an animation scene and a downstream compositing stage. The checker must be able to read the scene, play the timeline, render test frames and access the shared project directory. Without a production tracker, use the record table in this article.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Input or condition</th><th>Where to confirm it</th><th>Common mistake or limit</th></tr></thead><tbody>
<tr><td>Main application and patch</td><td>About screen; record the main version, patch and renderer</td><td>Writing only latest Blender; an upgrade can change scene behaviour</td></tr>
<tr><td>Shot specification</td><td>Shot list, boards and delivery spec: frame rate, frame range, resolution and aspect ratio</td><td>Using the preview window size as the delivery resolution</td></tr>
<tr><td>Colour pipeline</td><td>Project colour management, display transform, look and output colour space</td><td>Letting compositing interpret the same image through another transform</td></tr>
<tr><td>Assets and plug-ins</td><td>External file list, linked libraries, plug-ins and scripts in the scene</td><td>Assuming dependencies are complete because the original artist can open the file</td></tr>
<tr><td>Approved asset versions</td><td>Asset register or shot-to-asset map</td><td>Using a newer asset with the same name but no approval</td></tr>
<tr><td>Review device</td><td>Actual delivery and review device; record display, player and colour mode</td><td>Judging only on the artist's workstation</td></tr>
</tbody></table></div>
<p>Version conditions must be repeatable. Write Blender 5.3 on Windows with Cycles CPU, not new Blender. For 2D, record the exact Toon Boom Harmony version and render module. The official manual explains that external images and linked files are located through paths; when a main file moves, its dependencies must move with it or the relative paths must be remapped. [S62] Menus and export options vary by release, so use the documentation for the locked version. [S63]</p>

<h2 id="order">Check order: six gates</h2>
<h3>1. Lock conditions before touching the image</h3>
<ol>
<li>Copy the scene into a new QC directory and keep the original read-only. Name folders by project, shot and version.</li>
<li>Record application, renderer, operating system, frame rate, frame range, resolution, colour management and output preset.</li>
<li>Compare the asset map with actual scene references and list linked libraries, textures, caches, fonts, plug-ins and scripts.</li>
<li>If the specification omits a value, ask production or the downstream artist. Do not begin by guessing.</li>
</ol>
<p>Locking conditions separates a software problem from an intended scene state. Blender's guidance on relative paths and file compatibility supports saving the main file, organising linked resources and reopening in the target version. [S62]</p>

<h3>2. Reopen from a clean directory to test dependencies</h3>
<ol>
<li>Disconnect the original network mapping and personal cache paths; mount only the delivery directory.</li>
<li>Open the copy and inspect missing textures, broken links, fonts, plug-ins and scripts.</li>
<li>Open every dependency. Pack resources that must travel with the project, or use agreed relative paths for large resources.</li>
<li>Close and reopen the application so an in-memory resource cannot hide a missing file.</li>
</ol>
<p>The pass condition is that a recipient can reopen using only the delivery directory and dependency list. Retest later gates after a dependency fix because a replacement texture or script can change the render.</p>

<h3>3. Check assets, rigs and extreme poses</h3>
<ol>
<li>Compare approved names, scale, orientation, origins, materials and texture colour spaces.</li>
<li>Play the full frame range and inspect joint collapse, intersections, clipping, foot sliding and broken constraints.</li>
<li>Test start, middle, end and maximum-load poses for each key action; save evidence with frame numbers.</li>
<li>Identify whether a problem belongs to the asset, rig or animation layer. Fix that layer instead of hiding the object.</li>
</ol>
<p>A passing rig does not prove the animation passes; passing extreme poses do not prove every in-between frame is clear. Record both checks.</p>

<h3>4. Check camera, timing and motion</h3>
<ol>
<li>Align the current camera, composition and key action with the approved layout or animatic.</li>
<li>Play at the delivery frame rate and inspect the first frame, action turns, contact frames and last frame.</li>
<li>Enable a frame-number burn-in and compare shot range, action beats and the downstream proxy.</li>
<li>When the camera differs, confirm an approved change first. Otherwise restore the approved camera rather than rerendering the whole film.</li>
</ol>

<h3>5. Render test frames, then check compositing and output</h3>
<ol>
<li>Render the first frame, action midpoint, contact frame and last frame before expanding the render.</li>
<li>Compare test frames with the approved reference under the target colour management and record the display or player.</li>
<li>In compositing, check footage interpretation, frame rate, resolution, alpha, colour space and layer alignment.</li>
<li>Output a short section with the delivery preset and verify codec, duration, sync and playback.</li>
</ol>
<p>Use the official After Effects rendering and exporting guide to check the output module, render queue and export settings. It does not define animation aesthetics; colour and motion still require review in the target pipeline. [S59]</p>

<h3>6. Record, retest and freeze delivery</h3>
<ol>
<li>Write every issue as shot, version, frame, symptom, cause, fix, retest result and owner.</li>
<li>After a fix, rerun the affected gate and every downstream gate. Retesting only the original frame is insufficient.</li>
<li>Have a second checker reopen the package and reproduce the checks from the record, then date the result.</li>
<li>Freeze passed files and create a manifest or checksums. Any later change requires a new version and renewed acceptance.</li>
</ol>

<h2 id="example">Worked example: a constructed 12-second push-in</h2>
<p class="case-disclosure">Exercise note: this is a constructed QC scenario, not a client case or a software benchmark. The shot, versions and filenames are examples. The 288 frames come from 12 seconds × 24 fps; enter actual results only after performing the work.</p>
<p>Conditions: shot SH010, 12 seconds, 24 fps, 288 frames, 1920 × 1080; Blender 5.3 with Cycles CPU; asset map rig_link_v004, character hero_v012 and desk prop_desk_v006; delivery as an EXR sequence for compositing.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Step</th><th>Action</th><th>Verifiable result</th></tr></thead><tbody>
<tr><td>1. Create a QC copy</td><td>Copy the shot to SH010/v012/qc and record 5.3 with Cycles CPU</td><td>The original remains read-only and the QC directory opens independently</td></tr>
<tr><td>2. Inspect dependencies</td><td>Reopen from a clean directory and compare every item with the asset map</td><td>The desk texture still points to a personal drive; record the broken path</td></tr>
<tr><td>3. Fix the dependency</td><td>Copy the approved texture to assets/prop_desk_v006, remap the relative path, close and reopen</td><td>No texture is missing in the delivery directory; only the dependency path changed</td></tr>
<tr><td>4. Check the rig</td><td>Inspect frames 1, 72, 144, 216 and 288 plus the maximum-load pose</td><td>The shoulder intersects at frame 144; fix the rig layer and save rig_link_v005</td></tr>
<tr><td>5. Check the camera</td><td>Compare burned-in start, middle and end frames with the layout and camera path</td><td>Composition matches the approved version; frame rate and range are unchanged</td></tr>
<tr><td>6. Render tests</td><td>Render frames 1, 144 and 288 with the agreed colour settings</td><td>All three files are locatable; the corrected frame 144 passes retest</td></tr>
<tr><td>7. Record delivery</td><td>Ask another checker to reopen and follow the record</td><td>The 288-frame range, dependency list, fixes and output preset are complete</td></tr>
</tbody></table></div>
<p>Final decision: freeze v012 only after dependencies, rig, camera, test renders and recipient reproduction all pass. A change to the application patch, approved asset or output colour space requires affected gates to run again, even if the image looks similar.</p>

<h2 id="decisions">Decision table</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Situation</th><th>First action</th><th>Alternative</th><th>How to verify</th></tr></thead><tbody>
<tr><td>The main file opens but textures are missing</td><td>Restore approved textures and remap paths</td><td>Pack small resources that must travel with the project</td><td>Clear caches, close and reopen</td></tr>
<tr><td>The target version fails or behaves differently</td><td>Return to the locked production version</td><td>Let the pipeline owner run a controlled upgrade and repeat QC</td><td>Compare release notes and the same test frames</td></tr>
<tr><td>The character intersects at an extreme pose</td><td>Fix weights or constraints in the rig layer</td><td>Change the animation pose and document the affected range</td><td>Retest the original frame and adjacent action</td></tr>
<tr><td>The camera differs from layout</td><td>Restore the approved camera</td><td>Submit a change request and update the shot list after approval</td><td>Compare numbered start, middle and end frames</td></tr>
<tr><td>The render passes but shifts colour in compositing</td><td>Align colour spaces and display-transform interpretation</td><td>Output an agreed proxy format for an isolated test</td><td>Compare the same frame under the same conditions at both ends</td></tr>
<tr><td>The final file is a few frames short</td><td>Check frame range and footage interpretation</td><td>Re-export and inspect the first and last frames</td><td>Compare burn-ins, total frames and playback duration</td></tr>
</tbody></table></div>

<h2 id="failures">Failures, causes and fixes</h2>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Symptom</th><th>Actual cause</th><th>Fix</th></tr></thead><tbody>
<tr><td>All textures turn magenta on the recipient's machine</td><td>Dependencies remain on the original artist's drive, or moving the main file broke relative paths</td><td>Copy approved resources, remap paths, pack required resources and reopen without the old paths</td></tr>
<tr><td>The same shot behaves differently on another machine</td><td>The application patch, plug-in or script version differs</td><td>Lock application and dependency versions; keep a baseline before upgrading and rerun the full timeline</td></tr>
<tr><td>The elbow collapses at frame 96 but other frames pass</td><td>The extreme pose exceeds the stable range of the weights or constraints</td><td>Correct the rig, save a new version and retest frame 96 plus 12 frames on each side</td></tr>
<tr><td>The foot slides through every contact frame</td><td>The character, ground movement and camera do not share one reference</td><td>Lock the ground and camera, then adjust only the foot constraint or contact keys and compare the slide</td></tr>
<tr><td>Test frames pass but the final composite flickers</td><td>Sampling, caches or footage interpretation changes at final output</td><td>Rerender a small problem section with final settings, verify cache versions and frame rate, then expand</td></tr>
<tr><td>The duration is correct but the image is offset</td><td>Compositing interprets 24 fps material as 25 fps, or the layer start is misaligned</td><td>Correct footage interpretation and layer start; verify with first and last frame burn-ins, not duration alone</td></tr>
<tr><td>The artist fixed it but the recipient cannot open it</td><td>The fix exists only in memory or an autosave, not in the delivery package</td><td>Save an explicit new version, refresh the manifest and reopen the delivery copy</td></tr>
</tbody></table></div>

<h2 id="delivery">Delivery record</h2>
<p>A delivery record must answer who checked which version, which frames were checked, what failed, what changed and who retested it. A chat thread is not sufficient evidence.</p>
<div class="table-scroll"><table class="data-table"><thead><tr><th>Record field</th><th>Required content</th><th>Example</th></tr></thead><tbody>
<tr><td>Identity and conditions</td><td>Project, shot, version, frame rate, range and output spec</td><td>SH010 / v012 / 24 fps / 1–288 / 1920 × 1080</td></tr>
<tr><td>Environment</td><td>Application, patch, renderer, system and colour settings</td><td>Blender 5.3 / Cycles CPU / project AgX settings</td></tr>
<tr><td>Dependencies</td><td>Assets, textures, caches, plug-ins, scripts and approved versions</td><td>rig_link_v005, hero_v012, prop_desk_v006</td></tr>
<tr><td>Issue and fix</td><td>Frame, symptom, cause, fixed version and retest result</td><td>f144 shoulder intersection, rig fix, 24 adjacent frames retested</td></tr>
<tr><td>Acceptance</td><td>Checker, date, conditions and unresolved items</td><td>Second checker reopened from a clean directory; no blocking items</td></tr>
<tr><td>Delivery</td><td>Manifest, checksums, frozen version and location</td><td>Manifest matches every package file; v012 frozen</td></tr>
</tbody></table></div>

<h2 id="acceptance">Acceptance checklist</h2>
<ul>
<li>□ The application, patch, renderer, frame rate, frame range and colour settings are recorded.</li>
<li>□ A recipient can reopen the scene from the delivery directory without the original artist's personal paths.</li>
<li>□ Actual scene assets match approved versions; linked libraries and plug-ins have a manifest.</li>
<li>□ The full timeline has been checked for intersections, sliding, broken constraints and extreme poses.</li>
<li>□ Start, middle, end and action-turn frames match the approved layout or animatic.</li>
<li>□ Footage interpretation, resolution, alpha and colour space have been checked in compositing.</li>
<li>□ Every fix has the original failed frame, cause, fixed version and retest evidence.</li>
<li>□ A second checker reproduced the process; unresolved items are not labelled as passes.</li>
<li>□ The package has a frozen version, manifest and checksums; later changes require a new version.</li>
</ul>

<h2 id="reuse">Reusable output</h2>
<p><a href="../../../assets/templates/deep-animation-qc-record.en.md" download>Download the animation QC and delivery record template (Markdown)</a>. It covers conditions and dependencies, six gates, failures and fixes, retests and the delivery manifest. Duplicate it for each shoot or shot batch.</p>

<h2 id="limits">Limits</h2>
<ul>
<li>This article defines a check order and record method, not a permanent software standard. Recheck documentation after every upgrade.</li>
<li>The 12-second example is a constructed exercise. The 288 frames are arithmetic; the files, assets and acceptance steps demonstrate the method and are not a client case or benchmark.</li>
<li>Retesting 12 frames on each side is a practical range for locating a problem, not a universal threshold for every action.</li>
<li>QC cannot prove that the creative idea works or replace the director's approval of performance, composition and pacing.</li>
<li>Accept on the target application version, device and delivery specification. A preview pass is not a final encode pass.</li>
</ul>

<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-28" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-28-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-28-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-28-800.webp" alt="Licensed stock context photo related to Animation QC: from shot to asset (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Animation QC: from shot to asset. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-34" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-34-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-34-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-34-800.webp" alt="Licensed stock context photo related to Animation QC: from shot to asset (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Animation QC: from shot to asset. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


## Decision table

| QC dimension | Pass standard | Common rework cause |
| --- | --- | --- |
| Motion timing | Key poses read clearly with clear beats | Keys spaced evenly with no holds |
| Volume | Squash and stretch keep volume roughly constant | Width changes without height |
| Handoff | Shot ID, version and issue list are complete | Files overwritten as final |


<!-- SOURCES_START -->
For the upstream view, read [Animation History: from cel to 3D](https://context.tvcn.org/en/article/animation-history/); compare [From Blockout to Animatic](https://animation.tvcn.org/en/article/deep-blockout-to-animatic/) sideways; then read [Brand Film](https://formats.tvcn.org/en/article/brand-film/) downstream.

<h2>Sources and method notes</h2>
<ul>
<li>[S62] <a href="https://docs.blender.org/manual/en/5.3/files/blend/open_save.html">Blender 5.3 Manual: Opening &amp; Saving</a> and <a href="https://docs.blender.org/manual/en/5.3/files/blend/compatibility.html">Compatibility</a>. Accessed 2026-11-28. Supports relative paths, external dependencies, file moves and version compatibility; it does not support this page's acceptance thresholds or render performance.</li>
<li>[S63] <a href="https://docs.toonboom.com/">Toon Boom official documentation</a>. The source entry carries forward the site's 2026-11-26 record; the method mapping was updated on 2026-11-28. Used to check Harmony scene, asset and export terminology; confirm options in the locked project version and do not treat the documentation as an animation aesthetic standard.</li>
<li>[S59] <a href="https://helpx.adobe.com/after-effects/user-guide.html">Adobe After Effects official guide</a>, including its rendering and exporting chapters. The source entry carries forward the site's 2026-11-26 record; the method mapping was updated on 2026-11-28. Supports output module, render queue, export and downstream output checks; it does not verify the constructed exercise as a real run.</li>
</ul>
<p>Experience note: the six gates and record fields are a reusable TVCN working method, not a claim drawn from one client project. Sampling frame numbers, retesting adjacent frames and asking a second person to reopen are risk-reduction practices that should be adapted to each shot.</p>

<!-- SOURCES_END -->

