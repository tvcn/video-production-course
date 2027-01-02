---
id: animation.article.animation-walk-cycle-12.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.animation-walk-cycle-12
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "A 12-frame walk cycle: ordering the four key poses"
summary: "A 12-frame walk cycle uses four key poses, contact, down, passing and up, three frames each; mirroring left and right gives a 24-frame loop, and locking contact frames to the ground prevents foot sliding."
slug: animation-walk-cycle-12
aliases: [animation-walk-cycle-12]
canonical_site: animation
canonical_path: /en/article/animation-walk-cycle-12/
status: published
difficulty: intermediate
stage: animate
format: animation
diagram: /images/diagrams/en/cr-animation-walk-cycle-12-en.svg
diagram_alt: "Four-step check diagram for A 12-frame walk cycle: ordering the four key poses"
diagram_caption: 'Follow the arrows for A 12-frame walk cycle: ordering the four key poses: begin with Draw contact: both feet touch down, front heel landing and rear toe lifting, locking ground contact points; move on to Draw down and passing: three frames after contact the body is lowest at down, three more bring the support leg straight and the other passing through.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "keyframes", "generation"]
evidence_status: working-note
tested: false
editorial_status: upgraded
editorial_action_date: 2027-01-02
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="animation-walk-cycle-12-core">
 <img src="/images/diagrams/en/cr-animation-walk-cycle-12-en.svg" width="1280" height="720" alt="Four-step check diagram for A 12-frame walk cycle: ordering the four key poses">
 <figcaption>Follow the arrows for A 12-frame walk cycle: ordering the four key poses: begin with Draw contact: both feet touch down, front heel landing and rear toe lifting, locking ground contact points; move on to Draw down and passing: three frames after contact the body is lowest at down, three more bring the support leg straight and the other passing through.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-walk-cycle-12-deep-check">
 <img src="/images/diagrams/en/animation-animation-walk-cycle-12-check-en.svg" width="1280" height="720" alt="A 12-frame walk cycle: ordering the four key poses three-step field check diagram">
</figure>

## Animation pass: what to watch
<p><strong>Four walk poses fill 12 frames: contact three, down three, passing three and up three, mirrored into a 24-frame full cycle.</strong></p>

## Scope and limits

<ul><li>Not covered by “A 12-frame walk cycle: ordering the four key poses”: legal advice, hardware repair, and projects that lack baseline inputs or a way to retest the result</li></ul>

## How to do it

<ol><li>Draw contact: both feet touch down, front heel landing and rear toe lifting, locking ground contact points.</li><li>Draw down and passing: three frames after contact the body is lowest at down, three more bring the support leg straight and the other passing through.</li><li>Draw up and mirror: three frames rise to the highest point, completing the half cycle, then mirror horizontally for the other 12 frames.</li><li>Check the loop: play 24 frames end to end three times and check foot sliding and side-to-side weight shift.</li></ol>

## Worked example

Set-up: 12-frame half cycle, 24-frame full cycle, three frames per pose. Recalc: 4 x 3 = 12 frames and mirrored 12 x 2 = 24; at 24fps one loop is 24 / 24 = one second, two steps per second; an eight-frame half cycle gives 16 frames, faster at 0.67 seconds a loop. Retest: over three loops the planted foot moves no more than one pixel.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Draw contact: both feet touch down, front heel landing and rear toe lifting, locking ground contact points. | Pass / fail, with date |
| Check 2 | Draw down and passing: three frames after contact the body is lowest at down, three more bring the support leg straight and the other passing through. | Pass / fail, with date |
| Check 3 | Draw up and mirror: three frames rise to the highest point, completing the half cycle, then mirror horizontally for the other 12 frames. | Pass / fail, with date |
| Check 4 | Check the loop: play 24 frames end to end three times and check foot sliding and side-to-side weight shift. | Pass / fail, with date |

## Same-site next reads

<a href="../animation-squash-stretch/">Squash and stretch: three deformation beats in a bouncing ball</a> · <a href="../animation-lip-sync-vowels/">Lip sync: how eight mouth shapes cover 90% of dialogue</a>

<figure class="article-photo" data-media-id="photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani-400.webp 640w, /assets/media/derived/photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-michael-joseph-mcdonald-creating-stop-motion-ani-800.webp" alt="Licensed stock context photo related to A 12-frame walk cycle: ordering the four key poses (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: A 12-frame walk cycle: ordering the four key poses. <span class="media-credit">Photo: CopperHerons35 · CC0 1.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, frame rates, keyframe spacing and loop lengths shift with the software, aspect ratio and character scale, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
