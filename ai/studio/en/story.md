---
title: "Station 01 Story: turn the brief into three acts, ten beats and five narration lines"
summary: "Studio station 1: build a 50-second story that actually holds: three acts, ten beats of 5 seconds each and five narration lines that push the plot. Includes the full The Ferry Lamp beat sheet, measured narration durations, copy-ready local LLM prompts for Qwen2.5 in Ollama (optional), and hard checks for timing and story logic. The sample story was written by hand; no LLM was called."
lang: en
slug: studio-story
section: studio
type: studio
level: beginner
deep_minutes: 9
hero_eyebrow: "STATION 01 · STORY"
updated: 2026-12-27
last_verified: '2026-12-27'
review_due: '2027-06-25'
source_kind: sourced
studio_step: 1
studio_phase: station
studio_outputs: ["01_story/story-beats.md", "01_story/logline.txt", "10_logs/story-runs.jsonl (if an LLM is used)"]
local_stack: "Human drafting + templates; Ollama + Qwen2.5 7B/14B (optional, Apache-2.0)"
hardware_tier: "Any tier; tier B/C can use 7B Q4, tier A 14B Q4_K_M"
license_risk: "none"
benchmark_ref: "ferry-lamp-v2-2026-12-27"
task: {"output":"story-beats.md (ten-beat table), logline.txt, five narration lines and timing checks","time":"20–30 minutes","cost":"0 CNY","difficulty":"Beginner: fill a table and read it aloud","not_for":"People who want the model to pick the ending and will not revise its draft"}
related: [ai.studio-brief, ai.studio-script, ai.studio-benchmarks, ai.studio-stack-models]
---

## The short version: a 50-second film needs a goal, a barrier and a handover

A 50-second film cannot be stretched by adding shots. Compress it into **three acts, ten beats and five narration lines**: each beat does one thing, the five lines only land key information, and the other five shots breathe through picture and sound.

- **Three acts**: Keep (0–20 s: a man keeps a lamp) → Light (20–40 s: a boat sees the light) → Handover (40–50 s: the lamp passes to the next person).
- **Ten beats = ten shots of 5 seconds**. Each beat has one visible event and one question in the audience's head.
- **Five narration lines**, each 3.2–3.9 seconds long, starting inside its shot; the other shots have no VO.
- **Keep the sample human-drafted**: *The Ferry Lamp* story was written and revised by hand; no LLM was called. Ollama + Qwen2.5 is an optional drafting assistant, never the source of truth for timing.

**Not for**: people who expect one prompt to produce a final story, or who will not read it aloud to test timing.

## Inputs and pre-flight

| Input | Where from | If missing |
|---|---|---|
| Locked specs | [Station 00 Brief](/en/studio/brief/) | Unknown runtime and shot count |
| Logline | `logline.txt` or the brief | Every beat drifts |
| Character and prop limits | Brief: two characters, two docks, one lamp | Story grows out of scope |
| Timing budget | 50 s = 10 × 5 s | Narration overlaps or runs too long |

## Local route (main path)

1. **Write the logline in one sentence**: who wants what, who or what blocks it, what changes. Sample: on the night before the bridge opens, ferryman Lao Zhou lights the ferry lamp one last time and hands it to young Ahai in the storm.
2. **Split into three acts and ten beats.** Put time, shot ID, event, audience question and narration in a table. Every beat must be shootable in 5 seconds with one main action.
3. **Write five narration lines.** Speak them aloud and time each one; target 3–4 seconds. If a line runs over 4.5 seconds, cut words, not shots.
4. **Add hard visual rules**: no people in S03, only one lamp in S04, no face in S05, handover in S09, dawn bridge in the closing shot S10.
5. **Run the duration check.** Add start + measured duration for every line; make sure it ends inside its shot before the next shot starts. Check that voice-over never overlaps an important action.
6. **If using an LLM, log it.** Record model, quantisation, temperature 0.6, seed and raw output in `story-runs.jsonl`; then edit by hand and fix every timing error.

## Copyable prompt (optional LLM draft)

```text
You are a short-film story editor. Build a 50-second landscape film as three acts, ten beats of 5 seconds each, and five narration lines. Constraints: two characters (Lao Zhou, about 60, ferryman; Ahai, about 22), two docks, one brass kerosene storm lamp, no dialogue. Each narration line must be 14–16 Chinese characters and take under 4 seconds when read slowly. Each beat must contain one visible action. Return a table: shot, time, event, audience question, narration. Then flag any line that exceeds 4 seconds.
```

## Worked example: The Ferry Lamp

| Beat | Time / shot | Event | Audience question | Narration |
|---|---|---|---|---|
| 1 Opening | 0–5 s S01 | Dusk dock; Lao Zhou hangs the lamp on a post, back to camera | Why is he hanging a lamp? | VO-1: Tomorrow the bridge opens; this ferry will close. |
| 2 Routine | 5–10 s S02 | He wipes the lamp glass, towel on shoulder | How long has he done this? | VO-2: Thirty years, every night, I light a lamp here. |
| 3 Wind rises | 10–15 s S03 | The flame bends in wind; first rain hits the post; no person | Is the lamp going out? | — |
| 4 Obstacle | 15–20 s S04 | Storm; his back watches the river, waves, empty rope, one lamp | Where is the last boat? | VO-3: But tonight the last boat has not come back. |
| 5 Discovery | 20–25 s S05 | Over-shoulder: a small boat's lamp flashes three times | Is someone out there? | — |
| 6 Decision | 25–30 s S06 | Hands shield the flame; a match lights the wick | Will he relight it? | — |
| 7 Turn | 30–35 s S07 | The dock lamp blazes; the boat turns toward the light | Will the boat make it? | VO-4: As long as the lamp is lit, someone can find the shore. |
| 8 Landing | 35–40 s S08 | Ahai climbs onto the dock, wipes rain, looks at the lamp | Who is this young man? | — |
| 9 Handover | 40–45 s S09 | Old hand passes the lamp handle; young hand takes it | Will he accept it? | — |
| 10 Aftertaste | 45–50 s S10 | Dawn fog, cable bridge, two backs, the lamp, a ferry passing | What changed? | VO-5: The bridge is open. Someone has to keep this lamp lit. |

**Measured VO durations**

| Line | Shot | In–out | Duration | Chinese text |
|---|---|---|---|---|
| VO-1 | S01 | 0.6–4.107 s | 3.507 s | 明天大桥通车，这个渡口就要撤了。 |
| VO-2 | S02 | 5.8–9.217 s | 3.417 s | 三十年，我每晚都在这儿点一盏灯。 |
| VO-3 | S04 | 15.5–19.385 s | 3.885 s | 可今晚最后一条船，还没回来。 |
| VO-4 | S07 | 30.6–33.768 s | 3.168 s | 只要灯还亮着，就有人能找到岸。 |
| VO-5 | S10 | 45.4–48.7 s | 3.300 s | 桥通了，这盏灯得有人接着点。 |

<figure class="studio-figure" data-studio-figure="station-story">
  <img src="/assets/studio/diagrams/station-story-en.svg" alt="Story structure: three acts Keep, Light and Handover across ten beats and 50 seconds, with five narration lines placed at 0.6, 5.8, 15.5, 30.6 and 45.4 seconds" width="960" height="420" loading="lazy" decoding="async">
  <figcaption>Figure 1 · Fifty seconds is not “a longer short film”: three acts, ten beats, narration only to point the story <span class="media-credit">Original TVCN diagram · CC BY-SA 4.0</span></figcaption>
</figure>

## Acceptance checklist

- [ ] Ten beats total exactly 50 seconds and cover three acts
- [ ] Every beat has one visible action that can be shot in 5 seconds
- [ ] Five VO lines: each starts and ends inside its shot; no overlap
- [ ] Read-aloud test: every line finishes in under 4 seconds
- [ ] Hard visual rules written (S03 no people; S04 one lamp; S05 no face; S09 handover)
- [ ] If an LLM was used, model, seed and output are logged; the final text was edited by hand
- [ ] Timing table checked by arithmetic, not by trusting a summary sentence

## Common failures and fixes

| Symptom | Cause | Fix first | Then |
|---|---|---|---|
| Total duration lands on 47 or 53 seconds | Line durations copied from a draft instead of measured TTS | Time each line aloud or with TTS | Rebalance text, keep each shot 5 s |
| Narration feels like it explains the pictures | Script tells what viewers already see | Keep only information that pushes the plot | Rewrite lines around the five key turns |
| Beat 5 has two actions | Trying to fit “discovery and decision” into 5 s | Split the actions: discovery in S05, decision in S06 | Give the decision shot to hands and fire |
| A model “solves” timing but 12+14+11 = 37 s | Trusting arithmetic from an LLM | Re-add the numbers in a table | Fix any line outside its shot |
| Story test feels generic | No concrete place and prop | Anchor it on one dock and one lamp | Make the last beat change the status of the prop |

## Cost and time

| Item | Reference |
|---|---|
| Story and timing | About 30 minutes |
| LLM route | 0 CNY; optional Qwen2.5 7B/14B in Ollama |
| Sample | Hand-drafted; no GPU time |

## Sources and next step

- Qwen2.5 official repository (Apache-2.0): https://github.com/QwenLM/Qwen2.5
- Ollama official site: https://ollama.com/
- The sample film's reference run: [Reference run](/en/studio/run/)

Next: [Station 02 Script](/en/studio/script/) — turn the ten beats into three scenes and five exact VO cues.