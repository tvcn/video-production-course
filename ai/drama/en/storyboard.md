---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-continuity-check.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Build a 16-row storyboard that generation and edit can share"
summary: "A storyboard is not a beautiful drawing. It is the execution contract between an approved script and sixteen trackable shots: fifteen fields, one timeline and no guessing at the moment of generation."
lang: en
slug: "drama-storyboard"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 40
diagram: "../../assets/diagrams/storyboard.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/storyboard/"
legacy_path: "/en/drama/storyboard/"
translation_key: "ai.drama-storyboard"
hero_eyebrow: "Drama / Task page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"storyboard-record v1: fifteen field definitions, sixteen planned rows, reference register, routing decisions, risks and state history.","Time":"1–2 hours","Cost":"¥0 during planning","Level":"Beginner","Not for":"The script is not accepted, you intend to rewrite the plot while generating, or you cannot supply character and location references. Return to script or character work first."}
meta: ["Task page","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: fifteen fields are the contract

Use exactly `shot_id, scene, start, duration, shot_size, subject, action, dialogue, camera, light, model, refs, status, take, notes`. There is no separate end or aspect column: end is start plus duration, and 9:16 is a project-level constraint.

A completed row is executable, not merely filled in. The model is a candidate with a reason, each reference resolves to a file, each risk has a fallback and each status reflects reality. "The Radio Light" below is a planning example: all rows remain todo/T00, so it does not pretend anything has been generated or tested.

![Flowchart showing fifteen storyboard fields grouped as content, craft, routing and tracking, driving sixteen planned rows and allowing only accepted select or final rows into editing.](../../assets/diagrams/storyboard.en.svg)

— The script supplies facts and timing. Fifteen fields bind content, coverage, candidate model, real references and tracking to each row. Takes are retained and failures classified; only accepted select/final rows enter the edit. Shot allocation is not a generation success rate. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Start gate: script, references and format are all required

| Gate | Passing evidence | If it fails | Responsibility boundary |
| --- | --- | --- | --- |
| Frozen script | Version, sixteen rows and fact table are registered | Revise upstream; do not invent plot during generation | Storyboarding changes coverage, not story facts |
| Character references | Each C01/C02 ID resolves to actual files | Build the character pack or reduce the shot promise | Text does not replace identity references |
| Set and prop references | SET01, P01 and P02 files exist | Add them or switch to a post-production/live-action plan | An ID in a table is not an asset |
| Model access | The account accepts the planned model and refs | Choose an available candidate or local route | A candidate is not a guarantee |
| Vertical composition | Subject, eyeline and caption areas are checked | Change shot size or camera position | Automatic reframing is not promised |
| State rules | Everyone uses the same five states and take names | Agree naming and versions first | Do not import every generated file into the edit |

## The fifteen fields: definition, entry rule and hard constraint

| Field | Meaning | Example or recommendation | Hard constraint |
| --- | --- | --- | --- |
| shot_id | Unique shot ID | S01–S16 | Continuous, unique, no gaps |
| scene | Registered location ID | SET01_LIVING | Must match the reference register |
| start | Programme start | 00:05 | MM:SS; equals the previous row's end |
| duration | Seconds used in the cut | 3, 5 or 6 | 3–6s here; sixteen rows total 90s |
| shot_size | Framing | Wide, full, medium, close, insert | Choose by information, not cinematic cliché |
| subject | Who or what appears | C01, C02, P01 or a registered combination | No undefined character or prop |
| action | One visible main action | Father covers the indicator | One main action per row |
| dialogue | Exact line or None | Leave that radio alone. | Matches the script; never improvise |
| camera | Position and movement | Locked-off, slow push-in, over-shoulder | Executable by the chosen route |
| light | Source, direction and quality | Soft window light from camera left | Observable conditions, not premium mood |
| model | Candidate generation route | Image-to-video candidate | Check account access before execution |
| refs | Reference file IDs | C01_front;SET01_wide | At most three; files must exist |
| status | Actual production state | todo/draft/select/final/fail | Never mark planned work as generated |
| take | Candidate version | T00 planned; T01 first output | Never overwrite; failed takes keep IDs |
| notes | Constraint, risk and fallback | Hide the hand or cut to a prop insert | Every known risk has a next action |

## Decision table: route by shot problem, not leaderboard

| Shot condition | Preferred route | References | Acceptance and fallback |
| --- | --- | --- | --- |
| Front face, emotion and speech | Available image-to-video candidate | Front character + location | Check identity first; change reference or shoot if it fails |
| Profile, walking or simple occlusion | Image-to-video candidate or live action | Side character + location | Check face, costume and gait; shorten action on failure |
| Prop or light change without a person | Prop-led image-to-video candidate | Prop + location | Check shape and light continuity; composite if needed |
| Drawer, passing an object, intricate fingers | Live action or occluded design first | Prop reference for layout only | One action at a time; replace with inserts on failure |
| Accurate writing or brand label | Live action or post typography | Clean plate without writing | Proof character by character; do not rely on generated text |
| Long take or continuous turn | Split into two or three matching shots | Start/end frames + character | Check eyeline and light; continuous generation is not promised |
| Too many refs for the account | Keep core refs or change route | Character, then prop, then location | Log what was removed; do not silently lose identity constraints |

## Complete worked example: sixteen rows in planning state

All model names below describe route categories rather than verified account capabilities. Replace them after checking the actual account. Reference IDs are placeholders until the files are created; every row remains `todo / T00`. Grouped headers together contain exactly the fifteen fields defined above.

| ID / start / duration | Scene / shot size | Subject / action | Dialogue | Camera / light | Candidate route | Refs | Status / take | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| S01 00:00 5s | SET01_LIVING / insert | P01 / indicator lights | None | Locked-off / window left | Local image-to-video candidate | P01;SET01_wide | todo / T00 | Keep the prop shape fixed; test only the light change |
| S02 00:05 3s | SET01_LIVING / medium | C01 / enters with box | Dad, I'm moving tomorrow. | Locked-off / window left | Cloud image-to-video candidate | C01_front;SET01_wide | todo / T00 | Enter, stop and speak within 3s |
| S03 00:08 6s | SET01_LIVING / close | C02 / covers indicator | Leave that radio alone. | Locked-off / window left | Cloud image-to-video candidate | C02_front;P01 | todo / T00 | If the hand fails, use silhouette or sound |
| S04 00:14 6s | SET01_LIVING / over-shoulder | C01+C02 / sets down box | It broke years ago. Why keep fixing it? | Over-shoulder / window left | Cloud image-to-video candidate | C01_front;C02_front;SET01_wide | todo / T00 | Look at box, then father; no extra gesture |
| S05 00:20 6s | SET01_LIVING / medium | C01 / steps closer | What else are you hiding? | Slow push / window left | Cloud image-to-video candidate | C01_front;SET01_wide | todo / T00 | Father may step out of frame; preserve light direction |
| S06 00:26 6s | SET01_LIVING / close | C02 / turns ineffective screw | It isn't broken, and you know it. | Locked-off / window left | Cloud image-to-video candidate | C02_front;P01 | todo / T00 | Occlude fingers; do not depict real repair |
| S07 00:32 6s | SET01_LIVING / medium | C01 / switches off radio | Does everything disappear if we never mention it? | Locked-off / window left | Cloud image-to-video candidate | C01_front;P01 | todo / T00 | Switch only; do not dismantle the radio |
| S08 00:38 6s | SET01_LIVING / close | C02 / hand stops at drawer | You really don't trust me? | Locked-off / window left | Cloud image-to-video candidate | C02_front;P01 | todo / T00 | Leave about 2s silence after the question |
| S09 00:44 6s | SET01_LIVING / insert | C02 / opens drawer, pulls envelope | None | Locked-off / window left | Live action first; video candidate backup | C02_side;P02 | todo / T00 | Intricate hand action; replace with occluded inserts |
| S10 00:50 6s | SET01_LIVING / close | C01 / notices envelope | How long have you hidden that letter? | Locked-off / window left | Cloud image-to-video candidate | C01_front;P02 | todo / T00 | Do not open it; keep eyeline on the same point |
| S11 00:56 6s | SET01_LIVING / medium | C02 / places envelope on table | I wasn't hiding it. I was waiting for you to ask. | Locked-off / window left | Live action first; video candidate backup | C02_side;P02 | todo / T00 | Place rather than pass; split into inserts on failure |
| S12 01:02 6s | SET01_LIVING / medium | C01 / points at radio | Is that why you keep fixing this? | Locked-off / window left | Cloud image-to-video candidate | C01_front;P01 | todo / T00 | Point once; use an eyeline cut if the hand fails |
| S13 01:08 6s | SET01_LIVING / close | C02 / shakes head, slides envelope | The light doesn't mean it's fixed. | Locked-off / window left | Live action first; video candidate backup | C02_front;P02 | todo / T00 | Separate head shake and slide; no two-hand trick |
| S14 01:14 6s | SET01_LIVING / close | C01 / lifts envelope, does not open | Then why never explain? | Slow push / window left | Cloud image-to-video candidate | C01_front;P02 | todo / T00 | Keep the address out of view until S16 |
| S15 01:20 5s | SET01_LIVING / medium | C02 / lowers both hands | This time, read it yourself. | Locked-off / window left | Cloud image-to-video candidate | C02_front;P02 | todo / T00 | Short reply; leave a pause and do not nod |
| S16 01:25 5s | SET01_LIVING / insert | P02 / addressed envelope close-up | Why does it say my name? | Locked-off / soft fill | Live action or post composite first | P02;clean_plate | todo / T00 | Add exact text in post; final 0.5s gives no answer |

## Time budget: calculate before generation

| Beat | Shots | Seconds | Reason | Check |
| --- | --- | --- | --- | --- |
| Hook | S01 | 5 | One abnormal event | The indicator is visible immediately |
| Setup | S02–S04 | 15 | Time pressure, refusal and desire | By 20s the audience knows both goals |
| Conflict | S05–S10 | 36 | Three escalations and concealed evidence | No new character is needed |
| Turn | S11–S13 | 18 | He admits waiting and blocks a false inference | The reason remains unspoken |
| Question | S14–S16 | 16 | Renewed question, choice and address evidence | End at 90s without an answer |
| Total | 16 rows | 90 | Sum of duration | Continuous start; final end 01:30 |

## State machine: keep every take, including failures

| State | Entry condition | Required record | Next move |
| --- | --- | --- | --- |
| todo | Planned but not generated | Candidate, refs, risk and fallback | Start with a low-risk draft |
| draft | Generated but not accepted | Take ID from T01, path and visible defects | Review against row goal and refs |
| select | Content and continuity pass | Chosen take, reason and remaining post work | Prepare audio or final generation |
| final | Picture acceptance is complete | Final take, changes and export version | Allow into the final edit timeline |
| fail | Still unusable after retry or redesign | Failure class, tried takes and next alternative | Change row or route; do not reroll indefinitely |

## Boundaries: what a storyboard can and cannot control

| Risk | Prevention in the row | Fallback | Not promised |
| --- | --- | --- | --- |
| Identity drift | Bind character refs and restrict action | Change reference, angle or shoot | Text-only identity lock |
| Lip mismatch | Match line to duration; favour front view | Use a silent reaction or post voice/lip pass | Reliable native lip sync from every model |
| Hand or prop failure | One action; mark complex rows for live action | Split inserts or occlude | Precise finger operation |
| Light or costume drift | State light direction; retain costume refs | Lock the set plate, grade consistently or reshoot | Perfect continuity across models |
| Incorrect text | Plan S16 as post/live action with a clean plate | Composite and proof the exact wording | Generated text accuracy |
| Model limits | Check duration and refs before execution | Shorten action, reduce refs or change route | Current access from a candidate name |
| Crop damage | Use a 9:16 project and subject safe area | Recompose rather than crop a wide master | Automatic preservation of every subject |

## Naming and change control

- Save the plan as `storyboard-record-v1.md` ; increment the version and record which row changed, why and whether the script is affected.
- Name outputs `S03_T01_draft.ext` and `S03_T02_fail.ext` ; update the record without overwriting previous takes.
- Separate refs with semicolons and use at most three. The reference register lists ID, real path, purpose, source and licence.
- Changes to dialogue, facts, shot order or total duration return to the script for approval. Shot size, light direction or route can stay in this record.
- Only select/final enters the edit. Keep fail files in the shot archive for diagnosis, not in the delivery timeline.

## Prerequisites

- The script is frozen: S01–S16, exact dialogue, fixed facts and the 90-second timeline have passed review.
- C01 and C02 have identifiable front, three-quarter, side and necessary hand or prop references; text alone is not an identity lock.
- SET01\_LIVING, P01\_RADIO and P02\_LETTER references exist as real files, not just names in a table.
- The project is 1080×1920, 9:16, with subject and caption safe areas considered for vertical composition.
- The editor can maintain CSV or Markdown and agrees on todo, draft, select, final and fail.
- The account's actual models, reference-input method and duration limits have been checked; a candidate name is not an access promise.

## Steps

1. Copy `storyboard-record.md` and register script version, format, references and account capabilities.
2. Freeze S01–S16, start, duration and dialogue; verify the total is 90 seconds.
3. Fill content fields first, then craft, then model, refs, status, take and notes.
4. Choose candidate routes by shot condition; mark complex hands and accurate text for live action or post.
5. Resolve every reference ID to a real file and cap each row at three refs.
6. Write a fallback for each high-risk row and observable camera/light instructions.
7. Keep ungenerated rows at todo/T00 and complete static acceptance.
8. Generate low-risk rows first; retain each new take and update the real state.
9. Classify failures before changing one variable; redesign after two failed rounds.
10. Review select/final rows for continuity, save v1 and hand off to character, shot and edit work.

## Copy-ready prompts / settings

**Storyboard completion prompt; do not change the story**

```text
Convert the accepted script into a 16-row storyboard without changing dialogue, facts, order or total duration.
Project: 1080×1920, 9:16.
Output CSV only, with this exact header and order:
shot_id,scene,start,duration,shot_size,subject,action,dialogue,camera,light,model,refs,status,take,notes
Rules:
1. S01–S16, continuous; start is MM:SS; duration is seconds.
2. Sixteen durations total 90 seconds; each is 3–6 seconds.
3. One main action per row; dialogue matches exactly; use none for silence.
4. Model is a candidate route, not a tested success claim.
5. At most three refs, all from the supplied register.
6. Ungenerated rows are todo,T00.
7. Notes give a live-action, occlusion or post fallback for hands, exact text and multi-person interaction.
Mark missing author decisions instead of inventing files or test results.
Character refs: ____
Set/prop refs: ____
Available account models: ____
Script: ____
```

**Static review prompt**

```text
Review this storyboard CSV without rewriting the story.
CSV: ____
For each item report pass/fail plus the evidence row:
1. Exactly fifteen correctly ordered fields.
2. Exactly S01–S16 with no gaps.
3. Duration totals 90 and start times are continuous.
4. One main action per row.
5. Models are labelled candidates.
6. Every ref exists in the register; no row has more than three.
7. High-risk rows have fallbacks.
8. Ungenerated rows remain todo/T00.
Finish with items requiring human confirmation. A static review is not a generation test.
```

## Checks

- The record has exactly fifteen fields with the required names and order.
- S01–S16 are continuous and unique, and the script version is registered.
- Durations total 90 seconds, each is 3–6 seconds, starts join and the final end is 01:30.
- Every row has one main action and dialogue matches the script exactly.
- Scene, subject and refs use registered IDs with no undefined character or prop.
- Every ref resolves to a real path, has purpose/source/licence and rows use at most three.
- Models are marked candidates and actual account capability has been checked manually.
- Complex hands, exact text, multi-person interaction and long takes have alternatives.
- Camera and light are executable descriptions rather than empty mood words.
- Ungenerated rows are todo/T00; generated take IDs are retained with matching files and states.
- Select/final rows are checked for identity, costume, light, lip and prop continuity.
- Exact text is proofread; failed takes stay out of the final edit.
- The change log records whether script re-approval was required.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Total is not 90 seconds | Durations were not accumulated | Repair duration and start relationships | Recheck the five beat budgets |
| Reference ID has no file | Refs were planned before assets | Create the file or remove the ID | Cap each row at three core refs |
| Nobody knows which take passed | Status/take was not updated | Record the real take and state immediately | Import only select/final |
| Face or costume drifts | Model changed without character refs | Restore the accepted front/side references | Unify light or reshoot; do not force a grade fix |
| Hands or object transfer break | One row contains intricate actions | Split into inserts or shoot live | Use occlusion and sound |
| The address is generated incorrectly | Exact text was assigned to the model | Use a clean plate and add type in post | Proof the name character by character |
| Candidate rejects the references | Account input limits were not checked | Reduce refs or change route | Log removed constraints and recheck identity |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Planning | ¥0 | Existing spreadsheet; 1–2 hours is a task budget |
| Optional storyboard drawing | ¥0–50 | A text Shot List is sufficient |
| Revision exposure | No fixed price promise | One bad row can affect several generations; approve statically first |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [English storyboard task record](../../assets/templates/en/storyboard-record.md) Fifteen-field CSV, sixteen planned rows, reference register, decisions and acceptance
- [Legacy sixteen-shot CSV](../../assets/templates/en/16-shot-list.csv) Uses a different column set; do not mix it with the current fifteen-field contract

## Next

Confirm every storyboard ref exists, complete [/drama/character/](../zh/character.md), then generate row by row at [/drama/shots/](../zh/shots.md).

**相关阅读**

- [Script →](../zh/script.md)
- [Character →](../zh/character.md)
- [Shots →](../zh/shots.md)
- [Edit →](../zh/edit.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Seedance 2.5 specification](https://www.seedance.tv/zh/seedance-2-5)
