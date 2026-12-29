---
id: tools.template.tool-vertical-safe-area.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-vertical-safe-area
translation_status: ai_edited
title: "Vertical 9:16 safe-area template: caption placement on 1080×1920"
summary: "A pixel-level safe-area template for vertical video: where to place titles, eyeline, captions and areas covered by app buttons, with specs and checks."
slug: tool-vertical-safe-area
aliases: [tool-vertical-safe-area]
canonical_site: tools
canonical_path: /en/article/tool-vertical-safe-area/
status: published
diagram: /images/diagrams/en/tool-vertical-safe-area.svg
diagram_alt: Vertical 9:16 safe-area template diagram
diagram_caption: On a 1080×1920 canvas leave 220px top, 360px bottom and 60px each side for platform UI.
difficulty: beginner
stage: field-note
format: worksheet
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [S-BH, S-ADOBE, S-W3C]
depth: deep
deep_minutes: 7
related: [tools.template.tool-multiplatform-cut-check, formats.case.case-podcast-vertical]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["generation"]
---
<!-- DEEP_DIVE_START -->
<p>Task and bottom line: Vertical is not horizontal jammed into a tall frame; reserve the zones platform UI covers, then place people and captions in the truly visible middle.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-vertical-safe-area-core-en">
 <img src="/images/diagrams/en/tool-vertical-safe-area.svg" width="1280" height="720" alt="Vertical 9:16 safe-area template diagram">
 <figcaption>On a 1080×1920 canvas leave 220px top, 360px bottom and 60px each side for platform UI.</figcaption>
</figure>
<!-- DIAGRAM_END -->

Top status bars, right-side buttons and bottom copy differ across apps. Dividing 1080×1920 into safe areas lets one export survive many players.

| Zone | Pixel range | Place here |
| --- | --- | --- |
| Top danger | 0–220px | No title or eyes |
| Middle safe | 220–1560px | Eyes, subject, upper third |
| Caption band | 1200–1500px | Max 14 characters per line, dark outline |
| Bottom danger | 1560–1920px | Avoid buttons, handle and cart |

## How to do it

1. **Add 4 safe guides on 1080×1920**: Mark top 220, bottom 1560 and 60 from each side in the editor; toggle them on before export.
2. **Put eyes in the upper third**: Place eyes around 600–700px height with headroom and eyeline space toward the look direction.
3. **Keep captions in the lower-middle band**: Set caption baseline near 1300–1450px, max 14 characters per line, white with dark outline or translucent backing.
4. **Preview in the real app**: Check that right-side buttons and bottom copy cover neither captions nor product.

Worked example: On a 1080×1920 frame set eyes at y=640, captions at y=1380, 60px side margins and a title at y=260 clear of the 220px top zone. Keep the bottom 360px background only; in-app preview, the 120px right button column overlaps no text.

## Common failures and pitfalls

- Captions at 1800px hidden by handle and cart
- Top of head touching the frame edge so it looks chopped
- White text with no outline over a bright window

- [ ] 1080×1920 guides built and checked per shot
- [ ] Eyes in upper third with eyeline space
- [ ] Captions stay above bottom 360px and under 14 characters
- [ ] Preview passed in target app

<!-- SOURCES_START -->
## References and further reading

- B&H Explora photography and lighting guides, https://www.bhphotovideo.com/explora (checks exposure, lighting and sound basics)
- Adobe Premiere Pro user guide, https://helpx.adobe.com/premiere-pro/user-guide.html (checks edit, colour and export settings)
- W3C WCAG 2.1 Quick Reference, https://www.w3.org/WAI/WCAG21/quickref/ (checks caption readability and contrast)

<!-- SOURCES_END -->
