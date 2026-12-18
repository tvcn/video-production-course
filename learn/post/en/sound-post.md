---
id: post.sound.sound-post.en
site: post
type: article
lang: en
route_role: core
translation_key: post.sound.sound-post
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "Sound Post: Final Mix, Masters and the Receiving Chain"
summary: "Start from a locked premix, verify routing and channels, master and measure against a written brief, then test the actual encoded file and receiving playback path."
slug: sound-post
aliases: [sound-post, audio post, final mix, mastering, loudness, true peak, channels, receiving chain]
canonical_site: post
canonical_path: /en/article/sound-post/
status: published
difficulty: intermediate
stage: post
format: workflow
tools: [audio, edit]
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/sound-post.svg
diagram_alt: "Final-mix delivery chain: lock the premix, verify routing and channels, create the master, measure loudness and true peak, derive encoded files, then check receiver decoding and playback."
diagram_caption: "First check that the premix is locked and routing/channels meet the brief, then inspect master measurements and encoded files. For silent or distorted receivers, isolate file, decoding, device and playback path."
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
sources: [S27, S35]
depth: deep
deep_minutes: 9
related: [post.sound.sound, post.sound.loudness, post.delivery.mastering]
test_context: "Checked through delivery-brief fields, BS.1770 terminology, fictional arithmetic and receiving-chain fault isolation. No client-file measurement, specific software rerun, platform-transcode pass or broadcast certification is claimed."
known_failures: "Check deliberately for final mixing before premix lock, duplicated bus gain, compliant loudness with excessive true peak, stereo cancellation or swapped channels, master/encode confusion, clipping after platform transcoding, receiver decoding or routing faults, and listening values substituted for written targets."
content_type: practical-guide
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="sound-post-core">
  <img src="/images/diagrams/en/sound-post.svg" width="1280" height="720" alt="Final-mix delivery chain: lock the premix, verify routing and channels, create the master, measure loudness and true peak, derive encoded files, then check receiver decoding and playback.">
  <figcaption>First check that the premix is locked and routing/channels meet the brief, then inspect master measurements and encoded files. For silent or distorted receivers, isolate file, decoding, device and playback path. Original TVCN flow diagram, not a measured interface.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-sound-post-deep-check">
  <img src="/images/diagrams/en/post-sound-post-check-en.svg" width="1280" height="720" alt="Sound Post: Final Mix, Masters and the Receiving Chain three-step field check diagram">
  <figcaption>Compare these three checks before starting: Build a delivery card; Lock the input. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Sound post begins with a locked premix; it does not reopen the dialogue/ambience/music layer order. Confirm the delivery brief, routing, channels and reference playback path before bus processing and mastering. Measure whole-program integrated loudness and true peak against the target method—never infer them from clip peaks or phone listening. After the master passes, measure the actual delivery encode and trace the receiving chain through file, decoding, device and playback path.

## When to use it

| Input or condition | Where to confirm it | Common mistake or limit |
|---|---|---|
| Premix and reference picture are locked | Premix filename, version, checksum or controlled path | Final mixing while edit and layers still change |
| Recipient has a written audio brief | Delivery specification, contract attachment or owner confirmation | Treating common internet targets as this project's standard |
| Sample rate, bit depth and container are explicit | Master and distribution-file specification fields | Writing only "WAV" or "high quality" |
| Channel layout is explicit | 2.0/5.1 layout, order and labels in the brief | Counting channels without checking mapping and phase |
| Routing can be traced | Tracks, buses, master output and export channel map | Duplicated bus gain or a silently omitted layer |
| Measurement scope and method are known | Specified whole program, loudness type, true peak and tolerance | Measuring only the loudest seconds or sample peaks |
| Reference monitoring is repeatable | Device, level position, interface and room notes | Changing volume while repairing and losing the comparison |
| Actual delivery files are available | Master, encode and downloadable platform-processed version | Testing only project playback, not delivery |

Use this for short films, interviews, ads and platform distribution once the premix is locked. Prerequisites are intelligible dialogue, continuous ambience and balanced music, with version-changing automation closed. If those still need repair, return to the sound and dialogue-mixing articles.

## How to do it

1. Build a delivery card. Record recipient, use, master/distribution formats, channel layout, loudness target, true-peak ceiling, tolerance, duration and confirmation date. Mark unknowns pending; never import another project's numbers.
2. Lock the input. Save the premix, picture version and stem snapshot; record project sample rate, start timecode, total frames and running time. Derive the final mix from this version only.
3. Verify routing and channels. Follow source tracks to the master, checking mutes, sends, bus automation and channel mapping. Use left/right identification, mono fold-down and phase meters rather than counting tracks.
4. Establish reference monitoring. Log interface, speakers/headphones, room, playback position and project output level. Revisit the premix's softest, loudest and transition points so bus work does not change narrative hierarchy.
5. Apply minimal bus processing. Judge compression, limiting and EQ from whole-program dynamics and spectrum. Save a bypass, change one variable at a time, and do not use a limiter to hide both mix-balance and peak problems.
6. Export and measure the master. Export the lossless master to the brief and measure whole-program integrated loudness and maximum true peak with the target method. If static gain can reach target, calculate it first, then check true peak.
7. Derive and retest distribution files. Generate the required encode from a compliant master and recheck its actual loudness, true peak, sample rate, channels, duration and container. Measure an available platform-processed version separately.
8. Walk the receiving chain. Give the actual file to the receiver and check download integrity, decoding, device recognition, playback routing and output. Separate file, player, device and path faults, then record the receipt.

Specifications precede routing because channel errors and duplicated gain contaminate every measurement. Master measurement precedes encode measurement because coding and platform processing can change peaks and audible results. Compliant loudness is one acceptance result, not proof of intelligibility or a healthy receiver.

## Worked example: teaching arithmetic for a 90-second stereo master

Conditions: fictional 90-second film at 24 fps and 48 kHz. The recipient's teaching brief requires a 48 kHz/24-bit PCM lossless stereo L/R master, −18 LUFS integrated with ±0.5 LU tolerance, and maximum true peak no higher than −2 dBTP; distribution is AAC 320 kb/s, 48 kHz, 2.0 channels. Every number here is an explicit project-brief assumption, not a platform or broadcast standard.

| Step | Calculation or action | Result |
|---|---|---|
| 1 | 90 seconds × 24 fps = 2160 frames; copy master, distribution, loudness, peak and channel fields into the delivery card | Creates checkable targets instead of "common values" |
| 2 | Fictional premix master reads −20.2 LUFS integrated and −4.0 dBTP maximum; log file and measurement scope | Demonstrates arithmetic only, not a software measurement |
| 3 | Static gain: −18 − (−20.2) = +2.2 dB; predicted true peak: −4.0 + 2.2 = −1.8 dBTP | Loudness can reach target, but predicted peak exceeds the ceiling by 0.2 dB |
| 4 | Reject the over-limit result: inspect local peaks and bus processing; reduce the local peak without damage, then remeasure | Do not turn a 0.2 dB peak problem into whole-program hard limiting |
| 5 | Suppose the repair measures −20.0 LUFS and −2.0 dBTP; loudness remains 2.0 dB low, so rebalance dynamics | One limiting pass cannot prove both requirements |
| 6 | After adjustment, master V03 measures −18.1 LUFS and −2.1 dBTP; compare field by field | −18.1 lies within −18 ±0.5; −2.1 is below −2, so the teaching target passes |
| 7 | Encode AAC 320 kb/s, 48 kHz, 2.0 from V03; actual encode reads −18.1 LUFS and −1.7 dBTP | A passing master does not certify its encode; address the real encode against the brief |
| 8 | If the brief also caps the encode at −2 dBTP, lower the encode source by 0.3 dB and remeasure | Candidate becomes −18.4 LUFS with predicted −2.0 dBTP; actual remeasurement is mandatory |

Keep lossless master V03 and adjust/retest the distribution encode separately. Do not reuse the master report. If the recipient changes the target to a broadcast specification, 5.1 or a stricter peak ceiling, update the delivery card, routing and measurement method instead of retaining −18 LUFS and stereo assumptions.

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 90, 90, 24, 48, 48, 24 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | First action | Alternative | How to verify |
|---|---|---|---|
| Gain reaches loudness target but peak exceeds ceiling | Inspect local peaks and dynamics rather than crushing blindly | Lower overall gain to the brief and reconfirm loudness | Measure whole-program loudness and maximum true peak together |
| Loudness is low but peak is already at ceiling | Rebalance excessive dynamics or local peaks | Agree a more appropriate target version with recipient | Compare dialogue, music and transients before/after |
| Words disappear in mono fold-down | Check polarity, delay and correlated-signal cancellation | Repair phase-related tracks or routing | Correlation meter, mono listen and line-by-line check |
| Left and right appear swapped | Verify mapping with identification and real listening | Reorder export channels to the brief | Channel ID, phase and content records |
| Master is clean but encode clips | Re-derive and inspect encoding settings | Leave the brief's required encode headroom | Measure the actual encode, not the master report |
| Platform version sounds different | Obtain the processed version and locate the change | Contact recipient or revise distribution master | Compare loudness, peaks and audible result at matching timecodes |
| Receiver is silent while the file is healthy | Inspect player, device recognition and output routing | Compare with a known-good chain | Decode file, device menu and system output separately |

## Failures and fixes

| Symptom | Actual cause | Fix |
|---|---|---|
| Louder master, more exhausting dialogue | Master gain and hard limiting replaced layer repair | Return to the locked premix, reduce bus work and rebalance |
| Loudness passes but true peak fails | Only loudness was measured, not reconstructed peak | Treat local peaks or leave briefed headroom, then measure the actual file |
| Bass disappears in mono | Left/right correlated signals are inverted or delayed | Check polarity, delay and routing; repeat mono fold-down |
| One channel lacks dialogue | Source, send or export mapping omitted it | Trace source to output and identify every channel with a test signal |
| Project sounds right, download does not | Wrong export preset, encode or downloaded version | Verify checksum/version, media metadata and the actual downloaded file |
| Platform version is harsher than master | Encoding or platform processing changes peaks and spectrum | Obtain the processed version, compare matching timecodes and revise distribution |
| Receiver is silent while headphones work | Device fails to recognize the file or playback routes elsewhere | Check decoding, device menu, system output and external-device path |

## Acceptance checklist

- [ ] Written brief records use, format, sample rate, bit depth, channels, loudness, true peak, tolerance and confirmation date.
- [ ] Premix, picture, project and reference monitoring are locked; each final-mix round changes one variable and keeps a bypass.
- [ ] Routing is traceable from source to master; channel mapping, identification, mono fold-down and phase checks pass.
- [ ] Actual lossless-master parameters match the brief; project playback settings are not mistaken for file metadata.
- [ ] Whole-program integrated loudness and maximum true peak are measured to the target method and fall within tolerance.
- [ ] Distribution encode derives from a compliant master and is rechecked for loudness, true peak, sample rate, channels, duration and container.
- [ ] Available platform-processed files are retested; receiver file, decoding, device and playback routing are documented.
- [ ] Delivery list, measurement reports, open limits and receipt are archived; listening settings are not written as universal standards.

## Reusable output

Download the final-mix master and receiving-chain record. It keeps the written brief, routing checks, master measurements, encode retests and receiving faults together. Add a new row for every export rather than overwriting previous results.

<a href="../../../assets/templates/sound-post-record.en.md" download>Download the Final-Mix Master and Receiving-Chain Record (Markdown)</a>

> Intent split: starting from a locked premix, this page handles final mixing, channels, masters and receiving-chain measurement. Start with <a href="https://post.tvcn.org/en/article/loudness/">Loudness: Platform Target and True Peak</a> for the cluster judgement, then return here. Edit-to-premix dialogue/ambience/music layering belongs to sound and is not repeated.

<!-- INTENT_SCOPE -->
<section><h2>Intent boundary</h2><p>This page only covers "Sound Post: Final Mix, Masters and the Receiving Chain." It does not redesign dialogue/ambience/music layers or replace sound capture, creative sound design or dialogue premixing.</p></section>

## Limits

- This page covers final mixing, mastering and delivery measurement from a locked premix. It does not repeat the sound article's dialogue/ambience/music layering or replace dialogue mixing, ambience capture and creative sound design.
- −18 LUFS, ±0.5 LU, −2 dBTP, 48 kHz/24-bit, AAC 320 kb/s and stereo are fictional teaching-brief assumptions, not universal standards; the current project must use the recipient's written values.
- Loudness and true-peak compliance do not prove dialogue intelligibility, spatial quality, every-device playback or legal/platform certification; each needs separate acceptance.
- The example uses documentation and arithmetic only, with no client-file, software, encoder, platform or playback-device test; accept against actual delivery files and receiver-chain receipts.



<figure class="article-photo" data-media-id="photo-post-video-shooter-at-work" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-video-shooter-at-work-400.webp 640w, /assets/media/derived/photo-post-video-shooter-at-work-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-video-shooter-at-work-800.webp" alt="Licensed stock context photo related to Sound Post: Final Mix, Masters and the Receiving Chain (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound Post: Final Mix, Masters and the Receiving Chain. <span class="media-credit">Photo: KelvinJM · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-photo-two-female-technicians-at-editing-tables-w" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-photo-two-female-technicians-at-editing-tables-w-400.webp 640w, /assets/media/derived/photo-post-photo-two-female-technicians-at-editing-tables-w-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-photo-two-female-technicians-at-editing-tables-w-800.webp" alt="Licensed stock context photo related to Sound Post: Final Mix, Masters and the Receiving Chain (not a test of this page)" width="1280" height="943" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Sound Post: Final Mix, Masters and the Receiving Chain. <span class="media-credit">Photo: Unknown authorUnknown author · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


<!-- SOURCES_START -->
Read [The Shot Sheet: Turn One Line into Eight Shootable Shots](https://story.tvcn.org/en/article/storyboard/) upstream, [Sound rig: dual system, wireless, boom](https://shoot.tvcn.org/en/article/deep-sound-rig/) downstream and [Sound: Dialogue First, Music Later](https://post.tvcn.org/en/article/sound/) sideways.

## Sources and further reading

- [S27] [ITU-R BS.1770: Loudness and true-peak measurement](https://www.itu.int/rec/R-REC-BS.1770/en) — Project registry date 2026-11-27. Used to verify terminology for integrated/program loudness and true peak; not used to set this example's or a recipient's target numbers, and not proof that any file has passed testing. · [Archived snapshot](https://web.archive.org/web/20261201231935/https://www.itu.int/rec/R-REC-BS.1770/en)
- [S35] [Avid Resource Center](https://www.avid.com/resource-center) — Project registry date 2026-11-26. Used to verify operational entry points for timeline routing, automation, mixing and export; not used to confirm version-specific channel behavior, encoder results, loudness compliance or receiver performance. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)

<!-- SOURCES_END -->

