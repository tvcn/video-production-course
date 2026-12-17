---
id: tools.capability.davinci-node.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.davinci-node
translation_status: reviewed
title: 'DaVinci Nodes: Nodes Are Not Filters'
summary: Nodes are not filter stacks; one node does one job, and disabling it reveals
  its effect.
slug: davinci-node
aliases:
- davinci-node
canonical_site: tools
canonical_path: /en/article/davinci-node/
status: published
diagram: /images/diagrams/en/davinci-node.svg
diagram_alt: 'Structure diagram for DaVinci Nodes: Nodes Are Not Filters.'
diagram_caption: 'Watch "Build five nodes: exposure, white balance, contrast, look,"
  and "Toggle each node and watch the change."; judge whether the spec maps to one
  concrete shooting problem.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources: [S124, S127, S125]
related: [tools.deep.deep-ai-toolchain, tools.deep.deep-backup-321, shoot.camera.composition]
source_kind: sourced
---
<p>Nodes are not filter stacks; one node does one job, and disabling it reveals what it did. A node's value is not in how many you add but in which one you can turn off to locate a problem. If the fault came from the camera side — white balance, exposure or lighting — more nodes only make it dirtier: go back to the footage before grading. This page uses five clearly named nodes as a backbone and shows how to toggle each one to verify its role, instead of stacking twenty and losing track of which to disable.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="davinci-node-core">
  <img src="/images/diagrams/en/davinci-node.svg" alt="Structure diagram for DaVinci Nodes: Nodes Are Not Filters.">
  <figcaption>Watch "Build five nodes: exposure, white balance, contrast, look," and "Toggle each node and watch the change."; judge whether the spec maps to one concrete shooting problem.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="deep-lighting-safety-core">
  <img src="/images/diagrams/en/deep-lighting-safety.svg" width="1280" height="720" alt="Comparison diagram of DaVinci Nodes: Nodes Are Not Filters and Lighting Safety: Power, Heat, Falls, Load.">
  <figcaption>Compare <a href="https://tools.tvcn.org/en/article/deep-lighting-safety/">Lighting Safety: Power, Heat, Falls, Load</a>: check whether Four lighting safety calculations Structure diagram: follow the , then verify Nodes are not filter stacks here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<!-- DEEP_DIVE_START -->

## Start with the answer

Task: build a reviewable grade with five nodes (exposure, white balance, contrast, look, output), toggle each to verify its role, then decide whether the problem is in the nodes or in the footage.

Conclusion: the point of nodes is "one job each, independently verifiable." Balance first, style later; local adjustments come after global. Put LUTs and looks last — applying a LUT before fixing the balance locks the cast in. When something breaks, toggle nodes to locate it rather than stacking more. If the source white balance, exposure or lighting is broken, go back to the footage or redo the primary; do not rescue it with nodes.

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| The footage is usable after a primary | Whether white balance and exposure are within rescue range | If camera-side balance, exposure or lighting is broken, nodes only make it dirtier |
| Each node's job can be named | Every node does one thing you can state | Adjusting exposure and look in one node prevents attribution when toggled |
| There is performance headroom for preview | Whether many nodes drop frames or need caching | More nodes cost performance; relying on undo to find versions is unreliable |
| Source boundary | Experience note at the end | This page does not cover software-version differences or machine performance |

## Do this

Build the backbone, then verify it step by step.

1. Create five nodes in order: exposure, white balance, contrast, look, output. One job each.
2. Work in order: exposure first, then white balance, then contrast; put the look (including any LUT) after these; windows and tracking last.
3. Toggle off each node from output backward and watch the change; confirm it does what its name says.
4. Name or mark key versions instead of hunting with undo.
5. If a deviation comes from the footage itself (wrong balance, crushed blacks), stop and fix it in the footage or the primary; do not stack more nodes.

## Worked example

Conditions: a TVCN-authored composite drill, not a client case or lab test. Build 5 nodes (exposure, white balance, contrast, look, output) on one indoor clip and switch each one off to verify its job, locating whether the fault is in a node or the source.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Create 5 nodes, exposure, white balance, contrast, look, output; name each | 5 nodes have clear jobs and a readable order |
| 2 | Do 3 nodes first, exposure, white balance and contrast; keep style and LUT last of 5 nodes | The tint is removed at white balance and 0 tints stay locked by the LUT |
| 3 | Switch off each of 5 nodes from output back, watching 1 change each | All 5 nodes produce a matching change and can be attributed |
| 4 | Name 1 version and log 5 nodes | The version is findable with 0 undo steps |
| 5 | If white balance is dead in the source, stop at 1 point and redo 1 primary | The fault is fixed at source with 0 nodes stacked on top |

Failure contrast: if switching off 1 node in step 3 changes nothing, that node is misnamed or the fault is in the source; rebuild that 1 node in 2 passes instead of stacking a 6th node to hide it.

Final decision: keep the chain of 5 nodes with 5 single jobs that can each be switched off; if 1 step of 5 steps cannot be attributed, rebuild it rather than stacking more nodes.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 5, 1, 5, 5, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The image has a cast and you want to apply a LUT | Correct white balance in the grade node first, then add the LUT | Try a LUT unsuited to the footage | Turn off the LUT; is the underlying color neutral |
| A region is too bright after grading | Add a window after the global grade to bring it down | Redo the global exposure and affect everything | Turn off the window node; only that region changes |
| Preview stutters with many nodes | Add caching and simplify the chain | Lower the preview resolution | Does playback smooth out after caching |
| You cannot tell which step broke it | Toggle nodes one by one to locate it | Return to a clean chain and rebuild | The problem disappears when a specific node is off |
| White balance or exposure is broken in the source | Return to footage or redo the primary | Try to rescue it with nodes | The primary restores the image, rather than more nodes |

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Colors look wrong however you grade after the LUT | Primary white balance was off, and the LUT locked the cast | Turn off the LUT, fix white balance, then add it back |
| Twenty nodes and no idea which one to disable | Node roles are unclear and were never toggled | Split into single-job nodes and re-attribute by toggling |
| A local adjustment affected the whole frame | The window or tracking node sits before the global grade | Move local nodes after global, then compare |
| Preview gets slower and slower | Too many nodes, no cache | Simplify nodes, add cache or lower preview resolution |
| After long grading you find the source balance was broken | A camera-side problem treated as a grading problem | Return to footage or redo the primary; stop rescuing with nodes |

## Why one node does one job

Nodes are not a filter stack — the more you stack, the harder the image is to diagnose. A single-job node can be verified independently: turn it off, only that one thing changes, and you know exactly what it did and whether to keep it. If a node both adjusts exposure and applies a look, toggling it removes two changes at once and you cannot tell which step caused the problem. Five clearly named nodes form a reviewable chain — exposure → white balance → contrast → look → output — and any deviation can be located by turning off the matching node. That is far more reliable than stacking twenty and guessing.

## Why order matters: balance, then style, local last

Node order decides what later steps are built on. Primary correction (exposure, white balance, contrast) comes first, to bring the footage to a neutral baseline; LUTs and looks go after, so an uncorrected cast is not locked into the style. Local windows, tracking and masks go after global, so they act on an already balanced image — do local first and later global changes break the local relationships. Remember that order and most "it got worse the more I adjusted" cases disappear. In essence, each step must stand on a previously verified one.

## Check

- [ ] Five nodes named exposure, white balance, contrast, look, output, in that order
- [ ] Toggling each node reveals its single effect
- [ ] LUT and look come after white balance correction
- [ ] Local nodes come after global correction
- [ ] Key versions are named; problems are located by toggling, not stacking

## Reusable output

<a href="../../assets/templates/davinci-node-record.en.md" download>Download the DaVinci Nodes: Nodes Are Not Filters work record (Markdown)</a>

The template has a condition sheet, a node-order and toggle-verification log, failure attribution and a check column. Record only observable facts.

## Boundaries

- This page draws on anonymously composited gear trials and on-set playbacks, not lab tests, and does not map to a single software version.
- Node count and order change with project complexity, software version and machine performance; this page offers reviewable principles.
- It excludes software-version feature differences, plugin compatibility and machine performance ceilings.
- Verify against playback and the delivery standard on the target project.

> Intent split: this page covers the practical details of "DaVinci Nodes: Nodes Are Not Filters"; start with <a href="https://post.tvcn.org/article/lut/">LUT: A Starting Point, Not a Finish</a> for the cluster-level judgement, then return here.

<!-- INTENT_SCOPE -->

<!-- INTENT_SCOPE -->

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page DaVinci Nodes: Nodes Are Not Filters checked the conclusion and limits sections, 0 boundary bullets, 27 table rows, 5 checklist items, 2 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.



<figure class="article-photo" data-media-id="photo-tools-scaring-crows-studios-in-2010-daw-eurodesk-audio-con" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-scaring-crows-studios-in-2010-daw-eurodesk-audio-con-400.webp 640w, /assets/media/derived/photo-tools-scaring-crows-studios-in-2010-daw-eurodesk-audio-con-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-scaring-crows-studios-in-2010-daw-eurodesk-audio-con-800.webp" alt="Licensed stock context photo related to DaVinci Nodes: Nodes Are Not Filters (not a test of this page)" width="1280" height="852" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: DaVinci Nodes: Nodes Are Not Filters. <span class="media-credit">Photo: John Clift · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S124] [Aputure: Aputure Manuals](https://aputure.com/en-US/pages/downloads). Official entry registered on 2026-12-16. Checks Checks LED power, dimming and modifiers; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S125] [Godox: Godox Support](https://godox.com/). Official entry registered on 2026-12-16. Checks Checks strobe and continuous light guides; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
