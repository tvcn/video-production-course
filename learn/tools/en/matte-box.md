---
id: tools.capability.matte-box.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.matte-box
translation_status: ai_edited
title: 'Matte Box: Filters and Stray Light'
summary: A matte box cuts stray light before holding filters; a cheap one can leak
 and ruin the frame.
slug: matte-box
aliases:
- matte-box
canonical_site: tools
canonical_path: /en/article/matte-box/
status: published
diagram: /images/diagrams/en/matte-box.svg
diagram_alt: 'Structure diagram for Matte Box: Filters and Stray Light.'
diagram_caption: 'Follow the arrows for Matte Box: Filters and Stray Light: begin with Set up in backlight, aim at black velvet or a dark matte surface, and open the aperture to your shooting value; move on to Look from the side at the box edges and flag seams for any bright edge that does not belong in the frame.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.mirrorless-video, tools.capability.nas, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>A matte box cuts stray light before holding filters; a cheap one can leak and ruin the frame. This page treats blocking light and holding filters as two separate jobs: first prove the box itself does not leak, then talk about filter stages. The two have different tests and different failure signals; adjusting them together only makes the problem harder to read.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="matte-box-core">
 <img src="/images/diagrams/en/matte-box.svg" alt="Structure diagram for Matte Box: Filters and Stray Light.">
 <figcaption>Follow the arrows for Matte Box: Filters and Stray Light: begin with Set up in backlight, aim at black velvet or a dark matte surface, and open the aperture to your shooting value; move on to Look from the side at the box edges and flag seams for any bright edge that does not belong in the frame.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## What to check first
<p><strong>block first, insert filters second. Test for leaks by shooting black velvet in backlight and looking for any bright edge that does not belong in the frame. Test for vignetting at the widest focal length with the filter rotated a full turn, looking for clipped corners. The rig is ready only when both tests pass on their own — if one fails, fix that one first, rather than hiding it with a darker grade or a different filter.</strong></p>
<p>with one piece of black velvet and one filter rotation, check separately whether the box leaks and whether the filter stage clips the corners, then decide if this rig is ready for the shoot.</p>

## Scope and limits

<ul><li>On an overcast day a leak is invisible — run the test in backlight</li><li>Wide angle plus stacked filters clips corners most easily; test the widest first</li><li>A loose flag is itself a leak source, not a "filter problem"</li><li>This page does not cover a specific model's price, mount compatibility or unit-level QC</li></ul>

## How to do it

<ol><li>Set up in backlight, aim at black velvet or a dark matte surface, and open the aperture to your shooting value.</li><li>Look from the side at the box edges and flag seams for any bright edge that does not belong in the frame.</li><li>Seal the bright edge with black cloth or tape, reshoot at the same angle, and confirm the edge is gone.</li><li>Load the filters you intend to use and zoom to the widest focal length (for a prime, use your widest lens).</li><li>Rotate an adjustable polarizer or ND a full turn and watch the corners for vignetting that moves with the rotation.</li><li>Add and remove filters one at a time; note at "how many filters + which focal length" the clipping starts. That is the boundary of this rig.</li></ol>

## Worked example

Set-up: a TVCN composite exercise, not a client case or a lab test. 1 zoom lens and 1 piece of black velvet shot in backlight by an indoor window; 1 polarizer rotated once in 2 passes at the widest setting, then 2 NDs rotated once more in 2 passes.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Shoot black velvet in backlight at the shooting aperture | 1 bright edge outside the frame is logged in 2 frames, or 0 edges |
| 2 | Trace the edge to 1 flag seam from the side and make 2 checks of the latches | The edge maps to 1 seam and 2 checks find 1 loose latch in 2 frames |
| 3 | Seal the seam and reshoot at the same angle in 1 pass | The same edge is gone in 2 frames, so the seal works in 1 pass |
| 4 | Load 1 polarizer at the widest setting and rotate it once while watching 4 corners | 2 frames show 0 darkening at 4 corners in 2 checks, or the angle is logged |
| 5 | Add 2 NDs and rotate once more, logging the filter count and focal length where clipping starts | Clipping starts earlier with 2 filters, with 1 record of the critical setting |

What goes wrong: if all 4 corners darken at one polarizer angle in step 4, the filter ring is too thick and clips the image circle at the widest setting. Drop back to 1 filter or use a thin ring and log the critical focal length; do not hide it by darkening in post.

Final decision: 0 leaks after sealing and 0 clipped corners at the widest setting; only when both hold does the rig go on set. Otherwise remove a filter, switch to thin rings or use a lens hood.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Black velvet edge glows in backlight | A box seam or flag is not locked; light enters through the gap | Check each latch and seal the gap; do not darken it in post |
| Corners darken at one polarizer angle | The filter rim is too thick and cuts into the image circle at the widest setting | Remove a filter or use thinner rims; note the critical focal length |
| No leak in the test, but flare at the live shoot | The test light was too soft to reproduce direct light | Retest in backlight, or add a lamp from behind and to the side |
| Lens changes slow down and you miss shots | The mobility cost was ignored | Use a lens hood and round filters for this shoot; do not chase a "professional look" |

## Why test blocking and filtering separately

Light leaks and vignetting are different physical events, yet both show up as "the frame looks wrong." A leak is light entering through a gap in the box, before the filters, and is fixed by sealing. Vignetting is a filter rim blocking the edge of the image circle, at the filter layer, and is fixed by removing filters or using thinner rims. If you change the seal and the filters in the same test, a better frame will not tell you which step helped — and you start over on the next lens. Separating the tests makes every fix traceable.

## When not to bring a matte box

A more expensive box is not automatically better. For light travel, fast lens changes, gimbal work or handheld follow shots, the added bulk and steps slow the shoot down. A lens hood with round filters suits these cases better: the hood blocks frontal stray light, and a round ND or polarizer screws straight onto the lens without extra space. The only test that matters is this: will the shots you miss because of the box cost more than the stray light it removes? If yes, leave it in the bag.

## Check

<ul><li>No visible bright edge in the backlit velvet test, or the edge was sealed and retested clean</li><li>Filter rotated a full turn with no vignetting that follows the rotation</li><li>Note recorded for "how many filters + which focal length" starts the clipping</li><li>Before/after records exist for each fix (sealing, removing filters)</li><li>Decided whether this shoot is worth carrying the box (mobility cost)</li></ul>

## Reusable output

<a href="../../assets/templates/matte-box-record.en.md" download>Download the Matte Box: Filters and Stray Light work record (Markdown)</a>

The template carries a condition sheet, logs for both tests, failure attribution and a check column. Record only observable facts; do not substitute specs or style labels for a judgment.

## Limits

- This page on Matte Box draws on anonymised, composite gear trials and on-set playbacks, not a laboratory test, and does not correspond to any single model.
- It does not cover a specific model's price, warranty, mount/firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Leaks and vignetting are two independent failures; this page tests them separately and does not carry a conclusion from one over to the other.
- Devices, focal lengths and team habits shift the thresholds; accept against playback and delivery standards on the target project.

<figure data-media-id="matte-box-checks">
 <img src="/images/diagrams/en/matte-box-checks.svg" width="1280" height="720" alt="Matte box setup diagram: adapter fit, flag edges, and vignetting glare check.">
 <figcaption>Three matte box setup checks: diameter and adapter, flag intrusion in frame, and vignetting or filter glare at the wide end.</figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
