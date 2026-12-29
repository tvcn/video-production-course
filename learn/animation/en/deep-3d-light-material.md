---
id: animation.deep.deep-3d-light-material
site: animation
type: article
lang: en
route_role: core
translation_key: animation.deep.deep-3d-light-material
translation_status: source
title: '3D light and material: one variable at a time'
summary: Light and material disguise each other; lock one before judging the other.
slug: deep-3d-light-material
aliases:
- deep-3d-light-material
canonical_site: animation
canonical_path: /en/article/deep-3d-light-material/
status: published
diagram: /images/diagrams/en/deep-3d-light-material.svg
diagram_alt: 'Decision map for 3D light and material: one variable at a time: conditions, three gates, same-condition comparison and acceptance.'
diagram_caption: 'Follow the arrows for 3D light and material: one variable at a time: begin with Turn HDRI off, render 1 sphere with the key light only and record 1 terminator edge; move on to Render HDRI at 20% and 30%, one image each, and check that key direction and edge position stay the same.'
difficulty: intermediate
stage: deep-guide
depth: deep
deep_minutes: 9
format: deep-guide
authors:
- TVCN Editorial
last_verified: '2026-11-28'
review_due: '2027-05-28'
related: [animation.deep.deep-animation-qc, animation.deep.deep-blockout-to-animatic, formats.brand.brand-film]
sources:
- S62
- S59
source_kind: sourced
content_type: practical-guide
formats: ["animation-comic"]
stages: ["storyboard", "generation"]
---
<p>Light and material disguise each other; lock one before judging the other. This page joins 3D Lighting: Three Points and HDRI, Materials: Roughness and Specular and Render: Samples and Noise into a deliverable chain: write the condition, run one small experiment against three gates, and accept with one shared record.</p>
<!-- DIAGRAM_START -->

## Diagram

<figure class="article-diagram" data-media-id="deep-3d-light-material-core">
 <img src="/images/diagrams/en/deep-3d-light-material.svg" width="1280" height="720" alt="Decision map for 3D light and material: one variable at a time: conditions, three gates, same-condition comparison and acceptance.">
</figure>

<figure class="article-diagram" data-media-id="3d-pipeline-core">
 <img src="/images/diagrams/en/3d-pipeline.svg" width="1280" height="720" alt="Comparison diagram of 3D light and material: one variable at a time and The 3D Pipeline: Blockout to Render.">
 <figcaption>Follow the arrows for 3D light and material: one variable at a time: begin with Turn HDRI off, render 1 sphere with the key light only and record 1 terminator edge; move on to Render HDRI at 20% and 30%, one image each, and check that key direction and edge position stay the same.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The frame-by-frame answer
<p><strong>turn HDRI off so the key light alone shapes the form; compare roughness 0.2 and 0.8 on 2 spheres; keep HDRI at 20% to 30% and locate noise on a 50% low-sample image. If a step shows no difference, stop and fix that step.</strong></p>
<p>connect three-point lighting, material and render sampling in one session, and deliver a sheet with light intensity, HDRI share and roughness values.</p>

## Scope and limits

<ul><li>Do not start with HDRI; environment light hides the form.</li><li>Do not hide material with texture; wrong roughness looks like paper even with fine detail.</li><li>Do not brute-force noise with total samples; without the source, render time is spent in the wrong place.</li></ul>

## How to do it

<ol><li>Turn HDRI off, render 1 sphere with the key light only and record 1 terminator edge.</li><li>Render HDRI at 20% and 30%, one image each, and check that key direction and edge position stay the same.</li><li>Under the same light, render 2 spheres at roughness 0.2 and 0.8 and describe the highlight-size difference.</li><li>Delete the texture and judge the bare material first, then put 1 texture back.</li><li>Render 1 image at 50% sampling, look at light and material samples separately and adjust each once.</li><li>Put intensity, HDRI share and roughness in the hand-off sheet; ask for 1 test-sphere re-render.</li></ol>

## Worked example

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Turn HDRI off; render 1 sphere with key light only | Form reads; 1 terminator edge has a clear direction and position |
| 2 | Render HDRI at 20% and 30%, 1 image each | Key direction stays the same in 2 images; the edge stays on the same side |
| 3 | Render 2 spheres at roughness 0.2 and 0.8 under 1 light | Highlight-size difference is spoken aloud, not just a colour swap |
| 4 | Confirm highlights with texture off, then restore 1 texture | Highlight difference remains; the texture does not hide the material |
| 5 | Render 1 image at 50% sampling; adjust light and material samples once each | Noise is traced to 1 source; total samples do not double |
| 6 | Log intensity, share and roughness; ask for 1 sphere re-render | The next person reproduces key direction in 1 attempt without guessing HDRI state |

What goes wrong: if the terminator disappears at 30% HDRI in step 2, return to the key-light-first check and drop the share back to 20% for 1 more render. Do not replace the test sphere with 1 finished frame full of ambient light; then the key direction cannot be located at re-render.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Form and mood collapse into one ambient layer | HDRI was set before the key and the key has no job shaping form | Turn HDRI off, rebuild the key, then hold HDRI at 20–30 percent |
| Finer textures look more like paper and the material never changes | Texture was used instead of a roughness judgement | Remove texture, compare 0.2 and 0.8 highlights, then put texture back |
| Total samples double but noise stays in the shadows | Light samples and material samples were never separated | Adjust the matching sampler and check again on a 50 percent pass |
| The key direction changes after another artist renders the file | The hand-off recorded only the final image, not HDRI share or light values | Add intensity, share and roughness values, then re-render the sphere test |

## Acceptance checklist

- [ ] With HDRI off, 1 terminator edge is clear and the key light shapes the form
- [ ] 2 HDRI images at 20% and 30% keep the same key direction
- [ ] 2 spheres at roughness 0.2 and 0.8 show a describable highlight difference
- [ ] Texture is removed for the material check and then 1 texture is restored
- [ ] 1 image at 50% sampling locates noise; light and material samples are adjusted once each
- [ ] Intensity, share and roughness are logged; the next person re-renders 1 sphere; failures are archived with reasons.

## Reusable output

<a href="../../assets/templates/deep-3d-light-material-record.en.md" download>Download the lighting and material record template (Markdown)</a> Page-specific fields: 1 sphere with HDRI off, 2 images at 20% and 30%, 2 spheres at roughness 0.2 and 0.8, 50% low-sample noise location, 1 adjustment each to light and material samples, and logged intensity/share values. Record only observable facts, not "looks like paper".

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-30" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-30-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-30-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-30-800.webp" alt="Licensed stock context photo related to 3D light and material: one variable at a time (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3D light and material: one variable at a time. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-animation-stop-motion-val-ncia-31" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-animation-stop-motion-val-ncia-31-400.webp 640w, /assets/media/derived/photo-animation-stop-motion-val-ncia-31-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-animation-stop-motion-val-ncia-31-800.webp" alt="Licensed stock context photo related to 3D light and material: one variable at a time (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: 3D light and material: one variable at a time. <span class="media-credit">Photo: User:Coentor · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## References and further reading

- [S62] [Blender: Official Manual](https://docs.blender.org/manual/en/latest/) — Accessed 2026-11-26. Used to check terminology and method against Blender manual, not an industry pipeline standard; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261202045115/https://docs.blender.org/manual/en/latest/)
- [S59] [Adobe: After Effects Guide](https://helpx.adobe.com/after-effects/user-guide.html) — Accessed 2026-11-26. Used to check terminology and method against official After Effects guide, not a verdict on compositing aesthetics; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20260217155859/https://helpx.adobe.com/after-effects/user-guide.html)

<!-- SOURCES_END -->
