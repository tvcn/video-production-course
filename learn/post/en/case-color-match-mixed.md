---
id: post.case.case-color-match-mixed.en
site: post
type: case
lang: en
route_role: core
translation_key: post.case.case-color-match-mixed
translation_status: ai_edited
title: "Mixed-light grading debrief: matching window, tungsten and LED"
summary: "A grading debrief from a 5-shot mixed-light interior: grey card on set, scope matching, skin correction and 3 common failures."
slug: case-color-match-mixed
aliases: [case-color-match-mixed]
canonical_site: post
canonical_path: /en/article/case-color-match-mixed/
status: published
diagram: /images/diagrams/en/case-color-match-mixed.svg
diagram_alt: Four-step mixed-light grading debrief
diagram_caption: Shoot a grey card or white paper; align exposure and white balance on scopes before any look.
difficulty: beginner
stage: field-note
format: case-study
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-CC]
depth: deep
deep_minutes: 9
related: [main.path.path-editor-colorist, formats.case.case-local-ai-bookshop]
source_kind: sourced
content_type: case-study
formats: []
stages: []
---
<!-- DEEP_DIVE_START -->
<p>Task and bottom line: Mixed light is not the problem; auto white balance changing between angles is. Grading starts by making adjacent shots look like the same time and room, not by applying a look.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="case-color-match-mixed-core-en">
 <img src="/images/diagrams/en/case-color-match-mixed.svg" width="1280" height="720" alt="Four-step mixed-light grading debrief">
## How to do it

 <figcaption>Shoot a grey card or white paper; align exposure and white balance on scopes before any look.</figcaption>
</figure>
<!-- DIAGRAM_END -->

A room may mix daylight, warm bulbs and LED fill, so a filter makes skin drift orange then cyan. Shoot a reference, align on scopes, then add style.

| Step | What to watch | Pass standard |
| --- | --- | --- |
| Exposure match | Waveform or histogram midtones | Skin brightness within 0.3 stop across 5 shots |
| White balance | White paper or grey card and skin | White wall neutral, skin natural |
| Shot match | Cuts between neighbours | No colour or saturation jump |
| Look and export | Overall tone and platform compression | Phone and desktop look consistent, no banding |

1. **Shoot a grey card on set**: Record 3 seconds of grey card or white paper under each lighting condition; use it to set white balance and exposure.
2. **Match 5 shots on scopes**: Align midtones and black point first, then check the skin vector; do not push saturation by eye.
3. **Correct skin locally**: Fix blue window spill with a local temperature or mask instead of warming the whole frame and yellowing the background.
4. **Add the look LUT last**: Apply a stylistic LUT last at reduced strength; check on a phone for crushed shadows before export.

Worked example: Of 5 interior shots, 3 lean blue by the window and 2 yellow under bulbs. Match white balance from the grey card, align midtones near 45% brightness, bring skin from orange back to natural and keep 20% warmth in the lamps; then apply a look LUT at 30% strength with no banding on a phone.

## Common failures and pitfalls

- Leaving auto white balance on so skin shifts cold and warm between cuts
- Using a saturated filter to hide underexposure and amplifying noise
- Placing white subtitles over a blown-out window so they vanish

- [ ] Grey card or white paper for each lighting condition
- [ ] No exposure or white balance jump on cuts
- [ ] Skin natural, neither orange nor cyan
- [ ] Subtitle contrast and shadow detail checked on phone and desktop

<!-- SOURCES_START -->
## References and further reading

- B&H Explora photography and lighting guides, https://www.bhphotovideo.com/explora (checks exposure, lighting and sound basics)
- Adobe Premiere Pro user guide, https://helpx.adobe.com/premiere-pro/user-guide.html (checks edit, colour and export settings)
- Creative Commons licences explained, https://creativecommons.org/licenses/ (checks LUT and preset sources and licences)

<!-- SOURCES_END -->
