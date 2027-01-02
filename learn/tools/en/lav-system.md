---
id: tools.capability.lav-system.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.lav-system
translation_status: ai_edited
title: 'Wireless Lav: Frequency and Backup'
summary: Check frequency and interference, and record a backup track; the set gives
 no second chance.
slug: lav-system
aliases:
- lav-system
canonical_site: tools
canonical_path: /en/article/lav-system/
status: published
diagram: /images/diagrams/en/lav-system.svg
diagram_alt: 'Structure diagram for Wireless Lav: Frequency and Backup.'
diagram_caption: 'Wireless Lav: Frequency and Backup, shown as a working diagram: Scan for two minutes on arrival, pick a clean frequency and log it; re-scan when you move location; after that, Hide the transmitter at the lower back with the cable inside clothing; walk two steps and confirm no exposed cable or rustle.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.capability.led-panel, tools.capability.light-stand, shoot.camera.composition]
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
<p>In heavy RF, long range or many simultaneous speakers, wireless lav is not the only answer. Add a shotgun, recorder or wired backup; one wireless link is not insurance. This page splits "is the wireless reliable" into three checkable things: scan, hide and back up.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="lav-system-core">
 <img src="/images/diagrams/en/lav-system.svg" alt="Structure diagram for Wireless Lav: Frequency and Backup.">
 <figcaption>Wireless Lav: Frequency and Backup, shown as a working diagram: Scan for two minutes on arrival, pick a clean frequency and log it; re-scan when you move location; after that, Hide the transmitter at the lower back with the cable inside clothing; walk two steps and confirm no exposed cable or rustle.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## The practical answer
<p><strong>check frequency and interference, and record a backup track; the set gives no second chance. Rolling on the factory frequency means one interference hit ruins the whole line, and more power is not better — crowded city bands drop more often. A backup is not another box: it is a transmitter that records locally, a receiver you can monitor, and an independent track beside the main one.</strong></p>
<p>scan for two minutes and pick a clean band, hide the transmitter, then record a backup track — do all three before rolling.</p>

## Scope and limits

<ul><li>Rolling on the factory frequency; one interference hit ruins the whole line</li><li>Higher power is not stability; crowded bands drop more often</li><li>A dead battery or loose plug is worse than average sound</li><li>No pricing, warranty or firmware compatibility here</li></ul>

## How to do it

<ol><li>Scan for two minutes on arrival, pick a clean frequency and log it; re-scan when you move location.</li><li>Hide the transmitter at the lower back with the cable inside clothing; walk two steps and confirm no exposed cable or rustle.</li><li>Record a 32-bit backup track and confirm it works independently of the main one; check batteries and locking connectors before power-on.</li></ol>

## Worked example

Set-up: a TVCN composite drill, not a client case or lab test. 1 indoor walkthrough, 2 minutes of frequency scanning with 1 clean channel logged, 2 walking steps with the transmitter at the lower back, 1 main track plus 1 separate 32-bit backup, and 2 tracks played back after wrap.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Scan for 2 minutes on arrival and log 1 clean channel | The log holds 1 channel instead of the factory setting |
| 2 | Hide the transmitter at the lower back, run the cable inside clothing, walk 2 steps and make 2 checks | 0 exposed cable and 0 clothing rustle in 2 steps |
| 3 | Check the battery and the locking connector once each, then start the main track in 2 passes | 2 checks pass with 0 loose connectors |
| 4 | Record 1 separate 32-bit backup on the transmitter and play it back in 1 pass | The backup plays in 1 pass on its own with 0 empty files |
| 5 | Play back main and backup tracks after wrap and mark 1 interfered passage | Both of the 2 tracks stay intelligible and 1 passage can be patched from backup |

What goes wrong: if the interfered passage in step 5 is also broken on the backup, both paths shared 1 battery or 1 receiver. Use an independent battery and independent storage to make 1 new backup; "the transmitter is also recording" is not a backup.

Final decision: a logged clean channel, 0 exposed cable in 2 steps and 2 intelligible tracks; only when all 3 checks pass do you start shooting. If no clean channel is found, switch to wired or a shotgun.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| You rolled on the factory frequency and the whole line is interference | No scan; you hit a crowded local band | Scan for two minutes and switch to a clean band; re-scan at each location |
| The transmitter shows on camera and the cable hisses | Exposed transmitter and cable rubbing against clothing | Hide at the lower back, route and secure the cable inside; walk and check playback |
| The main track dropped a passage with nothing to patch | No backup track; one wireless link was treated as insurance | Enable onboard recording and a 32-bit backup that stands alone |
| The wireless died or the plug came loose midway | The battery was not changed and the connector not locked | Check batteries and locking connectors before power-on; carry spares |

## Why a backup is not just buying a second kit

Wireless fails suddenly — one interference hit, a dead battery or a loose connector can erase an entire line, and on set there is often no second take. A backup matters not because it sounds better but because an independent track exists when the main one dies: onboard transmitter recording, a 32-bit track or a shotgun all count. Keep this separate from "more power, more bands": those only lower the chance of a drop, while a backup is what you still have after one. The test for whether a wireless kit can go on set is simply whether that independent track is there.

## When not to use a wireless lav

In heavy RF, at long range or with many people speaking at once, one wireless link will not hold; add a shotgun or recorder, or go wired. For a fixed-camera interview, a wired lav also removes scanning, battery swaps and backup chores. One test: is the freedom of movement the wireless gives worth more than the risk of losing a line? If not, remove the risk with wired or a shotgun.

## Check

<ul><li>A two-minute scan was done on arrival and a clean frequency logged</li><li>Transmitter hidden at the lower back, cable inside, no exposed cable or rustle when walking</li><li>A 32-bit backup track exists beside the main one and works independently</li><li>Batteries and locking connectors checked before power-on</li><li>A judgement is made on whether wireless is worth it here (interference and range)</li></ul>

## Reusable output

<a href="../../assets/templates/lav-system-record.en.md" download>Download the Wireless Lav: Frequency and Backup work record (Markdown)</a>

The template has a condition sheet, a scan and placement log, failure attribution and an acceptance column. Record only observable facts, not spec labels.

## Limits

- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Scanning, placement and backup are three independent judgements; each has its own test here and one conclusion is not transferred to another.
- Local interference and regulations shift usable bands; acceptance is always on the target location's playback and delivery standard.

> Intent split: this page covers the practical details of "Wireless Lav: Frequency and Backup"; start with <a href="https://learn.tvcn.org/article/lav-hidden/">Lav Hiding: Collar, Hair, Tape</a> for the cluster-level judgement, then return here.

<figure class="article-audio"><audio controls preload="none" src="../../../assets/audio/en/tool-lav-system.en.mp3"></audio><figcaption>20-second audio demo: one check point and the most common failure. Transcript and steps are in the article.</figcaption></figure>

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
