---
id: tools.capability.nd-gel.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.nd-gel
translation_status: ai_edited
title: 'Lighting Gel: CTO, CTB, ND'
summary: 'Know CTO, CTB, and ND: warm, cool, and dim. The wrong gel changes the whole
 set.'
slug: nd-gel
aliases:
- nd-gel
canonical_site: tools
canonical_path: /en/article/nd-gel/
status: published
diagram: /images/diagrams/en/nd-gel.svg
diagram_alt: 'Structure diagram for Lighting Gel: CTO, CTB, ND.'
diagram_caption: 'Follow the arrows for Lighting Gel: CTO, CTB, ND: begin with Label every gel with its name and strength; do not judge by colour; move on to Daylight too blue: add 1/4 CTO. Tungsten too warm: add 1/4 CTB. Add a quarter at a time and shoot to read colour.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.night-practical, tools.capability.nle-compare, shoot.camera.nd-filter]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>For precise, repeatable light reduction, use lens ND or electronic ND, not a guess with a gel. Gels are for colour and atmosphere, not measurement. This page turns "which gel, where" into three observable checks.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="nd-gel-core">
 <img src="/images/diagrams/en/nd-gel.svg" alt="Structure diagram for Lighting Gel: CTO, CTB, ND.">
 <figcaption>Follow the arrows for Lighting Gel: CTO, CTB, ND: begin with Label every gel with its name and strength; do not judge by colour; move on to Daylight too blue: add 1/4 CTO. Tungsten too warm: add 1/4 CTB. Add a quarter at a time and shoot to read colour.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="buy-monitor-hdr-core">
 <img src="/images/diagrams/en/buy-monitor-hdr.svg" width="1280" height="720" alt="Comparison diagram of Lighting Gel: CTO, CTB, ND and Buying an HDR Monitor: Verify Five Separate Jobs.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/buy-monitor-hdr/">Buying an HDR Monitor: Verify Five Separate Jobs</a>: check whether Peak brightness cannot replace purpose, then verify Know CTO, CTB, and ND: warm, cool, and dim here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Before you fill it in
<p><strong>know CTO, CTB and ND — warm, cool and dim; the wrong gel changes the whole set. Do not sort gels by eye; in the dark CTO and ND both look orange, so use the label. For precise dimming use lens ND; gels belong to colour temperature and atmosphere.</strong></p>
<p>label every gel with name and strength, shoot one frame with CTO on the window and CTB on the lamp, compare colour before and after ND, then decide whether the gel stays on.</p>

## Scope and limits

<ul><li>Sorting by eye; CTO and ND both look orange in the dark</li><li>Adding too much at once is hard to undo; add a quarter at a time</li><li>Gels melt too close to the lamp; stacking shifts colour and softens detail</li><li>No brands, pricing or unit-level QC here</li></ul>

## How to do it

<ol><li>Label every gel with its name and strength; do not judge by colour.</li><li>Daylight too blue: add 1/4 CTO. Tungsten too warm: add 1/4 CTB. Add a quarter at a time and shoot to read colour.</li><li>ND dims without shifting colour; put it on the lens or window, not against the colour gel. For deep cuts use one strong ND, not three weak ones.</li><li>White-balance and check white paper and skin, not the lamp; green cast or vignette means remove a layer.</li></ol>

## Worked example

Set-up: a TVCN composite drill, not a client case or lab test. 1 window and 1 lamp in a mixed scene, with CTO, CTB and ND gels; add 1/4 strength at a time, stack at most 2 layers and shoot 1 frame per step.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Label CTO, CTB and ND with 1 name and strength tag each | 3 gel types are told apart by label in 1 check, with 0 guesses by colour |
| 2 | Add 1/4 CTO on the window and 1/4 CTB on the lamp, shoot 1 frame each | 2 samples show the expected direction in 2 checks |
| 3 | Shoot white paper before and after ND in 2 frames and read the colour temperature | 0 colour change and 1 brightness change across 2 frames |
| 4 | If more than 2 layers are needed, switch to 1 strong ND | Layers drop below 2 in 1 pass with 0 green cast and 0 vignette |
| 5 | Keep the gel 2 cm from the lamp and shoot 1 frame | 0 melted edges in 1 frame and detail stays usable |

What goes wrong: if skin turns too yellow in step 2, too much gel was added at once. Step back to 1/4 and shoot 1 more frame after white balance; do not stack more gel.
Final decision: keep the smallest combination that hits the target with 2 layers or fewer, 0 cast and 0 vignette; more than 2 layers means 1 strong ND.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| The wrong gel went on and the whole set shifted colour | Gels were sorted by eye; CTO and ND look alike in the dark | Label each gel with name and strength and go by labels |
| Too much gel at once left skin yellow and unrecoverable | Correction was not built up a quarter at a time | Drop back to a quarter and re-shoot; judge skin after white balance |
| Three ND layers added cast and vignette | Stacking introduced colour shift and corner falloff | Use one strong ND or move it to the lens |
| A gel melted against the lamp | It was too close with no heat distance | Use a gel frame and pull it back; set LED colour and brightness first |

## Why a gel is not a measuring tool

CTO/CTB correct colour temperature and ND lowers brightness — different dimensions. A gel's stated strength is nominal; the real result also depends on the lamp's spectrum, distance and angle. Using a lamp gel for "precise dimming" means using a ruler that drifts with conditions. Precise, repeatable dimming belongs to lens ND or electronic ND. Gels belong where their imprecision becomes style: colour temperature and atmosphere. Separate the two jobs and you will never ask a gel to solve an exposure problem it cannot.

## When not to use gels

When exposure must be controlled precisely and repeatably, or the lamp itself can set colour temperature and brightness accurately, a gel is an extra link in the chain — one more risk of cast or melting. Use lens ND for exposure and the lamp's controls for colour; the flow is shorter and more reliable. One test: is the atmosphere the gel adds worth more than the cast and layer management it introduces? If not, leave it off.

## Check

<ul><li>CTO and CTB each have a comparable colour-temperature sample</li><li>ND changes brightness without shifting colour temperature</li><li>Each gel carries a name and strength label, readable in the dark</li><li>No more than two layers, with no green cast or vignette</li><li>A heat gap is kept between the gel and the lamp</li></ul>

## Reusable output

<a href="../../assets/templates/nd-gel-record.en.md" download>Download the Lighting Gel: CTO, CTB, ND work record (Markdown)</a>

The template has a gel inventory, colour and brightness samples, failure attribution and an acceptance column. Record only observable facts, not style labels.

## Limits

- No brands, pricing, mount compatibility or unit-level QC; check official specs and rental-house tests.
- Colour temperature, dimming and heat are three independent judgements; each has its own test here and one conclusion is not transferred to another.
- Lamp type and environment shift gel behaviour; acceptance is always on the target set's white balance and skin playback.

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
