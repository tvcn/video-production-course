---
related: [ai.drama-audio.en, ai.drama-continuity-check.en, ai.drama-edit.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Build a character reference pack that survives sixteen shots"
summary: "Generating many faces is easy. Making the last face resemble the first is the job. Replace a vague description with visible anchors, a master reference and a repeatable consistency test."
lang: en
slug: "drama-character"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 39
diagram: "../../assets/diagrams/character.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/character/"
legacy_path: "/en/drama/character/"
translation_key: "ai.drama-character"
hero_eyebrow: "Drama / Task page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"Per character: 6–10 selected references, one versioned character card, a 3×3 consistency test and a rights record.","Time":"2–4 hours","Cost":"¥0–80 planning allowance","Level":"Beginner; patience required","Not for":"Using a celebrity or an unauthorised real person's likeness for commercial work. This workflow does not provide that method."}
meta: ["Task page","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: lock identity before producing shots

The gate is not whether a reference looks attractive. Using one card and one master reference, the same person must remain recognisable across front, three-quarter and side views under three light setups. At least 7 of 9 test cells must pass, and the four key views cannot be missing.

The pack is an input to shot generation. Selected IDs go into the storyboard's refs, and the card version is cited in every generation log. If identity or rights fail, stop and repair the asset rather than scaling the failure to sixteen shots.

## Task map: how anchors reach the shots

The card defines fixed anchors, the master image sets the visual baseline, the 3×3 grid exposes drift, and the selected pack binds to shot refs. This is an editorial workflow, not model output or a benchmark.

![Flow from a character card through a front master reference and a three-angle by three-light test to a selected reference pack, shot references and drift review.](../../assets/diagrams/character.en.svg)

— Character card → master reference → 3×3 test → 6–10 selected references → shot refs → drift review. A failed identity gate returns to the test instead of triggering blind batch generation. The diagram is an original workflow illustration, not a measured model comparison. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Write anchors a reviewer can actually check

Separate face shape, brow, eyes, nose, lips, hair part, costume, accessories and light direction. Do not write cool presence or ordinary. Write narrow face, straight brows, black center-parted hair, grey turtleneck, small silver ring on the left ear and soft window light from camera right.

| Reference slot | Purpose | Requirement |
| --- | --- | --- |
| Front | Master identity baseline | Eye-level, neutral expression, no occlusion |
| Three-quarter | Conversation and transitions | Same light; one ear visible |
| Side | Profile and silhouette | Nose, jaw and ear clearly readable |
| Full body | Costume and proportions | Head to feet, no crop |
| Expression A | Restrained anger or surprise | Same makeup; mouth not excessively open |
| Expression B | Smile or tears | Preserve all identity anchors |
| Outfit B | Optional story change | Same world and light logic |
| Location plate | Set continuity | Same room from another angle |

## Choose an image route by constraint

| Condition | Starting option | Backup | Avoid |
| --- | --- | --- | --- |
| Cloud and speed | Seedream-class or Jimeng image workflow | Nano Banana Pro-class editing workflow | Forcing a small local model into a high-resolution final |
| Local 8GB | SDXL with a character LoRA | Quantized compatible image model | Full-precision large FLUX workflow |
| Local 16GB | Quantized FLUX.1 workflow | SDXL | A large full-precision model that does not fit |
| Text or multi-image editing | Nano Banana Pro-class workflow | Seedream-class workflow | A long-text SDXL prompt as a substitute |
| Repeatable character | Reference images + versioned card | Trained LoRA with fixed settings | A single beauty prompt |

## Consistency test: three angles × three light setups

Hold the master reference, card version, reference weight and seed where supported constant; change only angle or light. Compare nine cells for hair part, earring side, jaw, eye spacing, apparent age and collar. A human reviewer records pass/fail and the changed anchor; a model self-score is not acceptance.

If fewer than 7/9 pass, or a fixed accessory moves sides, change one variable and repeat. After two failed rounds, change the master or image route instead of generating all sixteen shots. All cells below are pending review, not claimed test results.

- Each cell records filename, verdict, drifting anchor and retest round; never write only looks similar.
- Failed cells stay in 02\_tests. If a cell supplies the only side or costume view, retest it before selection.
- The pack needs at least 7/9 passes plus front master, left three-quarter, right side and full-body references.

| Angle / light | Window from right | Overhead | Backlight |
| --- | --- | --- | --- |
| Front | C01_F01: check part and earring; pending | C01_T01: check eye spacing and nose; pending | C01_B01: check face shape and age; pending |
| Left three-quarter | C01_F02: check jaw and collar; pending | C01_T02: check ear and nose; pending | C01_B02: check silhouette and makeup; pending |
| Right side | C01_F03: check nose and lips; pending | C01_T03: check cheekbone and earring; pending | C01_B03: check hairline and jaw; pending |
| Decision rule | No fixed anchor may move | Identity stays stable as light changes | Any identity-anchor change fails the cell |

## Drift review: identify the changed anchor

| Anchor | Master baseline | Observed example | Action |
| --- | --- | --- | --- |
| Hair part | Center part; loose strand before left ear | Example: changed to side part | Remove conflicting refs and retest front |
| Earring | Small silver ring on left ear | Example: right ear or missing | Identity failure; do not select |
| Age and skin | About 30; natural texture | Example: heavy smoothing or older appearance | Reduce beauty terms; retest a front close-up |
| Collar | Grey knitted turtleneck | Example: round neck or bright colour | Fix material, colour and neckline; add full body |
| Face and eye spacing | Narrow face; normal spacing | Example: wider face or closer eyes | Change reference weight or route; do not paint new features |

## Decision table: what to change first

| Observation | First change | Pass condition | Stop or fallback |
| --- | --- | --- | --- |
| Only backlight fails | Keep the window-light master | At least 2/3 backlight cells pass on retest | After two rounds, remove backlit shots |
| Every angle looks like another person | Remove card/master conflicts | Single-variable retest of all nine cells | Replace the master or route |
| Front passes, profile fails | Add same-side three-quarter/profile | Profile identity anchors pass | Avoid profile shots if the reference cannot be repaired |
| Face is stable, costume changes | Add costume B and full body | Same costume is repeatable | Reduce costume changes |
| Different models disagree | Use the route that passed the grid | Three repeat outputs preserve the master | Save old parameters before switching |
| Rights source is unclear | Remove the asset | Source and use are traceable | No written rights, no commercial pack |

## Complete worked example: C01 reference pack

Input: C01 is a fictional 30-year-old daughter with a narrow face, straight brows, normal eye spacing, straight nose, thin lips and black center-parted shoulder-length hair. A loose strand sits before her left ear; she wears a small silver ring on that ear, a grey knitted turtleneck and a slim build. Her baseline is restrained. She appears in S02/S04/S05/S07/S10/S12/S14.

Method: create C01\_front\_v01, freeze the card, then test front, left three-quarter and right side under window, overhead and backlight. Log each failed anchor and change one variable at a time. Select eight reproducible references and bind their actual filenames in the storyboard.

Planned filenames: `C01_front_v03`, `C01_3qL_v02`, `C01_sideR_v02`, `C01_full_v01`, `C01_angry_v02`, `C01_sad_v01`, `C01_outfitB_v01`, `C01_box_v01`; card `C01_card_v03`. These are naming examples, not generated files.

Acceptance: at least 7/9 cells pass; front, three-quarter, side and full body exist; the left earring and grey collar never move; every bound storyboard ref resolves to a selected file. Do not enter a pass until a human has reviewed the actual images.

## Boundaries: what a reference pack cannot guarantee

- References improve consistency but do not guarantee every model, angle, occlusion or fast turn. Test those conditions separately.
- A fixed seed is not an identity lock. Model version, reference weight or prompt changes require another 3×3 test.
- Six to ten images is a first-episode working recommendation, not a universal model limit. Add one card per character and approve in batches.
- Do not face-swap structural identity errors. Regenerate or change the storyboard.
- Rights, public-figure resemblance and platform AI disclosure remain release checks; a passed visual test is not a commercial licence.

## Rights and likeness floor

- For a real-person reference, retain written consent specifying use, platforms and term; commercial use needs separate coverage.
- Do not prompt for a celebrity-like face or perform face replacement.
- Generated faces can resemble real people; use reverse-image search and human review before release.
- Use owned or licensed costume and brand elements; do not generate real logos for a commercial film.
- Keep model, date, prompt version and reference source with every selected file.

## Prerequisites

- The storyboard identifies each character's appearances; the teaching example uses C01 in S02/S04/S05/S07/S10/S12/S14 and C02 in S03/S06/S08/S09/S11/S13/S15.
- Age, face shape, hair, costume, role and emotional baseline are written as visible facts; author decision required is better than a vague adjective.
- An image tool and export workspace are available; commercial terms and export rights have been checked.
- Real-person references have written consent; voice, music, brand and likeness assets have separate rights records. Generated faces must also avoid public figures.
- Naming follows `C01_angle_expression_outfit_v01` , with 01\_refs, 02\_tests, 03\_select and 04\_records folders.

## Steps

1. Write one ten-anchor card for each character.
2. Create a neutral front master with clean background and natural skin texture.
3. Derive three-quarter, side and full-body references under the same light.
4. Add two expressions and at most one alternate outfit.
5. Run and review the 3×3 consistency grid.
6. Keep failed images in tests and select only 6–10 approved references per role.
7. Name every file by character, angle, expression, outfit and version.
8. Write the selected IDs back into storyboard refs.
9. Test one close, medium and full shot before batch generation.
10. Archive the pack, card, rights evidence and failure log.

## Copy-ready prompts / settings

**Front master reference prompt**

```text
Single fictional person, front-facing at eye level, neutral expression, clean grey background, no occlusion.
Age/role: ____
Face shape: ____; brows: ____; eyes and spacing: ____
Nose: ____; lips: ____
Hair, part and loose strands: ____
Costume, material and neckline: ____
Accessories and exact left/right position: ____
Light: soft window light from camera right; natural skin texture; no beauty retouching.
Frame: head and shoulders with 10% headroom; do not crop the chin.
Negative: celebrity likeness, face replacement, additional people, text, brand logos.
```

**Consistency grid brief**

```text
Using the same approved master reference and character card, create a labeled 3×3 comparison: front, left three-quarter and right side; each under window light, overhead light and backlight. Keep face shape, hair part, eye spacing, earring side, costume neckline and apparent age fixed. Change one variable per cell. Do not claim a pass; a human reviewer will compare every cell with the master.
```

## Checks

- Each character has 6–10 selected references covering front, three-quarter, side, full body, expression and costume.
- Every 3×3 cell has a file, human verdict and drifting anchor; at least 7/9 pass.
- Front master, left three-quarter, right side and full body all pass.
- Names include character, angle, expression, outfit and version; storyboard refs have no dead links.
- Generation logs include card version, model, date, prompt, references and parameters.
- The example's left earring and grey collar remain correctly placed in close and side views.
- Real references have written consent; generated faces avoid public figures; logos and costume rights are checked.
- Failed test images remain in 02\_tests and do not enter 03\_select.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Every shot has a different face | Master was not fixed or descriptions conflict | Restore one card and master | Retest all three angles |
| Hair part or earring changes side | References contradict one another | Use C01_front_v03 as baseline | Remove conflicts and retest the same side |
| Costume changes between shots | Costume was described as dark clothing | State colour, material and neckline | Add full-body and alternate-outfit refs |
| Apparent age drifts | Age anchor missing or beauty terms too strong | State apparent age and natural texture | Reduce smoothing and retest front close-up |
| Hands or ears break | References are cropped or occluded | Add full-body, side and hand references | Avoid the close-up if it still fails |
| Outputs drift as generation continues | Reference weight or model version changed | Restore approved parameters | Use only the selected 6–10 references |
| Character resembles a public figure | Prompt or reference points to a real star | Remove the reference and likeness direction | Use an original design and human review |
| Rights record does not match file | Downloads were renamed or sources lost | Recover provenance by file | Remove untraceable assets from commercial use |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Cloud reference images | ¥0–50 | Planning allowance for 20–40 images including rejects |
| Local image work | Electricity | Budget 1–2 hours; actual machine use varies |
| Reference pack | 2–4 hours | Upfront identity work reduces downstream rework |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [English character task record](../../assets/templates/en/character-record.md) Ten anchors, 3×3 grid, drift review, selection, rights and acceptance
- [English character bible](../../assets/templates/en/character-bible.md) Compact anchor and reference-slot worksheet

## Next

After both character packs pass, go to [/drama/shots/](../zh/shots.md), choose routes by shot type and begin with 480p drafts.

**相关阅读**

- [Storyboard →](../zh/storyboard.md)
- [Shots →](../zh/shots.md)
- [Audio →](../zh/audio.md)
- [Drama hub →](index.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Seedream image documentation](https://console.volcengine.com/ark/region:cn-beijing/docs/image-generation-tutorial)
- [Google image model documentation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/gemini-3-pro-image)
