---
related: [ai.drama-character.en, ai.drama-continuity-check.en, ai.drama-edit.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Build dialogue, lip sync and a four-track mix in the right order"
summary: "An audience may forgive soft pictures longer than wrong sound. Lock dialogue, repair lip sync, add ambience and effects, then introduce music. Reversing that order makes every line change expensive."
lang: en
slug: "drama-audio"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 40
diagram: "../../assets/diagrams/audio.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/audio/"
legacy_path: "/en/drama/audio/"
translation_key: "ai.drama-audio"
hero_eyebrow: "Drama / Task page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"Dialogue track, lip-sync picture, ambience/effects/music stems, final mix and a measurement and rights log.","Time":"2–4 hours","Cost":"¥30–150 planning allowance","Level":"Intermediate","Not for":"Cloning a voice without consent or imitating a celebrity. This workflow does not support either."}
meta: ["Task page","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: dialogue is the first lock

Make every line understandable without subtitles before fixing mouths. Then add ambience and action sound, and only then add music with dialogue ducking. A line change after that point requires new timing, lip sync, subtitles and automation.

This project starts from -14 LUFS integrated and true peak no higher than -1 dBTP. These are targets, not measurements. Measure the actual complete export and record the tool, version and file; intelligibility outranks hitting a number by flattening the voice.

## Task map: one dialogue sheet, four sound layers

The dialogue sheet fixes role, text, emotion and time. Its WAV drives the dialogue track and lip sync; ambience, effects and music follow. Only the completed mix is measured for delivery. The diagram is a workflow, not an audio test.

![Flow from a dialogue sheet to a dialogue WAV and lip sync, then ambience, effects and music, followed by complete-file loudness measurement, listening checks and stem export.](../../assets/diagrams/audio.en.svg)

— Dialogue CSV → DX → lip sync; AMB/FX/MX follow → complete-file loudness and phone/headphone QC → master and four stems. Native reference audio stays muted to avoid doubled speech. Loudness values are project targets, not measured results. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Native audio or post-production voice?

| Method | Best for | Advantage | Risk |
| --- | --- | --- | --- |
| Native model audio | Short lines, ambience, presenters | Picture and sound are generated together | Wording may be wrong; edits can require regeneration |
| TTS plus lip sync | Long dialogue, multilingual work, revisions | Text can be changed independently | Mouth shape and emotion may feel stiff |
| Human recording plus lip sync | Emotion-led or commercial work | Most controllable performance | Needs performer, consent, time and recording space |
| No dialogue, sound design only | Atmosphere and visual brands | Avoids speech mismatch | Lower information density; picture must carry the story |

## Choose a lip-sync route, then respect its limits

Use an available image-to-video service for modifying an existing clip, an avatar service for presenter-style output, or a local lip workflow for private batch work. None reliably solves a strong profile, covered mouth, fast turn or several people speaking at once.

The reliable fix happens upstream: front-facing close-up, little occlusion and one sentence per shot. Lip sync is not magic applied after the edit.

| Route | Where | Suitable | Avoid |
| --- | --- | --- | --- |
| Kling lip-sync feature | Cloud | Existing footage with short dialogue | Long lines and strong profiles |
| HeyGen | Cloud | Digital-presenter footage | Complex emotion or multiple people |
| Hedra | Cloud | Character speaking to camera | Long takes and occluded mouths |
| LatentSync | Local | Private or batch processing | Poor source picture as a rescue case |

## Four layers: dialogue, ambience, effects, music

DX comes first and is reviewed solo. AMB is the continuous room tone that prevents artificial digital silence. FX punctuates visible events. MX is added last and ducked around speech; it supplies emotion, not plot.

Use at least a five-second ambience bed per location and crossfade it across cuts. Add close, restrained effects for meaningful actions. A full soundtrack is not automatically more realistic.

## Complete track layout for the shared 90-second example

The timeline uses 30fps non-drop-frame. Dialogue may be shorter than its shot, but the line must leave reaction and breath. Ambience crosses shot boundaries, effects align to visible events and music ducks during speech.

| Track | Content | Example in/out | Processing and acceptance |
| --- | --- | --- | --- |
| V1 | S02 final picture | 00:05:00–00:05:08 | 30fps; process lip sync only over the speaking interval |
| A1 DX | C01: Dad, I'm moving tomorrow. | About 00:05:01–00:05:06 | 48kHz WAV; review plosives, mouth closure and line end |
| A2 AMB | Living-room tone | 00:04:15–00:15:00 | Continuous across S01–S03 with crossfades |
| A3 FX | Box set down and clothing | Event near 00:05:02 | Align to final picture; do not mask consonants |
| A4 MX | Restrained piano bed | 00:05:00–00:05:08 | Add last; automate ducking around DX |
| A5 REF | Native generated audio | Same duration as V1 | Mute or remove from the bus to prevent double dialogue |

**Dialogue CSV example**

```text
shot_id,character,text,emotion,rate,start_tc,end_tc,expected_sec,voice_ref,status
S02,C01,Dad I&#x27;m moving tomorrow.,restrained,normal,00:00:05:01,00:00:05:08,3,C01_voice_v01,todo
S03,C02,Leave that radio alone.,firm,normal,00:00:09:00,00:00:09:04,4,C02_voice_v01,todo
Timecode is HH:MM:SS:FF at 30fps. Replace expected_sec with measured WAV duration after recording; these rows are planning examples.
```

## Loudness boundaries: target, measurement and response

LUFS describes integrated programme loudness; dBTP describes true peak between samples. They are not interchangeable. First achieve natural, clear dialogue, then measure the whole mix. If -14 LUFS requires crushing the voice, repair dynamics and masking instead.

| Check | Project target or boundary | How to verify | First response when outside |
| --- | --- | --- | --- |
| Dialogue clarity | At least 70% of lines understood on a phone speaker; no clipping | Compare with muted captions, then listen on speaker | Lower music/ambience and rebalance DX before raising master gain |
| Integrated loudness | -14 LUFS target; ±1 LU project tolerance | Meter the complete 90-second export | Adjust music and dynamics, then overall gain |
| True peak | ≤ -1 dBTP | Use the meter's true-peak mode | Limit peaks or lower gain; never hard-clip |
| Music ducking | Effective whenever dialogue is present | Listen to consonants and line endings | Repair automation rather than shouting the voice |
| Stem format | WAV 48kHz/24-bit; common start | Inspect properties and timeline origins | Standardize sample rate and export range |
| Platform variation | Current target-platform specification | Private upload and playback review | Save a platform derivative; keep the master unchanged |
| Measurement record | Tool, version, file, LUFS and dBTP required | Keep meter log or screenshot | Write pending until measured; never invent a value |

## Decision table: which layer fails first?

| Symptom | Check first | First change | If it still fails |
| --- | --- | --- | --- |
| Closed-lip sounds miss the mouth | DX start and lip interval | Align by frame and rerun lip sync | Shorten the line or use a front close-up |
| Profile lip sync breaks | Occlusion, turn and tool limit | Stop forcing the repair | Return to picture generation or redesign |
| TTS sounds robotic | Voice, punctuation and rate | Add pauses and emotional direction | Change voice or record a human |
| Music masks dialogue | MX level and ducking | Lower music by roughly 6–10dB and automate | Remove competing frequencies or change track |
| A scene cuts into silence | AMB continuity | Extend room tone and crossfade | Check mute regions and export range |
| Loudness passes but sound is hard | DX dynamics and overcompression | Restore natural dynamics | Do not replace listening with a meter |
| Dialogue exceeds its shot | Text, rate and reaction budget | Cut words or split the line | Change picture timing and return to the edit |
| Rights are unclear | Order and licence scope | Pause use and trace the source | Replace with a licensable asset |

## Complete worked example: S02 from line to stems

Input: S02 runs from 00:05 to 00:08. C01 enters carrying a box and says, "Dad, I'm moving tomorrow." Delivery is restrained at a normal rate, using the licensed `C01_voice_v01`.

Voice: schedule the CSV row, record or generate WAV 48kHz/24-bit, and measure the real file. If it cannot fit with a reaction, cut words or split delivery; do not accelerate it into unintelligibility. A possible working name is `S02_DX_C01_v02.wav`.

Lip sync: use S02 final as picture and process roughly 00:05:01–00:05:06. Review at 0.5× for b/p/m closures, mouth opening and the closed mouth at line end. A strong profile or occlusion is a picture fallback, not a failed lip file to hide in select.

Mix: approve DX solo; carry living-room tone from 00:04:15 to 00:15:00; add the box effect at its final visible landing; add music last with ducking. Mute native reference audio.

Output: `ep01_mix_v03.wav`, separate DX/AMB/FX/MX stems and `S02_lip_v01.mp4`. Fill actual LUFS, dBTP, meter and file version after measurement. All timecodes here illustrate the method and are not measured audio.

## Boundaries: sound cannot rescue bad picture design

- Lip tools do not reliably solve strong profiles, occlusion, fast turns or overlapping speakers; redesign those shots.
- -14 LUFS is a social-video starting point for this project, not a universal broadcast or cinema standard.
- Licensed ambience and effects still need sensible levels. More tracks do not equal more realism.
- TTS makes text editable, but a changed line requires new timing, lip sync, captions and music automation.
- Audio acceptance does not prove likeness, voice, music or platform-disclosure compliance.

## Rights and disclosure

- Voice cloning needs written consent with purpose, platforms and term; commercial use needs separate coverage.
- Do not imitate a celebrity or public figure's voice.
- Keep licence screenshots or orders for music and effects; reject bundles with unclear commercial rights.
- Label synthetic voice or avatar output as required by the target platform.

## Prerequisites

- Select/final picture and shot durations are frozen; the shared example places S02 at programme 00:05–00:08.
- The final dialogue sheet maps each line to shot, role, emotion, rate and available time; English main lines target 6–10 words and one sentence per shot where possible.
- Voice and lip tools are available and tested for profile, occlusion and turn limits; candidates include TTS, human recording and supported lip-sync routes.
- Working files use WAV 48kHz/24-bit, the timeline is 30fps and offsets are logged in frames or milliseconds; delivery audio is AAC 48kHz.
- Voice cloning has written consent, music and effects cover the target platforms, and AI disclosure requirements are recorded.

## Steps

1. Arrange final dialogue by shot ID, one sentence per row.
2. Record or generate DX and export WAV 48kHz/24-bit.
3. Place DX on the timeline and align by shot before adding music.
4. Choose a lip route and process each eligible shot; redesign profiles and occlusions.
5. Review lip sync at 0.5× and normal speed.
6. Lay continuous ambience for each location with crossfades.
7. Add synchronized effects for important visible actions.
8. Add music last and automate dialogue ducking.
9. Measure the complete mix against project loudness and peak targets; record actual values.
10. Check phone speaker and headphones, then export master and four stems.

## Copy-ready prompts / settings

**Voice direction sheet**

```text
Shot | Role | Exact line | Emotion | Rate | Available time
S03 | C02 father | Leave that radio alone. | Firm, restrained | Normal | 4 seconds within a 6-second shot
Rules: main line 6–10 English words where practical; one sentence per shot; no explanatory narration; preserve breath and reaction time. Do not change approved facts or wording without returning to the script.
```

**Lip-sync QC checklist for an assistant**

```text
Review each shot and return shot_id | issue | action.
1. Does every syllable have a plausible mouth shape, especially b/p/m closures?
2. Are opening amplitude and final mouth closure natural?
3. Is the identity unchanged from the approved reference?
4. Is there a strong profile, occlusion, fast turn or overlapping speaker? If yes, mark redesign rather than force repair.
5. Does the reviewed file use the current dialogue WAV and picture version?
Actions: keep / realign and rerender / change picture. Do not call a visual review an audio measurement.
```

## Checks

- Every line has shot ID, role, exact text, emotion, rate, measured WAV duration and lip status.
- At least 70% of dialogue is understood on a phone speaker with no clipping or obvious closure/line-end mismatch.
- Profile and occlusion failures have dispositions and do not enter final lip-sync selects.
- Each location has continuous ambience, visible actions have synchronized effects and native reference audio is not doubled.
- Music never masks dialogue; ducking works line by line and is rebuilt after text changes.
- The complete export has actual integrated LUFS, true peak, meter version and file version recorded against project targets.
- DX/AMB/FX/MX stems share a start, use 48kHz working audio and map clearly to the master.
- Voice, music and likeness rights are complete and AI disclosure is arranged.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Lip sync is offset | Start time, long line or profile | Align by frame and shorten the line | Use a front shot or return to picture |
| Profile mouth breaks | Occlusion, turn or tool limitation | Stop forcing the repair | Redesign or regenerate the shot |
| Voice sounds robotic | TTS emotion and pauses are wrong | Change punctuation, voice or rate | Record a human |
| Music masks speech | MX too loud or ducking failed | Lower music by 6–10dB and automate | Remove competing frequencies or change track |
| Scene changes fall silent | AMB track breaks | Extend room tone and crossfade | Check mute regions and export range |
| Peak or loudness is outside target | Master gain or dynamics are wrong | Rebalance dynamics before overall gain | Limit peaks and remeasure the full file |
| Numbers pass but sound is wrong | Voice is overcompressed | Restore natural dynamics | Use listening acceptance, not numbers alone |
| Rights warning appears | Voice, music or effect source is unclear | Pause use and trace rights | Replace with a licensable asset |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| TTS | ¥10–50 per episode | Depends on characters, subscription and retakes |
| Lip processing | ¥20–80 per episode | Depends on seconds and takes |
| Music and effects | ¥0–50 | Licensed assets |
| Mixing | 1–2 hours | Planning time in Jianying or DaVinci |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [English audio task record](../../assets/templates/en/audio-record.md) Dialogue CSV, track layout, lip QC, loudness measurements, rights and acceptance
- [English full QC checklist](../../assets/templates/en/qc-checklist.md) Audio, lip, subtitle and export checks

## Next

With approved stems and measured mix, go to [/drama/edit/](../zh/edit.md) and assemble by Shot List. Do not start with effects.

**相关阅读**

- [Shots →](../zh/shots.md)
- [Edit →](../zh/edit.md)
- [Short-form hub →](../../short/en/index.md)
- [Tools →](../../tools/en/index.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [ElevenLabs](https://elevenlabs.io/docs)
- [Kling API reference](https://help.aliyun.com/zh/model-studio/kling-video-generation-api-reference/)
