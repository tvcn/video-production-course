---
related: [ai.drama-audio.en, ai.drama-character.en, ai.drama-continuity-check.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Write a 90-second script that can actually be shot"
summary: "A script is not finished when the prose is polished. It is finished when one logline, five beats, sixteen shots and every spoken line fit a 90-second timeline without improvisation."
lang: en
slug: "drama-script"
section: "drama"
type: "ai"
level: "intermediate"
deep_minutes: 40
diagram: "../../assets/diagrams/script.en.svg"
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/drama/script/"
legacy_path: "/en/drama/script/"
translation_key: "ai.drama-script"
hero_eyebrow: "Drama / Task page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"script-record v1: logline, fixed facts, cast and prop limits, five beats, sixteen shot rows, decisions and fault log.","Time":"1–2 hours","Cost":"¥0 with an existing text tool","Level":"Beginner","Not for":"A series universe, ensemble drama, complex stunt work or a story that needs extensive post-production. The first episode should answer one problem with two characters in one main location."}
meta: ["Task page","TVCN AI Desk","Edited 2026-12-18"]
---
## Task conclusion: approve the script before opening a generator

The deliverable is a reusable `script-record`: a four-part logline, no more than five fixed facts, five timed beats, sixteen continuously numbered shots, exact dialogue and a total duration of 90 seconds. If a row still says author decision required, improvise or decide later, the script is not ready.

The worked example below is the fictional teaching story "The Radio Light." Its characters, dialogue, IDs and timings illustrate a method; they are not client material, model test results or a promise that one generation will succeed.

![Flowchart from a four-part logline through five timed beats and sixteen shot rows to dialogue timing, acceptance and storyboard handoff.](../../assets/diagrams/script.en.svg)

— The logline controls cause and consequence; beats control the order of information; shot rows turn information into visible action and dialogue. Timing and acceptance must pass before the same record goes to storyboarding. Times are task allocations, not generation measurements. Original TVCN diagram · CC BY-SA 4.0 · [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/)

## Start gate: can this story be filmed in 90 seconds?

| Check | Passing evidence | Revise when it fails |
| --- | --- | --- |
| Protagonist's want | A specific verb and object: ask one question before moving day | Replace an abstract goal such as find happiness with a visible request |
| Opposition | Another person or the environment actually blocks the want | Replace feeling upset with refusing to answer and hiding the letter |
| Cost of failure | A loss the audience can see in this episode | Replace lifelong ruin with leaving with the same misunderstanding |
| Cast and place | Two characters, one main room, one core prop | Cut side plots; use off-screen sound or inserts instead of new locations |
| Final question | Exactly one question remains | Remove the second twist; answer it in the next episode |
| Timing test | A normal read-aloud leaves room for action and silence | Cut explanatory lines before compressing every action |

## Decision table: revise the symptom, not your enthusiasm

| Symptom | Likely issue | Immediate revision | Recheck |
| --- | --- | --- | --- |
| The opening explains the setting | No visible abnormality | Move the lit indicator or a threatening action to S01 | Can the first five seconds create a question without dialogue? |
| The argument repeats itself | Opposition never escalates | Change refusal into concealing evidence or controlling the prop | Does the conflict section contain three information changes? |
| Dialogue explains the past | Picture can carry the information | Keep only the present request; remove relationship history | Do props, eyelines and reactions still explain enough? |
| The story will not fit | Action and speech compete for time | Delete secondary action, then repeated reactions | Keep sixteen rows and a 90-second total |
| The ending sounds like a summary | The episode has answered its own question | Stop on new evidence instead of an explanation | Does the last ten seconds leave one question? |
| Two scenes contradict each other | No fixed fact table | Set the facts first, then revise every affected row | Reread logline, beats and all sixteen actions together |

## The logline formula and playable constraints

Use `who + wants what + who or what blocks them + cost of failure`. These are causal commitments, not decorative adjectives. Every beat must pay one of them off.

For English dialogue, aim for 6–10 words per main line. Natural replies of 1–5 words are allowed but must be labelled short reply. Start with roughly 2–2.5 spoken words per second, then time the actual read; reserve separate time for movement, breath and reaction. Limit each shot to two sentences.

| Vague draft | Missing | Executable revision |
| --- | --- | --- |
| A story about family | Person, desire, opposition, cost | A daughter wants to know why her father keeps a broken radio, but he refuses and hides a letter; she leaves with the old misunderstanding |
| They reconcile | Process and resistance | She presses him; he refuses, avoids, then places an envelope addressed to her between them |
| She is sad | External action | She sets down the box, switches off the radio, lifts the envelope and stops |

## Complete worked example: The Radio Light

Input: primary emotion is tenderness with curiosity; location is a living room; C01 is the daughter and C02 the father; P01 is an old radio and P02 an envelope. No new character enters, nobody leaves the room and no intricate repair is shown.

Logline: before moving out, a daughter wants to know why her father keeps a broken radio, but he refuses to answer and hides a letter; if she leaves without asking, she carries away the belief that he never wanted to explain. The ending reveals only that the envelope is addressed to her.

Fixed facts: the daughter is moving tomorrow; the radio indicator sometimes lights; the father calls it broken yet keeps repairing it; the envelope bears the daughter's name; the father never states the reason aloud. No shot may add a conflicting backstory.

| Input | Value in this example | Constraint on later shots |
| --- | --- | --- |
| Emotion | Tenderness with curiosity | Restrained delivery; no horror score or exaggerated gestures |
| Characters | C01 daughter, C02 father | Every speaking role uses one of these IDs |
| Location and props | Living room, P01 radio, P02 envelope | No hospital, school, hotel or additional location |
| Desire and opposition | Ask why / refuse and conceal | Conflict escalates from verbal refusal to hiding evidence |
| Ending boundary | The envelope is addressed to the daughter | Do not invent adoption, inheritance or disappearance as the reason |

## Five beats: each section changes the situation once

| Time | Beat / shots | What must happen | New information and review point |
| --- | --- | --- | --- |
| 0–5s | Hook / S01 | The indicator lights on the motionless radio | Ask whether the radio is really broken |
| 5–20s | Setup / S02–S04 | The daughter enters with a box; her request not to touch the radio fails | She is moving; the father is protecting a secret |
| 20–56s | Conflict / S05–S10 | Questioning, denial, power-off, a stopped hand and an opened drawer | Opposition escalates from refusal to concealing the letter |
| 56–74s | Turn / S11–S13 | He says he was waiting for her to ask, but gives her only the envelope | The secret is a letter, not a radio fault |
| 74–90s | Question / S14–S16 | She asks why; he tells her to read it; the addressed envelope fills the frame | Leave only why the letter carries her name |

## Complete sixteen-row draft: exactly 90 seconds

Read each row aloud and rehearse its action before changing the shot size. Start and duration form one continuous programme timeline; there is no title card or extra black frame. A short reply still needs eyeline and breath, so do not fill every second with speech.

| Shot | Start / duration | Place and subject | Visible action | Dialogue | Purpose |
| --- | --- | --- | --- | --- | --- |
| S01 | 00:00 / 5s | Living room / P01 | The indicator lights on the still radio | None | Hook: an unexplained event |
| S02 | 00:05 / 3s | Living room / C01 | Daughter enters carrying a box | Dad, I'm moving tomorrow. | Time pressure |
| S03 | 00:08 / 6s | Living room / C02 | Father covers the indicator with his hand | Leave that radio alone. | First refusal |
| S04 | 00:14 / 6s | Living room / C01+C02 | Daughter puts the box on the table | It broke years ago. Why keep fixing it? | States the desire |
| S05 | 00:20 / 6s | Living room / C01 | She steps closer; he steps back | What else are you hiding? | Conflict escalates |
| S06 | 00:26 / 6s | Living room / C02 | He keeps turning an ineffective screw | It isn't broken, and you know it. | His claim is challenged |
| S07 | 00:32 / 6s | Living room / C01 | She switches off the radio | Does everything disappear if we never mention it? | Forces a choice |
| S08 | 00:38 / 6s | Living room / C02 | He falls silent; his hand stops at the drawer | You really don't trust me? | He changes tactics |
| S09 | 00:44 / 6s | Living room / C02 | He opens the drawer, pulls out an envelope and stops | None | Visual evidence of concealment |
| S10 | 00:50 / 6s | Living room / C01 | She sees the envelope but does not reach for it | How long have you hidden that letter? | The secret becomes specific |
| S11 | 00:56 / 6s | Living room / C02 | He places the envelope between them | I wasn't hiding it. I was waiting for you to ask. | Turn: he admits waiting |
| S12 | 01:02 / 6s | Living room / C01 | She points at the radio | Is that why you keep fixing this? | Connects prop and letter |
| S13 | 01:08 / 6s | Living room / C02 | He shakes his head and slides the envelope forward | The light doesn't mean it's fixed. | Rules out a false conclusion |
| S14 | 01:14 / 6s | Living room / C01 | She picks up the envelope without opening it | Then why never explain? | Returns to the central question |
| S15 | 01:20 / 5s | Living room / C02 | He releases the drawer and lowers both hands | This time, read it yourself. | He returns the choice to her |
| S16 | 01:25 / 5s | Living room / P02 | Close-up of the envelope addressed to the daughter | Why does it say my name? | One unresolved question |

## Dialogue timing: words are an estimate, not proof

| Shot | Line | Planning estimate | Action / pause budget | Handling |
| --- | --- | --- | --- | --- |
| S02 | Dad, I'm moving tomorrow. | About 2s | About 1s | Short delivery; entering must not consume the line |
| S03 | Leave that radio alone. | About 1.8s | About 4.2s | Hand covers the indicator before he speaks |
| S08 | You really don't trust me? | About 2s | About 4s | Leave silence after the question |
| S09 | None | 0s | 6s | Drawer sound carries information; no narration |
| S15 | This time, read it yourself. | About 2.2s | About 2.8s | Short reply; keep the envelope in frame |
| S16 | Why does it say my name? | About 2.5s | About 2.5s | Slow slightly; no answer in the final half-second |

## Boundaries: write it, redesign it or move it to post

| Situation | Allowed in the script | Redesign first | Not promised |
| --- | --- | --- | --- |
| Long dialogue | Split into two sentences or two shots | Remove repetition, then time again | A generator will not accelerate a monologue convincingly |
| Intricate hands | Write pick up, put down or pause | Use occlusion, silhouette or sound | Accurate finger and prop interaction |
| Readable real text | Use a fictional envelope and generic heading | Shoot it, composite it or use a textless close-up | Reliable AI-rendered writing |
| More people or locations | Off-screen ambience only, not plot-driving voices | Cut the subplot or reuse the existing room | An ensemble in the first episode |
| Explanatory ending | One piece of evidence and one question | Move the answer to the next episode | All backstory resolved in 90 seconds |

## Delivery rules: one source of truth for storyboarding

- Keep the logline, fact table, beats and sixteen rows in one `script-record` ; record version, date and reason for every change.
- Keep S01–S16 continuous. If a shot is removed, renumber and log the reason rather than leaving a gap.
- Write None, Short reply or the exact sentence in every dialogue cell. Never write improvise; list voice-over separately.
- If acceptance fails, stay on this page. After it passes, hand over the same IDs, facts and dialogue without quietly rewriting the plot in storyboards.

## Prerequisites

- You can explain in 30 seconds who wants what, what blocks them and what failure costs.
- One primary emotion is chosen: fear, triumph, tenderness or curiosity. Other emotions support it.
- The draft is limited to two characters, one main location and one core prop; crowd, brand and complex-action needs have fallbacks.
- You have a text editor or paper and can use the downloadable record.
- Time is reserved for one timed read-aloud and one retelling by someone who has not seen the story.

## Steps

1. Copy `script-record.md` and fill in project, version and the five prerequisites.
2. Write a four-part logline and no more than five fixed facts.
3. Register two characters, one location and one core prop with IDs.
4. Write the five beats across 0–5, 5–20, 20–56, 56–74 and 74–90 seconds.
5. Allocate sixteen rows as 1/3/6/3/3 and give each row one main action.
6. Label dialogue type, estimate read time and reserve action and pauses separately.
7. Remove explanatory lines; redesign intricate hands, real text and crowds.
8. Sum all durations to exactly 90 seconds and check continuous start times.
9. Perform one timed read and one uninformed retelling; revise unclear moments.
10. Complete acceptance, save v1 and hand the record to storyboarding.

## Copy-ready prompts / settings

**First-draft prompt; the model drafts, you approve**

```text
Draft a 90-second vertical drama with exactly 16 shots, 2 characters and 1 main location.
Inputs: theme ____; primary emotion ____; character A ____; character B ____; location ____; core prop ____; ending boundary ____.
Return, in order:
1. A four-part logline.
2. No more than five fixed facts.
3. Five beats: 0–5, 5–20, 20–56, 56–74, 74–90 seconds.
4. Sixteen rows: shot_id | start | duration | subject | one action | exact dialogue or none | purpose.
5. Word count, estimated speech time and action/pause budget for every line.
6. Total duration and a self-check.
Rules: main lines target 6–10 English words; label 1–5 word replies as short replies; exactly 90 seconds total; no new locations, crowds, real brands or complex stunts; leave one final question. Mark missing author decisions instead of inventing facts.
```

**Compression and timing prompt**

```text
Review the script below without changing its facts.
Script: ____
Return:
1. Main lines over 10 words and shorter alternatives.
2. A read-time estimate at 2–2.5 words per second for every line.
3. Remaining action/pause time in each shot.
4. Whether the total remains exactly 90 seconds.
5. Any new character, location, explanatory voice-over or second ending question.
Preserve the relationship-changing purpose of each line. Delete what the picture can show; do not add words merely to reach a target.
```

## Checks

- The logline names who, the want, the opposition and the cost of failure.
- There are no more than five fixed facts and no row conflicts with them.
- Only two characters, one main location and one core prop drive the plot.
- All five time bands are present with the 1/3/6/3/3 shot allocation.
- S01–S16 are continuous; durations total exactly 90 seconds and start times join without gaps.
- Each row has one main action and no dialogue cell says author decision required or improvise.
- Every line is timed; main lines target 6–10 words and short replies are labelled.
- Speech, action and pauses fit the row duration; silent rows still have a clear action.
- Intricate hands, readable text, crowds and brands have filmable alternatives.
- The ending leaves one question and does not explain it through voice-over.
- A timed read and an uninformed retelling are complete; unclear points are revised.
- The record has a version and change reasons and can go directly to storyboarding.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Opening starts with backstory | The hook is explanatory | Put the lit indicator in S01 | Delete introductory dialogue |
| Conflict repeats the same argument | Opposition does not escalate | Change refusal into hiding the letter | Check three information changes |
| Dialogue overruns | Words were counted but not spoken | Time each line and cut repeated explanation | Reallocate duration and keep 90 seconds |
| More than sixteen shots | One action was split too finely | Merge reactions with the same purpose | Renumber and recheck 1/3/6/3/3 |
| Relationships are unclear | Dialogue carries all history | Use the radio, eyeline and silence | Retell the story using picture only |
| The ending asks two questions | Too much is promised in one episode | Keep the question closest to the evidence | Cut the other subplot and summary |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Drafting | ¥0 | Existing editor or paper |
| Timed read | ¥0 | Self-recording or a friend's retelling |
| Revision | 1–2 hours | Task budget including one read and one retelling; not measured labour |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [English script task record](../../assets/templates/en/script-record.md) Prerequisites, fixed facts, five beats, sixteen rows, timing, faults and acceptance
- [Legacy 90-second script outline](../../assets/templates/en/90s-script.md) Simplified outline; use this page's five time bands as the current timing contract

## Next

Take the accepted `script-record` to [/drama/storyboard/](../zh/storyboard.md). Keep S01–S16, facts and dialogue unchanged; add only coverage, references, routing and status.

**相关阅读**

- [Drama hub →](index.md)
- [Storyboard →](../zh/storyboard.md)
- [Character →](../zh/character.md)
- [Shots →](../zh/shots.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [Doubao](https://www.doubao.com/)
