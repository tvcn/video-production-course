---
related: [ai.short-15s.en, ai.short-beauty-product.en, ai.short-food-menu.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Product ad: preserve the bottle, label and material"
summary: "Release criterion: viewers must still recognize the same product. Build a verifiable product reference first; if generated package lettering fails, composite approved artwork onto a clean plate instead of hiding corrupt text with subtitles."
lang: en
slug: "short-product"
section: "short"
type: "ai"
level: "intermediate"
deep_minutes: 40
diagram: "../../assets/diagrams/product.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/short/product/"
legacy_path: "/en/short/product/"
translation_key: "ai.short-product"
hero_eyebrow: "Short-form / Task guide"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"15-second 9:16 video, product reference pack, clean package-artwork plates, reference-versus-final comparison strip and rights/claims check.","Time":"2–5 hours","Cost":"¥20–150 (planning range)","Level":"Intermediate","Not for":"Do not generate a real branded bottle for commercial use without the owner's permission. Use your own product or a properly licensed fictional one."}
meta: ["Task guide","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: pass product identity before polishing the look

A product shot is complete only when five things can be checked: bottle outline, label area, logo direction, material response and color. If the product drifts, return to the references or switch to live action; do not proceed to lettering because the shot looks premium.

Package text and selling-point captions are separate layers. Package text must come from artwork you are entitled to use and move with the product surface. The selling-point caption states one verified fact. An error in one layer cannot be concealed by the other.

The DEMO 500 example below is a fictional workflow demonstration, not a tested product, customer result, conversion claim or model success rate. Time and cost figures are planning ranges, not measured bills.

## Production chain: turn references into an approvable final cut

Solid arrows show the normal route; dashed arrows show failure returns. Only a product that passes identity QC may receive package lettering. Then compare actual frames from the final export with the matching references.

| Node | Keep as evidence | Pass to the next node |
| --- | --- | --- |
| References and truth | REF-P1/P2/P3/P4 plus the truth table | Composition, bottle and text-area constraints |
| Candidate shots | A/B/C takes per shot and a selection reason | A clean plate or a live-action replacement |
| Package artwork | Approved master, version and tracking/corner-pin record | Lettering that moves with the product plane |
| Acceptance frames | Frames recaptured at 01.5s, 06.0s and 12.0s | Comparison strip and release decision |

![Product advertising workflow: references and a truth table feed keyframes and three-shot candidates. After identity passes, approved package artwork is added to a clean plate, the claim is checked and the video is exported. Identity failures return to references or live action.](../../assets/diagrams/product.en.svg)

— Core product-ad workflow (illustration, not measured output): product identity is a hard gate before compositing and release. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Prerequisite release table

| Condition | Ready means | If missing |
| --- | --- | --- |
| Product references | Front, side and label show the same packaging version without beauty filters | Reshoot; do not generate yet |
| Product truth | Capacity, material, logo and label position have original sources | Confirm with the brand or rights holder |
| Selling point | One sentence supported by the label or approved documentation | Delete every unsupported statement |
| Usage rights | Portrait, location, music and brand assets are separately traceable | Replace assets or stop commercial use |
| Post-production | You can mask, track or corner-pin and inspect frame by frame | Use a locked-off live-action shot; do not force the composite |
| Time and budget box | Retries and a live-action fallback are included | Reduce shot count, not identity QC |

## Fixed IDs for reference and final-frame comparisons

A reference states what the product is; it does not merely say 'looks similar'. Final frames must be recaptured from the exported file, labeled with their timestamp and compositing state. Never substitute a generation preview.

Use names such as REF-P1\_front\_v01, REF-P2\_side\_v01, REF-P3\_label\_v01 and REF-P4\_use\_v01. Name final frames FINAL\_t01-5\_precomp, FINAL\_t06-0\_postcomp and FINAL\_t12-0\_postcomp.

| ID | Object | Check | If it fails |
| --- | --- | --- | --- |
| REF-P1 | Front reference | Width/height, shoulder and top edge of label | Reshoot or rebuild the keyframe |
| REF-P2 | Side reference | Waist, thickness and cap proportions | Reduce motion or change angle |
| REF-P3 | Label detail | Text area, logo direction and required fields | Recomposite from approved artwork |
| REF-P4 | Use/hand reference | Grip, environment color and action | Split the action or use live action |
| FINAL-t01.5 | Final frame at 1.5s | Identity and selling point in the opening | Return to S01 |
| FINAL-t06.0 | Final frame at 6.0s | Hand, label and material highlight | Return to S02 or replace with live action |
| FINAL-t12.0 | Final frame at 12.0s | Package text, caption and brand color | Fix lettering or re-export |

## Three-shot plan: 15 seconds carries one selling point

| Shot / planned time | Picture and action | Product constraint | Post task |
| --- | --- | --- | --- |
| S01, 0–3s | Macro establishing shot; locked camera with a slow push-in | Label faces camera; bottle remains whole and identifiable in frame one | Check identity; add approved package text if needed |
| S02, 3–9s | A hand lifts the bottle and holds it forward; split the action | No pouring or smearing; hand does not cover text; label stays visible | Track the text plane; repair hands; add action sound |
| S03, 9–15s | Product holds against a background with a selling-point caption | No packaging or angle change; reserve the lower caption safe area | Add one selling point and CTA; recapture QC frames |

## Material and lighting: show evidence, not adjectives

Capture one material test before generating video. Keep key-light direction, softness and background luminance consistent. Change the camera position between shots, not the lighting design.

For AI-generated glass and metal, inspect temporal continuity: highlights must not slide without cause and liquid volume must not jump.

| Material | Key / fill light | Visible response | Misread and correction |
| --- | --- | --- | --- |
| Clear glass | Large softbox at front-side plus low side-back light | Bright edges, continuous liquid refraction and a readable label | Milky: reduce backlight/add a black flag. Plastic-like: restore refraction detail |
| Frosted aluminum or plastic | Softbox at 45 degrees plus a weak rim light | Fine diffuse reflection and even grain or haze | Plastic shine: lower light. Gray color: correct white balance |
| Polished metal | Large soft light plus a controllable strip reflection | Stable reflection direction without jumping highlights | Erratic stripes: lock the lights and avoid simulated rotation |
| Translucent liquid | Side-back light against a dark background | Continuous liquid level, bubbles and bottle-base thickness | Clipping through the bottle: use live action; do not add fake bubbles |

## Complete worked example: fictional 500 mL frosted aluminum bottle

Assume you own all assets for fictional DEMO 500: a frosted aluminum bottle with a cylindrical waist, light-gray label and logo at the upper left. Its only verified selling point is '500 mL'. It is not a tested sample or a real brand. Replace every value with approved project material.

Plan S01 with REF-P1 and REF-P3 to establish the label; S02 with REF-P4 for lift-and-hold; S03 returns to a frontal hold. Generate clean plates without package lettering, then composite LBL-MASTER. If S02 cannot be tracked, keep generated S01/S03 and shoot S02 live under the same light.

| Step | Worked value | Pass criterion |
| --- | --- | --- |
| Reference pack | REF-P1 front, REF-P2 left side, REF-P3 label, REF-P4 hand-held | Same packaging version; label detail is legible |
| Product truth | Cylindrical waist; frosted aluminum; light gray #D8D8D8; logo upper left; 500 mL | Every value points to a reference or packaging file |
| S01 prompt | Locked horizontal macro, label about one-third of frame, key at front-left 45 degrees, 3s | Stable shape; identifiable first frame; no corrupt text area |
| S02 prompt | Hand enters from center, lifts and holds forward, 6s, no pouring | Correct fingers; label unobstructed; no clipping |
| S03 prompt | Frontal hold, lower 15% reserved for captions, 6s | Same identity as S01; no sudden zoom |
| Package artwork | Corner-pin LBL-MASTER over the clean text area; inspect frame by frame | Surface-aligned edges; matched exposure/blur; required text uncut |
| Selling-point caption | '500 mL, clearly marked' plus 'Refer to the package label' | Capacity only; consistent with approved packaging |
| Acceptance frames | Recapture 01.5/06.0/12.0s beside REF-P1/P3 | All three are labeled, concluded and revision-logged |

**Worked S01 prompt (clean plate)**

```text
Fictional DEMO 500 frosted aluminum bottle, cylindrical waist, light-gray label, blank logo area at upper left and blank package-text area in the center. Use REF-P1 front and REF-P3 label detail. Locked horizontal macro, label about one-third of frame, large soft key at front-left 45 degrees, weak side-back rim, plain gray surface. 3 seconds, 9:16. Slow push-in only; do not rotate the package. Negative: no readable text, distorted logo, warped bottle, mirrored label, jumping highlights, liquid or extra products.
```

**Worked S02 prompt (clean plate)**

```text
Same DEMO 500 frosted aluminum bottle and the same front-left soft light. Use REF-P4 for the hand. Hand enters from center, lifts the bottle and holds it forward without rotation or pouring; label stays toward camera. 6 seconds, 9:16. Negative: no extra or fused fingers, hand through bottle, covered text, extra hand, deformed packaging, corrupt lettering or camera roll.
```

**Worked S03 prompt (closing clean plate)**

```text
Same DEMO 500 frosted aluminum bottle, frontal locked camera, placed in the lower middle against a light-gray background. Reserve the lower 15 percent as a blank caption area. 6 seconds, 9:16. Product remains still; no packaging change or zoom. Approved capacity captions and package artwork will be added in post. Negative: no text, extra products, shape changes or color drift.
```

## Package lettering: separate the approved master from captions

1. Generate or shoot a clean plate without package lettering; pass bottle shape and text-area identity QC first.
2. Import LBL-MASTER only if you may use it; record filename, version and permission source. Stop if any item is missing.
3. For a locked frontal label, corner-pin the artwork. For motion on one plane, track that plane and add correction keyframes; inspect each segment for drift.
4. Match exposure, white balance, motion blur and fine grain. Required package text must remain legible and uncropped.
5. Add the single selling point on a separate caption track. Never use a caption as package text or to conceal generated gibberish.
6. Recapture 01.5/06.0/12.0s from the final export and inspect composite edges on the frames immediately before and after each caption appears.

| Situation | Do | Do not |
| --- | --- | --- |
| Locked camera, frontal label | Corner-pin plus a masked edge | Scale one rectangle and publish |
| Moving camera, coplanar label | Plane tracking plus correction keyframes | Track the whole frame or a curved bottle surface |
| Hand or object covers text | Split the composite by segment or cut the obstructed shot | Place package text in front of fingers |
| Persistent tracking drift | Regenerate a locked clean plate or use live action | Hide a segment failure with one still frame |
| Required legal text | Preserve clear wording and verify the approved layout | Delete mandatory information for aesthetics |

## Decision table: repair the correct layer first

| Observed problem | First question | First repair | Escalate or stop when |
| --- | --- | --- | --- |
| Bottle shape or proportion drifts | Insufficient references or excessive motion? | Add side references, lock camera, reduce motion | Two rounds of three takes per shot still fail: use live action |
| Only package text is corrupt | Is the product plane stable? | Clean plate plus approved artwork | Text area is also warped: regenerate or shoot live |
| Logo is mirrored or misplaced | Does this change product identity? | Rebuild keyframe or text area | Whole bottle is mirrored: captions cannot repair it |
| Hand fails | Does it cover text or bottle? | Split lift/hold or replace the hand with live action | Obstruction changes the product read: replace S02 |
| Material looks like plastic | Lighting or inaccurate material description? | Change the lighting test before the prompt | Physical behavior remains implausible: use live action |
| Highlights blow out the label | Light ratio or background too bright? | Reduce backlight; add flag or dark background | Glass interior is distorted: change shot |
| Composite floats or drifts | Wrong tracking plane? | Reselect the label plane and add keyframes | Drift persists: lock the camera or shoot live |
| Rights or claim lacks a source | Can evidence be supplied? | Pause release and verify rights/claim | Evidence cannot be supplied: remove asset or claim |

## Boundaries and stop conditions

- Make one product, one selling point and 15 seconds. Do not combine product lines or three claims in one video.
- Never invent before/after results, ingredients, capacity, sales, discounts or test findings. Replace the example's 500 mL with an approved value.
- Do not present synthesis as live action or as a customer testimonial. Label AI-generated or synthetic material as the publishing platform requires.
- Rights are asset-specific: packaging, location, people, music and fonts each need confirmation; one 'commercial license' does not automatically cover all of them.
- Material, lighting and framing advice is a production method, not product testing. Any 'no color shift' claim requires comparison with an approved physical sample or color target.
- After two rounds, with three candidates for each of three shots per round, stop retrying if identity remains unstable. Use locked-off live action or narrow the shot task.
- The diagram and budget are reusable planning aids, not measured results from this page.

## Prerequisites

- 2–4 references from the same product and packaging batch: front, side, label detail and use scene, with consistent lighting, color and packaging version.
- A product truth table with traceable sources for shape, proportions, label position, logo direction, material, brand color, capacity and package wording.
- One verifiable selling point. Do not state capacity, ingredients, results or price without an approved source.
- One video model (H3, Seedance or Kling) and an editor that supports tracking or corner-pin compositing, such as CapCut/Jianying or DaVinci Resolve.
- Proof of brand ownership or permission and licenses for every third-party asset; review platform terms before commercial publication.
- Five folders: references, product truth, clean plates, package artwork and final QC.

## Steps

1. Create folders for references, product truth, clean plates, package artwork and acceptance evidence.
2. Collect front, side, label and use references from the same packaging version; name every file.
3. Complete the product truth table and keep one supported selling point; delete the rest.
4. Plan macro, lift-and-hold and closing-hold shots; make the product identifiable in frame one.
5. Run a material test, then lock key-light direction and background luminance.
6. Build the S01 keyframe; generate A/B/C candidates and select by bottle shape and text area.
7. Make S02 lift-and-hold only; reserve caption space in S03; generate three candidates for each.
8. For identity failures, return to references or reduce motion. Only text failures on a stable plane may move to clean-plate compositing.
9. Import approved package artwork and apply a static corner-pin or dynamic plane track.
10. Add the single selling-point caption; verify it covers neither text nor product and fits the runtime.
11. Export, recapture three timed frames and build a reference-versus-final comparison strip.
12. Complete rights, AI disclosure, claim-source and failure records. Do not publish if any gate fails.

## Copy-ready prompts / settings

**Reusable product macro prompt**

```text
Product: ____ (shape/material/color/label position).
References: front view plus label detail.
Camera: macro, 50mm look, slow push-in, locked horizontal frame.
Light: large softbox plus side-back light; label remains readable.
Background: ____ (plain color/surface/water droplets), low saturation.
Duration: 3 seconds, 9:16.
Negative: no warped label, corrupt lettering, distorted bottle, mirrored logo, extra fingers, liquid clipping or wrong brand.
```

**Reusable hand-use prompt**

```text
Same product and lighting. Medium hand shot. Perform only &#x27;lift and hold forward&#x27;.
Hand: clean and natural; no bright nail color.
Light: same soft key; label remains readable.
Duration: 5 seconds, 9:16.
Negative: no extra fingers, fused fingers, hand through bottle, flipped label, overflow or covered text.
```

**Package-text inspection prompt**

```text
Compare the reference with a final video frame. Check observable facts only, not whether it looks &#x27;premium&#x27;.
Report: bottle outline, shoulder ratio, cap, label position, logo direction, material highlight, brand color and hand.
For each item write match / mismatch / unclear plus visible evidence.
If package text is wrong, first decide whether the product plane is stable. If not, return to a clean plate; never hide the failure with captions.
```

## Checks

- 15 seconds ±1 second, 9:16, no black bars; product is identifiable in the first frame.
- Bottle outline, shoulder and cap proportions match the same-version reference.
- Label is correctly positioned and not mirrored; package text comes from approved artwork and moves with the surface.
- Logo direction and position are correct; brand color is checked against approved material.
- No extra fingers, hand/bottle clipping or covered text; liquid and highlights remain temporally continuous.
- Material response matches the lighting test; the label survives highlights and reflections.
- One selling point appears within three seconds and agrees across captions, voice and package information.
- Final frames at 01.5/06.0/12.0s have been compared side by side with references.
- Rights, AI disclosure and font/music licenses are complete; no false comparison or invented data.
- The product-ad record contains candidates, failures, revisions, budget and a release decision.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Corrupt label lettering | Model was asked to generate small package text | Clean plate plus approved artwork | If the text area is warped, regenerate or shoot live |
| Bottle becomes thinner or square | Insufficient side reference or excessive rotation | Add a side reference and lock the camera | After two failed rounds, use live action |
| Mirrored logo | Unclear reference orientation or generated flip | Rebuild keyframe and text area | A mirrored bottle cannot be fixed with captions |
| Plastic-looking material | Flat lighting or vague material description | Run soft-key/backlight tests first | If still implausible, use live action |
| Extra fingers or hand through bottle | Action is too complex for one take | Split into lift and hold; replace hand with live action | If the hand covers text, replace S02 |
| Highlights erase the label | Backlight too strong or background too bright | Reduce backlight and darken background | If glass interior distorts, change shot |
| Floating or drifting composite | Wrong tracking plane or occlusion | Reselect plane and add correction keyframes | Persistent drift requires a locked plate or live action |
| Selling point conflicts with packaging | Caption was not verified | Check package or approved source word by word | No evidence: remove the selling point |
| Broken rights chain | Only the model license was checked | Clear packaging, portrait and font rights separately | If evidence cannot be supplied, stop commercial use |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Product references | ¥0–20 | Owned or self-shot; planning example |
| Video, 3 shots × 3 takes | ¥20–100 | H3/Seedance; use current account pricing |
| Compositing/stabilization | ¥0–30 | CapCut/DaVinci; planning example |
| Total | ¥20–150 | 2–5 hours; not a measured bill |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [Product-ad production record](../../assets/templates/en/product-record.md) Reference IDs, product truth, artwork, candidates and acceptance
- [QC checklist](../../assets/templates/en/qc-checklist.md) Label, hand, identity and rights checks

## Next

After a product cut is approved, use [/en/drama/edit/](../../drama/en/edit.md) to assemble and QC the sequence, or [/en/short/talking-head/](talking-head.md) to add a spoken explanation.

**相关阅读**

- [First 15 seconds →](15s.md)
- [Talking head →](talking-head.md)
- [Model matrix →](../../models/en/index.md)
- [Export and QC →](../../deliver/en/export.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Seedream 5.5 documentation](https://console.volcengine.com/ark/region:cn-beijing/docs/image-generation-tutorial)
- [MiniMax H3](https://www.minimax.io/news/minimax-h3-open-source)
