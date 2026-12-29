---
id: tools.template.tool-ai-voice-license.en
site: tools
type: template
lang: en
route_role: core
translation_key: tools.template.tool-ai-voice-license
translation_status: ai_edited
title: "Voice clearance checklist template: keep human, cloned and synthetic voices separate"
summary: "Five clearance rows — voice source, scope of use, term and territory, AI label, credit and buyout — with what to write, what goes wrong if missing, and a filled example."
slug: tool-ai-voice-license
aliases: [tool-ai-voice-license]
canonical_site: tools
canonical_path: /en/article/tool-ai-voice-license/
status: published
diagram: /images/diagrams/en/tool-ai-voice-license.svg
diagram_alt: Five-row voice clearance checklist: item, what to write, what happens if missing.
diagram_caption: Copy the five rows into the contract appendix; verbal consent is not clearance.
difficulty: beginner
stage: field-note
format: template
authors: [TVCN Editorial Desk]
last_verified: '2026-12-27'
review_due: '2027-06-25'
sources: [CAC, Studio]
depth: deep
deep_minutes: 8
related: [main.path.path-local-ai-film, tools.template.tool-ai-subtitle-qc, formats.case.case-ai-subtitle-voice-doc]
source_kind: sourced
content_type: practical-guide
formats: []
stages: ["keyframes", "generation"]
---
<!-- DEEP_DIVE_START -->
<p>Task: build a clearance list for a project's voices, keeping human narration, voice cloning and TTS synthesis separate. Take five rows, how to fill each, and one complete example.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure class="article-diagram" data-media-id="tool-ai-voice-license-core-en">
 <img src="/images/diagrams/en/tool-ai-voice-license.svg" width="1280" height="720" alt="Five-row voice clearance checklist: item, what to write, what happens if missing.">
 <figcaption>Copy the five rows into the contract appendix; verbal consent is not clearance.</figcaption>
</figure>
<!-- DIAGRAM_END -->

**Conclusion:** Voice clearance has three parts: **whose voice it is (source), how it may be used (scope and term), and whether it is synthetic (AI label)**. Human narration, voice cloning and TTS cannot be lumped into one line saying "cleared"; each goes on paper.

## Template: five clearance rows

| Item | What to write | If missing |
| --- | --- | --- |
| Voice source | Actor name and sample source; TTS model name and version | Unknown source; cannot prove rights when a complaint arrives |
| Scope of use | Which projects, platforms, commercial use, re-editing allowed | Use beyond scope leads to takedown or extra fees |
| Term and territory | Start and end dates, allowed regions | Ads still running after expiry create infringement risk |
| AI label | Whether synthetic and where the label goes: opening, credits or description | Fails the Measures for Labelling AI-Generated Synthetic Content |
| Credit and buyout | Credit wording, buyout allowed, voice alterations allowed | Credit disputes or unapproved voice changes |

## Worked example: a filled clearance table

| Item | Human narration | Local TTS (accessible track) |
| --- | --- | --- |
| Voice source | Narrator Li, audition file attached | Local TTS model X, version 1.2, own licence statement |
| Scope of use | Main film and vertical cut, website and video channel | This project's accessible track only, no ads |
| Term and territory | 2026-12-27 to 2028-12-26, mainland China | Archived with project, not distributed online |
| AI label | No | Credits and description say "narration track is synthetic voice" |
| Credit and buyout | Credit in end titles; no buyout | Not applicable |

1. **List every voice.** Narration, character voice, TTS and sampled vocal music.
2. **Fill five rows each.** One table per voice; write "none" where not applicable, never leave blank.
3. **Attach documents.** Signed consent or contract for people; model licence and account screenshot for TTS.
4. **Check before delivery.** Against the finished film: credit correct, label in the agreed place, platforms within scope.

## Failures and fixes

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Voice infringement complaint | Cloned voice without consent | Take down immediately, get written consent or re-voice with another timbre |
| Platform asks for a label | TTS track unlabelled | Add an explicit label at opening or credits and implicit metadata |
| Ad rejected | Clearance covered website only | Sign the platform scope or use a version within scope |
| Voice actor asks for takedown | Term or scope exceeded | Renew per contract or take down and replace |

- [ ] Every voice has a five-row table with no blank cells.
- [ ] Human voice has a signed document; TTS has model licence and account consent.
- [ ] Synthetic voice carries an explicit label in the agreed place.
- [ ] Credit, platform scope and term checked before delivery.

## Limits

- This is a clearance template, not legal advice; have contracts reviewed under local law.
- The Measures for Labelling AI-Generated Synthetic Content took effect on 2025-09-01; audio and video label rules follow the official text.

A voice licence does not end when the table is filled. Three common events after launch should be anticipated up front:

| Event | First action | Evidence to keep | Never do this |
| --- | --- | --- | --- |
| Licence nearing expiry | Check 30 days before expiry whether to renew, unpublish or replace the track | Original contract, renewal email, replacement version | Keep running it after expiry with a verbal “we are still using it” |
| New platform or new ad campaign | Put new use, territory and term into a written amendment | Signed amendment or written confirmation | Move a “website video” licence straight into TV or paid ads |
| Platform or third-party complaint | Take the disputed track down first; check source, licence chain and disclosure | Licence file, generation log, publishing log | Delete evidence or overwrite masters before reviewing the claim |

**Extra checks for synthetic voice:** local TTS or voice cloning needs the model card, version, input text record and the on-screen AI disclosure position in addition to the licence table. If the voice actor withdraws permission or limits use, stop new distribution immediately and assess unpublishing or replacing existing posts. **Boundary:** this is a production checklist, not legal advice; verify current rules and contract terms in each territory before paid distribution.

<!-- SOURCES_START -->
## References and further reading

- [S-EXT1] [CAC: Measures for Labelling AI-Generated Synthetic Content](https://www.cac.gov.cn/2025-03/14/c_1743654684782215.htm) — checked 2026-12-27. Supports the AI synthetic-voice labelling and platform duties statements in "Voice clearance checklist template: keep human, cloned and synthetic voices separate"; follow the current official page for exact terms and values.
- [1. The State Council of China, Measures for Labelling AI-Generated Synthetic Content](https://www.gov.cn/zhengce/zhengceku/202503/content_7014286.htm) — official public page

<!-- SOURCES_END -->
