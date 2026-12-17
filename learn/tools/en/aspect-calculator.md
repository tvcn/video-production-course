---
id: tools.calculator.aspect-calculator.en
site: tools
type: calculator
lang: en
route_role: core
translation_key: tools.calculator.aspect-calculator
translation_status: reviewed
translation_reviewed: 2026-11-28
title: 'Aspect Ratio Calculator: Maximum Crop Is Not Safe Composition'
summary: 'Cropping 3840×2160 to 9:16 keeps 1215×2160 and about 31.64 percent of the pixels; check delivery resolution first, then subject, action and subtitle safety separately.'
slug: aspect-calculator
aliases:
- aspect-calculator
canonical_site: tools
canonical_path: /en/article/aspect-calculator/
status: published
diagram: /images/diagrams/en/aspect-calculator.svg
diagram_alt: 'A 3840×2160 16:9 source cropped maximally to 9:16 keeps 1215×2160 and removes about 1312.5 pixels per side; subject and subtitle safety still need a separate delivery check'
diagram_caption: 'Compare the source on the left, the 1215×2160 maximum retained frame in the middle and the delivery check on the right: geometric crop answers whether pixels fit, not whether the subject is safe. Position the crop, then inspect action and subtitles in the target preview. Original TVCN explanatory diagram, not a platform safe-area specification.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Tools Desk
last_verified: '2026-11-28'
review_due: '2027-05-28'
depth: deep
deep_minutes: 9
sources: [S127, S135, S128]
related: [shoot.camera.composition, formats.drama.vertical-drama, tools.delivery.delivery-specs]
source_kind: sourced
test_context: "Copy and geometry review only: no real footage, platform preview or sharpness test was used. The 3840×2160 source, 9:16 target, 1080×1920 delivery size and subject positions are teaching assumptions."
known_failures: "Known limits: maximum inscribed crop ignores subject position, action margin, subtitles, secondary platform crop, pixel aspect ratio, anamorphic processing and output scaling. Integer rounding can also create small differences in retained proportions."
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="aspect-calculator-core">
  <img src="/images/diagrams/en/aspect-calculator.svg" width="1280" height="720" alt="A 3840×2160 16:9 source cropped maximally to 9:16 keeps 1215×2160 and removes about 1312.5 pixels per side; subject and subtitle safety still need a separate delivery check">
  <figcaption>Compare the source on the left, the 1215×2160 maximum retained frame in the middle and the delivery check on the right: geometric crop answers whether pixels fit, not whether the subject is safe. Position the crop, then inspect action and subtitles in the target preview. Original TVCN explanatory diagram, not a platform safe-area specification.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="tools-aspect-calculator-deep-check">
  <img src="/images/diagrams/en/tools-aspect-calculator-check-en.svg" width="1280" height="720" alt="Aspect Ratio Calculator: Maximum Crop Is Not Safe Compositio three-step field check diagram">
  <figcaption>Compare these three checks before starting: Confirm effective source width and height…; Write target ratio and target pixels from the…. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

The task is to turn an aspect ratio into explicit retained pixels, then decide whether that version can be delivered. The default teaching source is **3840×2160 (16:9)** and the target is **9:16**. Because the source is wider, the maximum crop keeps **1215×2160**, only about **31.64%** of the original pixels, removing about 1312.5 pixels from each side when centred.

1215×2160 is a geometric maximum, not safe composition. The subject may stand on a removed side, action may leave the frame and subtitles may sit under platform controls. Check delivery pixels first, then determine crop position, subject and action margin, and subtitle safe area separately in the target preview.

<!-- CALCULATOR -->

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Source 3840×2160 | Source-file properties, camera specification or timeline information | Treating proxy resolution as the master size |
| Target ratio 9:16 | Delivery list or project brief | Replacing an explicit ratio with "vertical" |
| Target pixels and frame rate | Recipient's current written specification | Assuming matching ratios mean matching delivery settings |
| Pixel aspect and display ratio | Source interpretation and editing/encoding settings | Ignoring non-square pixels or misinterpreting them |
| Subject and action range | Full-clip playback, rehearsal marks and storyboard | Locking the crop from a poster frame or first frame |
| Subtitle and interface occlusion | Target platform preview and subtitle safe-area guidance | Treating everything inside the frame as safe for subtitles |
| Source crop, stabilization and anamorphic state | Lens metadata, camera modes and effects stack | Blindly cropping footage that is already cropped or transformed |

Use it to compare inscribed square, 4:5 and 9:16 crops from landscape masters and to identify pixel shortages early. It does not choose a creative crop position or simulate distortion, optical anamorphic processing, stabilization loss, secondary platform crop or subtitle readability; each needs a target-image check.

## How to do it

1. Confirm effective source width and height from file properties, excluding proxies, display scaling and borders; record 3840×2160 here.
2. Write target ratio and target pixels from the delivery list. Treat 9:16 as the geometric target and 1080×1920 as a separately declared teaching delivery assumption.
3. Compare source ratio 3840÷2160 with target ratio 9÷16. The source is wider, so keep height and crop width.
4. Keep 2160 height and calculate 2160×9÷16 = 1215 width; record the widget's integer result as 1215×2160.
5. Recalculate total crop and retained pixel share instead of describing the result as "half the height" or a small side trim.
6. Play the complete action and position the horizontal crop window so the subject, hands, props and critical eyeline survive the full movement.
7. Check the target pixels for downscaling. Here 1215×2160 to 1080×1920 is proportional downscaling, but actual encoding quality still needs review.
8. Overlay target subtitle and interface-occlusion previews, inspect line breaks, safe areas and possible secondary crop, then export a sample for sign-off.

Geometry comes before content because enough pixels do not prove a usable composition. Content comes before delivery because a correct ratio does not prove that action or text survives. Record them separately so repositioning a crop does not require recalculating the ratio, while changing the ratio requires reviewing the full action again.

## Worked example

Conditions: all values are teaching assumptions. A 3840×2160, 16:9, square-pixel source with no additional in-camera crop; target ratio 9:16, with 1080×1920 used separately as a teaching delivery size. No real footage or platform interface was tested.

### Full substitution

| Step | Calculation or action | Result |
|---|---|---|
| 1 | Source ratio = 3840 ÷ 2160 | ≈ 1.7778, or 16:9 |
| 2 | Target ratio = 9 ÷ 16 | 0.5625, or 9:16 |
| 3 | Source ratio > target ratio, so keep height and crop width | Retained height 2160px |
| 4 | Retained width = 2160 × 9 ÷ 16 | 1215px; rounded result 1215×2160 |
| 5 | Total horizontal crop = 3840 − 1215 | 2625px; about 1312.5px per side when centred |
| 6 | Retained pixels = 1215 × 2160 | 2,624,400px |
| 7 | Retained share = 2,624,400 ÷ (3840 × 2160) | ≈ 31.64%; about 68.36% removed |
| 8 | Compare with 1080×1920 | Proportional reduction of about 88.89%; not a safe-composition pass |

Final decision: the geometric crop has enough pixels to reduce to 1080×1920, but do not lock a centred crop yet. Position it after reviewing the full action. If the critical subject cannot be retained, shoot natively vertical, reblock the shot or design a dedicated vertical version rather than enlarging a cropped area.

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Retained pixels meet delivery size | Continue with action and subtitle checks | Export a target-aspect sample | Actual file matches target resolution |
| Subject falls outside the maximum crop | Move the crop window and recompose if needed | Shoot natively vertical or design a separate version | Full action and critical props remain visible |
| Subject fits but action leaves the frame | Reduce subject size or lengthen the shot | Deliver a wider ratio | Maximum action range passes preview |
| 1215×2160 must enlarge to 2160×3840 | Prefer a smaller delivery size or reshoot | Accept enlargement and inspect the result | Target-size detail passes actual viewing |
| Platform may crop again | Redraw safe areas from the current preview | Submit a conservative-safe-area version | Subject and subtitles survive interface states |
| Source already has stabilization or in-camera crop | Recalculate with effective post-effect pixels | Export an uncropped master with effects disabled | Effective dimensions match the effects stack |
| Horizontal subtitles become too long vertically | Reflow lines and reposition them | Shorten the translation or make a subtitle-specific version | Target-aspect text remains readable and avoids the subject |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Calculator result is treated as a safe area | Maximum inscribed crop describes only geometry | Record subject, action, subtitle and interface ranges separately |
| Landscape-to-vertical crop shows half a person | Centre cropping was not positioned for the content | Move the window per shot or reshoot |
| Retained pixels display about 32% | A 16:9 frame has much more area than an inscribed 9:16 frame | Verify 1215×2160 and 2,624,400px instead of calling it an error |
| Each side is recorded as 1312px | The 0.5px rounding difference was ignored | Record 1312.5px theoretical crop and the implementation's pixel-alignment rule |
| Ratio is correct but the image stretches | Output ratio differs or pixel aspect is interpreted incorrectly | Scale proportionally and inspect source, sequence and output pixel aspect |
| Preview passes but the published version crops | The target region/version interface preview was not used | Redraw safe areas from the current preview and export a test |
| Enlarged detail remains unacceptable | 1215×2160 is insufficient for the higher output size | Use a higher-resolution source, native vertical capture or a smaller delivery |

### Avoid

Do not call the maximum crop safe composition. Do not decide a whole shot from one still. Do not ignore proxies or in-camera crop. Do not stretch non-proportionally to fill a ratio. Do not promise subtitle safety without the target preview.

## Acceptance checklist

- [ ] Effective source size is confirmed as 3840×2160 with proxies, display scaling and extra crop excluded.
- [ ] Target 9:16 and delivery pixels are recorded separately; 1080×1920 is labelled as a teaching assumption.
- [ ] Ratio comparison is correct and the rounded retained size is reproducible as 1215×2160.
- [ ] Total horizontal crop is 2625px and centred crop is about 1312.5px per side.
- [ ] Retained pixels are 2,624,400, about 31.64%, with about 68.36% removed rather than a vague "half."
- [ ] Crop position follows full action; subject, hands, props and critical eyeline remain visible.
- [ ] Subtitles, interface occlusion and possible secondary crop are checked in the target aspect.
- [ ] Exported sample size, ratio and appearance pass review; the example is not presented as platform guidance.

## Reusable output

<a href="../../../assets/templates/aspect-calculator-record.en.md" download>Download the aspect-conversion and safe-composition record template (Markdown)</a>

The template covers effective source size, target ratio, retained pixels, crop position, full action range, subtitle safe area and export review. Add a row for each shot or version and retain the earlier crop position for rollback.

## Limits

- The calculator finds the largest integer-inscribed crop at the target ratio; it does not choose a creative position or prove subject, action, subtitle or platform-interface safety.
- 3840×2160, 9:16 and 1080×1920 are teaching assumptions. This page contains no real-footage, platform-preview or sharpness test.
- The model does not handle pixel aspect ratio, anamorphic lenses, stabilization, additional crop, secondary crop or non-proportional output; inspect the real file and effects stack.
- Final acceptance uses the target delivery file, target-aspect playback and recipient preview; sufficient maximum pixels are only one condition.

<!-- AI_DESK_RECHECK -->

## Desktop recheck record (AI-assisted, 2026-12-16)

Experience page. An AI-assisted desk review of the page Aspect Ratio Calculator: Maximum Crop Is Not Safe Composition checked the conclusion and limits sections, 0 boundary bullets, 37 table rows, 8 checklist items, 1 figures and 1 template links for presence and consistency. This is a structural desk recheck, not a field test, and it verifies no gear, location, price or legal outcome. Retest under real conditions before use.





<figure class="article-photo" data-media-id="photo-tools-five-d-mount-cinema-camera-lenses-02" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-five-d-mount-cinema-camera-lenses-02-400.webp 640w, /assets/media/derived/photo-tools-five-d-mount-cinema-camera-lenses-02-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-five-d-mount-cinema-camera-lenses-02-800.webp" alt="Licensed stock context photo related to Aspect Ratio Calculator: Maximum Crop Is Not Safe Composition (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Aspect Ratio Calculator: Maximum Crop Is Not Safe Composition. <span class="media-credit">Photo: JosephCoston · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611-400.webp 640w, /assets/media/derived/photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-datavideo-hs-4000-portable-video-switcher-2025072611-800.webp" alt="Licensed stock context photo related to Aspect Ratio Calculator: Maximum Crop Is Not Safe Composition (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Aspect Ratio Calculator: Maximum Crop Is Not Safe Composition. <span class="media-credit">Photo: TurnOnTheNight · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
## Sources and method notes

- [S127] [Tiffen: Tiffen](https://www.tiffen.com/). Official entry registered on 2026-12-16. Checks Checks photographic filter types and factors; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261020081318/https://tiffen.com/)
- [S135] [Panasonic: Lumix Support](https://www.panasonic.com/global/consumer/lumix/support.html). Official entry registered on 2026-12-16. Checks Checks camera manuals and recording specs; it does not replace a field test, and current specs or terms on the official site prevail. · No public snapshot (checked 2026-12-16)
- [S128] [LEE Filters: LEE Filters](https://www.leefilters.com/). Official entry registered on 2026-12-16. Checks Checks photographic and lighting filter data; it does not replace a field test, and current specs or terms on the official site prevail. · [Archived snapshot](https://web.archive.org/web/20261206133608/https://www.leefilters.com/)

Method note: values, steps and filenames on this page are TVCN teaching exercise settings, not field measurements or client results; sources check terminology, norms and method limits.
<!-- SOURCES_END -->
