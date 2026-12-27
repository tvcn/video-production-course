---
id: animation.article.animation-3d-blockout-cam.en
site: animation
type: article
lang: en
route_role: core
translation_key: animation.article.animation-3d-blockout-cam
translation_status: ai_edited
translation_reviewed: 2026-12-16
title: "3D blockout: lock one camera focal length before placing props"
summary: "In 3D layout, lock the camera first: choose one focal length, one camera height and one eyeline, block characters into frame before props, so a later focal change does not invalidate every position."
slug: animation-3d-blockout-cam
aliases: [animation-3d-blockout-cam]
canonical_site: animation
canonical_path: /en/article/animation-3d-blockout-cam/
status: published
difficulty: intermediate
stage: animate
format: 3d
diagram: /images/diagrams/en/cr-animation-3d-blockout-cam-en.svg
diagram_alt: "Four-step check diagram for 3D blockout: lock one camera focal length before placing props"
diagram_caption: 'Read this 3D blockout: lock one camera focal length before placing props diagram from start to finish: Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference; after that, Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.'
authors: ["TVCN editors"]
last_verified: "2026-12-16"
review_due: "2027-06-16"
source_kind: experience
depth: deep
deep_minutes: 9
related: [animation.principles.animation-principles, animation.2d.2d-animation, animation.motion-graphics.mg-rhythm]
content_type: practical-guide
---
<!-- DIAGRAM_START -->

## Diagram

<figure data-media-id="animation-3d-blockout-cam-core">
 <img src="/images/diagrams/en/cr-animation-3d-blockout-cam-en.svg" width="1280" height="720" alt="Four-step check diagram for 3D blockout: lock one camera focal length before placing props">
 <figcaption>Read this 3D blockout: lock one camera focal length before placing props diagram from start to finish: Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference; after that, Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="animation-animation-3d-blockout-cam-deep-check">
 <img src="/images/diagrams/en/animation-animation-3d-blockout-cam-check-en.svg" width="1280" height="720" alt="3D blockout: lock one camera focal length before placing pro three-step field check diagram">
</figure>

## Start with the answer

<p><strong>3D layout order: set camera focal length and height, place characters to hit frame share, add props and scene limits, then check motion paths on a top view.</strong></p>

## Scope and limits

<ul><li>Legal advice or hardware repair beyond this page</li><li>Projects without baseline inputs or a way to retest</li></ul>

## How to do it

<ol><li>Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference.</li><li>Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models.</li><li>Place props and limits: add doors, tables and windows that affect paths to scale and mark nearest and farthest character limits.</li><li>Review from above: switch to top view to check distances to camera and intersecting paths, then export one layout image with dimensions.</li></ol>

## Worked example

Set-up: 35mm focal length, 1.5-meter camera height, character fills 50% of frame height at medium shot. Recalc: 50% means half the frame; changing 35mm to 70mm halves the field of view and roughly doubles coverage to 100%, cropping the character, so double distance or reblock. Retest: top view distance matches the ruler and walking path intersects nothing.

## Acceptance

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Lock camera: choose one focal length such as 35mm, camera height 1.5 meters and zero tilt, then render one empty scene reference. | Pass / fail, with date |
| Check 2 | Place characters: set character height share for the shot, 50% for medium, 80% for wide, using simple blocks rather than detailed models. | Pass / fail, with date |
| Check 3 | Place props and limits: add doors, tables and windows that affect paths to scale and mark nearest and farthest character limits. | Pass / fail, with date |
| Check 4 | Review from above: switch to top view to check distances to camera and intersecting paths, then export one layout image with dimensions. | Pass / fail, with date |

## Same-site next reads

<a href="../animation-storyboard-ratio/">Storyboard frames and safe areas: composing 16:9 footage that survives 9:16 crop</a> · <a href="../animation-keyframe-spacing/">Keyframe spacing: three spacings that change the speed of one action</a>

<figure class="article-photo" data-media-id="photo-animation-spring-concept-art-storyboard" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-spring-concept-art-storyboard-400.webp 640w, /assets/media/derived/photo-animation-spring-concept-art-storyboard-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-spring-concept-art-storyboard-800.webp" alt="Licensed stock context photo related to 3D blockout: lock one camera focal length before placing props (not a test of this page)" width="1280" height="643" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3D blockout: lock one camera focal length before placing props. <span class="media-credit">Photo: Uploaded by David Revoy/Blender Foundation · CC BY 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Experience note: "3D blockout: lock one camera focal length before placing props" is an editorial guide from TVCN's production experience, not a published study or controlled test. Treat its figures as starting points. Verify on your own gear first.

<!-- SOURCES_END -->
