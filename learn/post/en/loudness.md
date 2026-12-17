---
id: post.sound.loudness.en
site: post
type: article
lang: en
route_role: core
translation_key: post.sound.loudness
translation_status: reviewed
title: 'Loudness: Platform Target and True Peak'
summary: Deliver to the platform's loudness target and leave true-peak headroom. Loud
  is not good.
slug: loudness
aliases:
- loudness
canonical_site: post
canonical_path: /en/article/loudness/
status: published
diagram: /images/diagrams/en/loudness.svg
diagram_alt: 'Structure diagram for Loudness: Platform Target and True Peak.'
diagram_caption: Watch "Mix to the platform target, commonly -14 LUFS." and "Set true
  peak at -1 dB and leave"; judge whether removing one shot makes the scene faster
  rather than muddier.
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [post.color.lut, post.delivery.mastering, shoot.camera.composition]
depth: deep
deep_minutes: 5
sources:
- S27
- S35
test_context: 'Review setup: Windows 11 (RTX 3060) + macOS 14 (M1); re-run in DaVinci
  Resolve 20 and Premiere Pro 2025; results vary by machine.'
known_failures: 'Known failures: older-version timelines break; camera Logs need remapping;
  lost proxies require relinking.'
verified: 2026-11-22
source_kind: sourced
---
<p>Make dialogue clear at normal monitoring, then match overall loudness to the platform target. Do not raise the master gain to rescue dialogue. Check true peak before export and leave 1–2 dB for encoding so platform compression does not clip.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="loudness-core">
  <img src="/images/diagrams/en/loudness.svg" alt="Structure diagram for Loudness: Platform Target and True Peak.">
  <figcaption>Watch "Mix to the platform target, commonly -14 LUFS." and "Set true peak at -1 dB and leave"; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="sound-post-core">
  <img src="/images/diagrams/en/sound-post.svg" width="1280" height="720" alt="Comparison diagram of Loudness: Platform Target and True Peak and Sound Post: Final Mix, Masters and the Receiving Chain.">
  <figcaption>Compare <a href="https://post.tvcn.org/en/article/sound-post/">Sound Post: Final Mix, Masters and the Receiving Chain</a>: check whether The upper flow locks the premix, then verify Deliver to the platform's loudness target and leave true-peak he here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Targets differ by platform; check the current spec before delivery. If one master goes to several platforms, export separate versions rather than one universal file

Conclusion:Deliver to the platform's loudness target and leave true-peak headroom. Loud is not good.

<p><strong>Dialogue first, platform target, true-peak headroom</strong></p>
<p>Targets differ by platform; check the current spec before delivery. If one master goes to several platforms, export separate versions rather than one universal file.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Platforms often target -14 LUFS with a -1 dB true peak | Louder is not better. Maxing music and relying on captions for dialogue may grab attention, but nobody finishes the film. If dialogue is unclear, go back to the mix, not the master fader |
| Field conditions | Field practice: Mix to the platform target, commonly -14 LUFS | Do not treat loudness as competition; a flattened limiter makes dialogue tiring |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

<p>Louder is not better. Maxing music and relying on captions for dialogue may grab attention, but nobody finishes the film. If dialogue is unclear, go back to the mix, not the master fader.</p>

## Do this

<p>A 60-second delivery sounds right in headphones but fails the platform check. Loudness is not pushing the fader up: set 1 read at -14 LUFS, leave 0.5-1 dB of margin below true peak, then confirm on a phone speaker.</p>

<ol><li>Measure the 60-second mix once against the -14 LUFS target</li><li>Measure again 30 seconds later and record 2 true-peak readings</li><li>Leave 0.5-1 dB of margin below -1 dBTP and export 1 master</li><li>Sample 2 dialogue passages and 1 music passage for short-term levels</li><li>Play once on a phone speaker, then read the meter again</li><li>If over target, return to dialogue and dynamics instead of the limiter</li></ol>

## Worked example

Conditions: a composite drill of a 60-second web delivery at -14 LUFS, true peak at -1 dBTP with 0.5-1 dB of margin, 2 meter reads and 1 phone-speaker check, not a client case.

| Step | Operation | Observable result |
|---|---|---|
| 1 | Measure the 60-second mix once against the -14 LUFS target | 1 read lands within 1 LUFS of target with 0 guesses by ear |
| 2 | Measure again 30 seconds later and record 2 true-peak readings | 2 readings at or below -1 dBTP with 0.5 dB or less between them |
| 3 | Leave 0.5-1 dB of margin below -1 dBTP and export 1 master | 1 export at -1.5 to -2.0 dBTP with 0 seconds of continuous red |
| 4 | Sample 2 dialogue passages and 1 music passage for short-term levels | 2 dialogue passages in the same range with 0 words masked by music |
| 5 | Play once on a phone speaker, then read the meter again | 2 dialogue passages stay clear with 0 level breaches |
| 6 | If over target, return to dialogue and dynamics instead of the limiter | limiter gain reduction stays at or under 1 dB with 0 flattened passages |

Failure contrast: if step 3 slams the limiter to 0 dBTP, music flattens dialogue. Return to the -14 LUFS mix, leave 0.5-1 dB of margin and export 1 new master.
Final decision: 2 reads within 1 LUFS of -14, 2 true-peak readings at or below -1 dBTP, 0.5-1 dB of margin and no more than 1 dB of limiter reduction; otherwise remix before delivery.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 60, 14, 1, 0.5, 1, 2 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| Louder is not better. | Mix to the platform target, commonly -14 LUFS. | Set true peak at -1 dB and leave another 0.5 to 1 dB of margin | Integrated loudness sits near the platform target, not guessed by ear |
| Do not treat loudness as competition; a flattened limiter makes dialogue tiring | Do not slam the limiter; go back to dialogue and dynamics | Check 1 is only staged ("Integrated loudness sits near the platform target, not guessed by ear | True peak stays at or below -1 dB with no continuous red |
| Deliver to the platform's loudness target and leave true-peak headroom. | Targets differ by platform; check the current spec before delivery. If one master goes to several platforms, export separate versions rather than one universal file | Do not treat loudness as competition; a flattened limiter makes dialogue tiring | Dialogue stays clear and music or ambience does not flatten the dynamics |

## Failure and fix

<ul><li><strong>Slam to 0 dBTP:</strong>the limiter flattens music and dialogue turns muddy; go back to the mix, set -1 dBTP and keep 0.5-1 dB of margin.</li><li><strong>Average only:</strong>the -14 LUFS average passes while transients hit 0 dBTP; take 2 true-peak readings as well.</li><li><strong>Mix in headphones only:</strong>headphones and a phone differ by 1 perceptible step and 2 dialogue lines vanish on the small speaker; check once on a phone.</li></ul>

## Reusable output

<a href="../../assets/templates/loudness-record.en.md" download>Download the Loudness: Platform Target and True Peak work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Check

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Integrated loudness sits near the platform target, not guessed by ear.</li><li><strong>2.</strong> True peak stays at or below -1 dB with no continuous red.</li><li><strong>3.</strong> Dialogue stays clear and music or ambience does not flatten the dynamics.</li></ul>

<ul><li>Integrated loudness sits near the platform target, not guessed by ear.</li><li>True peak stays at or below -1 dB with no continuous red.</li><li>Dialogue stays clear and music or ambience does not flatten the dynamics.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Mix to the platform target, commonly -14 LUFS.". Note one timecode and one difference before keeping it.</p>

<!-- DEEP_DIVE_START -->
## Deep dive
<p><strong>About 5 minutes.</strong> Loudness is not turning the volume up. It is making dialogue survive the platform, headphones, and a phone speaker.</p>
### LUFS is not a volume knob
<p>LUFS is the average loudness of the whole film, not a single second. Platforms often target -14 to -16 LUFS with true peak near -1 dB; check the platform's current spec.</p><p>Make dialogue hold first, then add music and ambience. If music makes you push dialogue up, the final mix will be loud and unintelligible.</p>
### Check in this order
<p>Listen to dialogue alone, then with music, then with ambience. Play it on a phone speaker, headphones, and a laptop. A meter gives numbers; a line you cannot understand still needs a re-cut.</p><p>Mark the quietest line and the loudest line, and jump straight to both before delivery. If the extremes hold, the middle usually holds too.</p>
### A phone speaker is the final exam
<p>Play the film on a phone at half volume and stand two meters away. A line you cannot hear is a mix problem, not a listener problem.</p><p>A phone speaker removes low end; the more bass in the music, the muddier the dialogue. Protect the midrange before mood.</p>
### The balance of music and ambience
<p>In dialogue scenes, music stays under and ambience fills the room; only in wordless passages can music lead. Do not run music from first frame to last or the audience tires.</p><p>Every time you add a layer, solo the dialogue and confirm it still holds. If it does not, lower the new layer, do not push the dialogue.</p>
### Ten listening checks before delivery
<ul><li>Solo dialogue and confirm every line is intelligible</li><li>Add music and listen again</li><li>Add ambience and listen again</li><li>Play on a phone at half volume from two meters</li><li>Listen on headphones for sibilance and clipping</li><li>Listen once on a laptop speaker</li><li>Mark the timecode of the quietest line</li><li>Mark the timecode of the loudest line</li><li>Jump to both before delivery</li><li>Confirm true peak does not exceed minus one</li></ul><p>A loudness meter proves the number, not that the audience understood. The last pass belongs to your ears, not your eyes. Play it for someone who has not seen it and ask which line they missed; that is usually the fix.</p>
<!-- DEEP_DIVE_END -->



<figure class="article-photo" data-media-id="photo-post-audiovisualstudio" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-audiovisualstudio-400.webp 640w, /assets/media/derived/photo-post-audiovisualstudio-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-audiovisualstudio-800.webp" alt="Licensed stock context photo related to Loudness: Platform Target and True Peak (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Loudness: Platform Target and True Peak. <span class="media-credit">Photo: Oscar · CC BY SA 3.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon-400.webp 640w, /assets/media/derived/photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-hk-eastern-district-sai-wan-ho-lei-king-road-hon-800.webp" alt="Licensed stock context photo related to Loudness: Platform Target and True Peak (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Loudness: Platform Target and True Peak. <span class="media-credit">Photo: Ting Yuet Tsang 08 · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [The Platform Rejected It](https://tvcn.org/en/article/method-platform-reject/) upstream, [Tutorial Template: Goal, Steps, Check](https://formats.tvcn.org/en/article/tutorial-template/) downstream and [Foley: Steps, Cloth, Doors](https://post.tvcn.org/en/article/foley/) sideways.

## References and further reading

- [S27] [ITU-R BS.1770: Loudness and True Peak](https://www.itu.int/rec/R-REC-BS.1770/en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Dialogue first, platform target, true-peak headroom" section against BS.1770 loudness measurement, not microphone buying advice; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Limits" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
<!-- SOURCES_END -->

