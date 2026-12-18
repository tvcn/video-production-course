---
id: post.editing.rough-cut.en
site: post
type: article
lang: en
route_role: support
translation_key: post.editing.rough-cut
translation_status: reviewed
translation_reviewed: 2026-11-28
title: "The Rough Cut: Make the Film Work First"
summary: Use a one-sentence story, before-and-after comparison and a shot-by-shot change record to test causality and new information; lock structure before pacing and polish.
slug: rough-cut
aliases: [rough-cut]
canonical_site: post
canonical_path: /en/article/rough-cut/
status: published
difficulty: beginner
stage: edit
format: short-film
tools: []
authors: ["TVCN Post Desk"]
reviewers: [technical-reviewer]
diagram: /images/diagrams/en/rough-cut.svg
diagram_alt: Rough-cut decision diagram testing each shot against the story, routing repeated shots through a keep-or-cut decision, and logging source and new timeline timecodes.
diagram_caption: Ask whether a shot adds causality or new information before keeping, trimming, moving or deleting it; record source timecodes for every change instead of hiding a structural gap with transitions.
last_verified: '2026-11-28'
review_due: '2027-05-28'
source_kind: sourced
depth: deep
deep_minutes: 9
related: [post.color.scopes, post.accessibility.sdh, shoot.camera.composition]
sources:
- S34
- S60
- S30
test_context: "The example uses 25 fps non-drop-frame timecodes starting at 00:00:00:00; the article does not claim an on-machine rerun on any specified computer or editing system. Timeline and proxy behavior still require version-specific review."
known_failures: "Check proactively for old-version timeline compatibility, camera Log remapping, proxy relinking, and timecode drift after ripple deletions."
verified: 2026-11-28
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
## Diagram

<figure class="article-diagram" data-media-id="rough-cut-core">
  <img src="/images/diagrams/en/rough-cut.svg" width="1280" height="720" alt="Rough-cut decision diagram testing each shot against the story, routing repeated shots through a keep-or-cut decision, and logging source and new timeline timecodes.">
  <figcaption>Ask whether a shot adds causality or new information before keeping, trimming, moving or deleting it; record source timecodes for every change instead of hiding a structural gap with transitions. Original TVCN decision diagram, not an actual editing interface.</figcaption>
</figure>
<!-- DIAGRAM_END -->

<h2>Task and answer</h2>
<p>The rough-cut task is to let a first-time viewer say who wants what, what blocks them and what happens as a result. Structure comes before pacing and effects: remove repeated information, keep shots that carry causality, and mark uncertain shots for an A/B comparison. A shorter runtime is not the goal; a story that stands on its own is.</p>
<p>The 80-second to 57-second example below is fictional teaching material for version comparison, shot removal and timecode records. It is not a client case and no audience test is claimed.</p>

<h2>When to use it</h2>
<div class="table-scroll"><table class="data-table"><caption>Conditions for a useful rough cut</caption><thead><tr><th>Condition</th><th>Where to confirm it</th><th>Common mistake or limit</th></tr></thead><tbody>
<tr><td>A one-sentence story names one protagonist, one goal and the main obstacle</td><td>Script, shot plan or creative brief</td><td>Replacing action with "about family" or "full of suspense", making every shot feel indispensable</td></tr>
<tr><td>Coverage includes the goal, obstacle and outcome</td><td>Footage inventory, shot plan and photographed material</td><td>Using transitions and narration to bridge missing causality</td></tr>
<tr><td>Reference and project versions are identified, including the timebase</td><td>Project settings, reference filename, frame rate and start timecode</td><td>Mixing 25 fps and 24 fps until change records cannot be reproduced</td></tr>
<tr><td>Dialogue and action are legible without proxy artifacts</td><td>Timeline playback, proxy link status and key original clips</td><td>Mistaking stutter, wrong proxies or missing audio for pacing problems</td></tr>
<tr><td>The round is explicitly limited to structure</td><td>Agreement with the director or lead editor</td><td>Grading and designing titles while deleting shots, mixing unrelated causes</td></tr>
</tbody></table></div>

<h2>Before-and-after comparison</h2>
<p>The comparison does not prove that shorter is better. It turns "it feels smoother" into observable changes. V0 below is an 80-second assembly in shot-plan order; V1 is a 57-second structural rough cut after removing a repeated action and tightening unnecessary waits.</p>
<div class="table-scroll"><table class="data-table"><caption>Two versions of the same footage</caption><thead><tr><th>Comparison</th><th>V0: structural assembly</th><th>V1: structural rough cut</th><th>Basis for the decision</th></tr></thead><tbody>
<tr><td>Runtime</td><td>00:01:20:00, or 80 seconds</td><td>00:00:57:00, or 57 seconds</td><td>23 seconds removed for repetition and waiting, not for a short-runtime target</td></tr>
<tr><td>Shot count</td><td>8 shots</td><td>7 shots</td><td>One repeated pocket-search close-up removed; other shots receive in or out trims</td></tr>
<tr><td>Goal appears</td><td>Search begins at six seconds after an empty-table establishing shot</td><td>Search begins at six seconds; the environment shot already establishes the table</td><td>The protagonist acts earlier without losing spatial information</td></tr>
<tr><td>Obstacle is clear</td><td>Unnecessary waiting separates the brother seeing the keys from Maya asking</td><td>The brother reveals the keys, then Maya asks</td><td>Shot order carries causality instead of explanatory dialogue</td></tr>
<tr><td>Outcome has a cost</td><td>Maya runs, followed by a long bus-arrival shot</td><td>The bus leaving remains; the wait for arrival is removed</td><td>The failed outcome remains and no longer competes with an imagined success</td></tr>
<tr><td>Sound and effects</td><td>Temporary music covers every pause</td><td>Temporary dialogue and ambience remain; music is only a placeholder</td><td>Picture must work without music making decisions for the character</td></tr>
<tr><td>Version status</td><td>Structural discussion only</td><td>Ready for pacing and fine-cut discussion, not locked</td><td>Every remaining problem needs a timecode rather than memory</td></tr>
</tbody></table></div>

<h2>How to do it</h2>
<ol>
<li>Write the one-sentence story. State who wants what, what obstacle stands in the way and what they must do. Merge or remove competing goals before arranging shots.</li>
<li>Give every shot a purpose. Label it as establishing, goal, obstacle, choice, outcome or aftermath, then write the new information it adds. Shots with no purpose enter a deletion candidate bin.</li>
<li>Assemble by causality first. Make sure viewers understand person, place, goal and obstacle in order. Reorder shots to bridge missing causes before refining cut points.</li>
<li>Mark before deleting. Move repeated, decorative or explanatory shots to a separate candidate track, watch the full cut and confirm that action and spatial relations still connect.</li>
<li>Change one variable in a comparison. Keep sound, temporary music and picture version constant between original and revised versions so grading or volume changes cannot masquerade as structural improvement.</li>
<li>Write a timecoded change record. Every entry needs version, shot, source in and out, new timeline in and out, duration change and reason. Recheck the whole timeline after ripple deletion.</li>
<li>Accept through retelling, not preference. Ask a viewer to name the protagonist's goal, obstacle and result. When they cannot, locate the exact shot instead of writing "it feels off".</li>
</ol>
<p>Causality must precede pacing because shot length has meaning only after the information task is clear. A long shot with no new information remains dull when shortened; a key choice may need more time so viewers can understand it.</p>

<h2>Worked example: an 80-second assembly becomes a 57-second structural cut</h2>
<p>Conditions: a fictional scene at 25 fps non-drop-frame, starting at 00:00:00:00. Maya needs the keys before the last bus leaves, but her brother left them in the kitchen, so she must retrieve them before the door locks. Eight shots are available. The complete record below accumulates new timeline positions in sequence and assumes no transition overlaps.</p>
<div class="table-scroll"><table class="data-table"><caption>Shot-by-shot timecode change record</caption><thead><tr><th>Shot and purpose</th><th>V0 source in–out</th><th>Action</th><th>Retained source range</th><th>V1 timeline in–out</th><th>Change</th></tr></thead><tbody>
<tr><td>S01 kitchen environment, establishing space</td><td>00:00:00:00–00:00:06:00</td><td>Keep</td><td>00:00:00:00–00:00:06:00</td><td>00:00:00:00–00:00:06:00</td><td>0 seconds</td></tr>
<tr><td>S02 Maya checks empty pocket, states goal</td><td>00:00:06:00–00:00:14:00</td><td>Trim out</td><td>00:00:06:00–00:00:11:00</td><td>00:00:06:00–00:00:11:00</td><td>−3 seconds</td></tr>
<tr><td>S03 checks pocket again, repeats information</td><td>00:00:14:00–00:00:21:00</td><td>Delete entire shot</td><td>None</td><td>None</td><td>−7 seconds</td></tr>
<tr><td>S04 brother notices keys, establishes obstacle</td><td>00:00:21:00–00:00:34:00</td><td>Keep</td><td>00:00:21:00–00:00:34:00</td><td>00:00:11:00–00:00:24:00</td><td>0 seconds</td></tr>
<tr><td>S05 Maya enters and asks, creates choice</td><td>00:00:34:00–00:00:46:00</td><td>Trim in and out</td><td>00:00:36:00–00:00:44:00</td><td>00:00:24:00–00:00:32:00</td><td>−4 seconds</td></tr>
<tr><td>S06 brother slides keys, resolves obstacle</td><td>00:00:46:00–00:00:56:00</td><td>Keep</td><td>00:00:46:00–00:00:56:00</td><td>00:00:32:00–00:00:42:00</td><td>0 seconds</td></tr>
<tr><td>S07 Maya runs to exit, outcome action</td><td>00:00:56:00–00:01:04:00</td><td>Trim out</td><td>00:00:56:00–00:01:01:00</td><td>00:00:42:00–00:00:47:00</td><td>−3 seconds</td></tr>
<tr><td>S08 bus leaves, outcome and cost</td><td>00:01:04:00–00:01:20:00</td><td>Trim in and out</td><td>00:01:07:00–00:01:17:00</td><td>00:00:47:00–00:00:57:00</td><td>−6 seconds</td></tr>
</tbody></table></div>
<p>Arithmetic: 80−3−7−4−3−6=57 seconds. S03 repeats "the keys are missing" without changing action. S05 loses the wait before entry and the hesitation after the question. S08 keeps the consequence and removes the approach. If the brother's reaction communicates hesitation, keep it and trim elsewhere; if viewers cannot understand why he hands over the keys, restore his eyeline or hand movement from S04.</p>

<h2>Shot-removal decisions</h2>
<div class="table-scroll"><table class="data-table"><caption>Keep, trim, move, delete or request coverage</caption><thead><tr><th>Situation</th><th>First action</th><th>Alternative</th><th>How to verify</th></tr></thead><tbody>
<tr><td>A second shot repeats information without changing action</td><td>Delete and watch in full</td><td>Keep the stronger version and move the other to a reaction position</td><td>Mute the candidate; viewers can still explain the information and action</td></tr>
<tr><td>A beautiful shot does not advance the goal</td><td>Move it to an establishing or aftermath position</td><td>Delete if it still has no task</td><td>Check whether a story gap appears; if none does, beauty alone is not a reason to keep it</td></tr>
<tr><td>Dialogue explains what the image already says</td><td>Keep the image and test removing the explanation</td><td>Replace the second explanation with a reaction</td><td>Watch without dialogue or subtitles and see whether the action remains clear</td></tr>
<tr><td>A reaction runs too long</td><td>Cut on the last frame where information changes</td><td>Let the first half belong to the previous shot and connect the second half to the next action</td><td>Compare frame by frame and confirm essential understanding time remains</td></tr>
<tr><td>Two shots lack a causal link</td><td>Reorder or bridge with eyeline and action</td><td>Use an existing reaction; list a pickup if information is still missing</td><td>Ask why the character acts without seeing the previous shot; continue revising if the answer is unclear</td></tr>
<tr><td>A deletion is uncertain</td><td>Build A/B versions that differ in one place</td><td>Ask someone outside the edit to retell both versions</td><td>Record which version reduces confusion, not which feels more sophisticated</td></tr>
</tbody></table></div>

<h2>Failures and fixes</h2>
<div class="table-scroll"><table class="data-table"><caption>Common rework and its causes</caption><thead><tr><th>Symptom</th><th>Actual cause</th><th>Fix</th></tr></thead><tbody>
<tr><td>A jump cut appears after deleting a repeated shot</td><td>The removed shot also carried screen direction or action continuity</td><td>Restore an establishing shot or bridge with eyeline and action; do not hide geography with a transition</td></tr>
<tr><td>Every shot is short but the film still drags</td><td>Informative shots were shortened while repeated information remained</td><td>Relabel shots by new information, remove repetition and explanation first, then discuss length</td></tr>
<tr><td>Music points, subtitles and dialogue drift after each change</td><td>Ripple deletion occurred on an unlocked sequence without checking linked clips</td><td>Duplicate the version, disable unnecessary links and recheck source timecodes against the reference</td></tr>
<tr><td>A clip stutters in the project but plays normally elsewhere</td><td>Lost proxies, cache problems or media format created a false pacing issue</td><td>Relink originals or rebuild proxies before judging action and cut points; record software and media versions</td></tr>
<tr><td>The ending is tighter but has no cost</td><td>Duration trimming removed the outcome and aftermath together</td><td>Keep the visible consequence of the choice and remove meaningless waiting before it</td></tr>
<tr><td>A note says "the second section has no feeling"</td><td>The problem is not located in time or tied to an information gap</td><td>Rewrite it as a timecode, what viewers do not understand and what must be added or removed</td></tr>
</tbody></table></div>

<figure data-media-id="post-rough-cut-deep-check">
  <img src="/images/diagrams/en/post-rough-cut-check-en.svg" width="1280" height="720" alt="The Rough Cut: Make the Film Work First — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "Situation", with "First action" as the first action and "How to verify" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Symptom / Actual cause / Fix". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "[ ]The one-sentence story has one protagonist, one main goal and one core obstacle." and note the date, conditions and observed result while running "Write the one-sentence story. State who wants what, what obstacle stands in the way and what they must do. Merge or remove competing goals b". If any of the three items does not match, return to step one and write down why.

<h2>Acceptance checklist</h2>
<ul>
<li>[ ]The one-sentence story has one protagonist, one main goal and one core obstacle.</li>
<li>[ ]Every retained shot has a stated information or causal function.</li>
<li>[ ]A viewer can retell what the protagonist wants, what blocks them and what happens.</li>
<li>[ ]Deletions and trims introduce no jump cuts, reversed geography or missing action.</li>
<li>[ ]Outcome and aftermath remain; the ending is not just a handsome empty shot.</li>
<li>[ ]A/B comparisons change one structural variable while sound and picture versions stay constant.</li>
<li>[ ]Every change records version, shot, source timecodes, new timecodes and reason.</li>
<li>[ ]Temporary music does not conceal structural problems, and proxies and originals play correctly.</li>
<li>[ ]Open issues are listed and the structural cut is not presented as a finished fine cut.</li>
</ul>

<h2>Reusable output</h2>
<p>Use the record template for each rough-cut round: write the one-sentence story and version conditions, then fill the before-and-after comparison, shot decisions and timecode log. Its checklist can be copied directly into a review meeting.</p>
<p><a href="../../../assets/templates/rough-cut-record.en.md" download>Download the rough-cut version and shot-removal record template (Markdown)</a></p>

<h2>Limits</h2>
<ul>
<li>"No meaningless shot longer than three seconds" is not a universal standard. The real test is whether information changes and viewers understand; action, observation and comic pauses need different treatment.</li>
<li>This page covers structural assembly and shot removal, not fine cutting, grading, mixing, subtitles or sound design. Return to the relevant page when space, eyeline or accessibility exceeds this scope.</li>
<li>The timecode example uses 25 fps non-drop-frame. At 23.976, 29.97 or another drop-frame setting, record the actual project standard rather than copying these seconds.</li>
<li>The article claims no client screening or on-machine editing rerun. The 57-second result comes from subtraction in the example, not proof that every film should reach that duration.</li>
<li>Official software documentation supports operational terminology and feature locations, not the superiority of an editing method. Community guidelines are not a creative-method source.</li>
</ul>
<p>For the cluster-level fine-cut judgement, read <a href="https://post.tvcn.org/en/article/fine-cut/">Fine Cut: Remove the Rough Edges</a>, then return here for structure.</p>
<!-- INTENT_SCOPE -->



<figure class="article-photo" data-media-id="photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134-400.webp 640w, /assets/media/derived/photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-yamaha-ns-10-monitor-at-audio-mix-house-studio-c-134-800.webp" alt="Licensed stock context photo related to The Rough Cut: Make the Film Work First (not a test of this page)" width="1280" height="853" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Rough Cut: Make the Film Work First. <span class="media-credit">Photo: Audio Mix House from United States · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-splice-vision-1" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-splice-vision-1-400.webp 640w, /assets/media/derived/photo-post-splice-vision-1-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-splice-vision-1-800.webp" alt="Licensed stock context photo related to The Rough Cut: Make the Film Work First (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: The Rough Cut: Make the Film Work First. <span class="media-credit">Photo: Sintegrity · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>


## Decision table

| Rough-cut check | Keep when | Action |
| --- | --- | --- |
| Clear spine | Removing it confuses the viewer | Keep and move earlier |
| Repeated info | Same point appears twice | Keep the more specific take |
| Slow pacing | Two beats add no new info | Merge or cut one |

<!-- SOURCES_START -->
Read [The Shot Sheet: Turn One Line into Eight Shootable Shots](https://story.tvcn.org/en/article/storyboard/) upstream, [Brand Film: Make Them Believe One Sentence](https://formats.tvcn.org/en/article/brand-film/) downstream and [Transitions: Mark Time, Do Not Hide It](https://post.tvcn.org/en/article/transitions/) sideways.

<h2>Sources and further reading</h2>
<ul>
<li>[S34] <a href="https://helpx.adobe.com/premiere-pro/user-guide.html">Adobe: Premiere Pro user guide</a> — Accessed 2026-11-28. Used to check timeline, sequence, trimming and ripple-editing terminology; not used to prove the shot-removal rules or example runtime.</li>
<li>[S60] <a href="https://support.apple.com/guide/final-cut-pro/welcome/mac">Apple: Final Cut Pro user guide</a> — Accessed 2026-11-28. Used to check project timeline and editing entry points; menus and linked-clip behavior still require version-specific review.</li>
<li>[S30] <a href="https://www.blackmagicdesign.com/products/davinciresolve">DaVinci Resolve: official documentation</a> — Accessed 2026-11-28. Used to check edit-page, proxy and timeline terminology; software feature descriptions are not evidence of audience response.</li>
</ul>
<!-- SOURCES_END -->
