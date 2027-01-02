---
id: tools.capability.nas.en
site: tools
type: tool
lang: en
route_role: core
translation_key: tools.capability.nas
translation_status: ai_edited
title: 'NAS: Shared Storage, Shared Rules'
summary: NAS shares media, so set naming, permissions, and trash rules first; otherwise
 sharing means overwriting.
slug: nas
aliases:
- nas
canonical_site: tools
canonical_path: /en/article/nas/
status: published
diagram: /images/diagrams/en/nas.svg
diagram_alt: 'Structure diagram for NAS: Shared Storage, Shared Rules.'
diagram_caption: 'This figure maps NAS: Shared Storage, Shared Rules in order — Create user groups by project: editors read/write, clients read-only; remove departing staff the same day; then Enable the recycle bin and snapshots (7–30 days); check a snapshot before deleting; never empty the bin directly.'
difficulty: beginner
stage: deep-guide
depth: deep
deep_minutes: 5
format: deep-guide
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
related: [tools.tutorial.nd-calculate, tools.calculator.nd-calculator, shoot.camera.composition]
source_kind: experience
content_type: practical-guide
formats: []
stages: ["generation", "delivery"]
evidence_status: working-note
tested: false
editorial_status: downgraded
editorial_action_date: 2027-01-02
editorial_role: tool-card
---
<p>For one person and one project, power and management cost exceed a direct SSD. Do not buy complex storage early for a "team" feeling. This page splits "is sharing safe" into three checkable things: permissions, conflicts and backup.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="nas-core">
 <img src="/images/diagrams/en/nas.svg" alt="Structure diagram for NAS: Shared Storage, Shared Rules.">
 <figcaption>This figure maps NAS: Shared Storage, Shared Rules in order — Create user groups by project: editors read/write, clients read-only; remove departing staff the same day; then Enable the recycle bin and snapshots (7–30 days); check a snapshot before deleting; never empty the bin directly.</figcaption>
</figure>

<figure class="article-diagram" data-media-id="storage-core">
 <img src="/images/diagrams/en/storage.svg" width="1280" height="720" alt="Comparison diagram of NAS: Shared Storage, Shared Rules and Media Management: Back Up Today, Name for Finding.">
 <figcaption>Compare <a href="https://learn.tvcn.org/en/article/storage/">Media Management: Back Up Today, Name for Finding</a>: check whether A card is copied to a work drive, then verify NAS shares media here; if the two do not match, return to the source record.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Before you fill it in
<p><strong>NAS shares media, but naming, permissions and trash rules come first — otherwise sharing means overwriting. NAS solves sharing and versions, not backup: fire, accidental deletion and ransomware will take every copy on it. Add at least one offline drive and one offsite copy, and restore a version from a snapshot before calling it a backup.</strong></p>
<p>create user groups and read-only permissions, enable the recycle bin and snapshots, have two people write the same file to test conflict, then unplug the NAS to confirm an offline copy.</p>

## Scope and limits

<ul><li>Everyone read-write; two simultaneous edits erase the version</li><li>Emptying the bin or deleting without checking a snapshot loses the file</li><li>A single-drive NAS is not backup; gigabit suits proxies only</li><li>No pricing, firmware compatibility or unit-level QC here</li></ul>

## How to do it

<ol><li>Create user groups by project: editors read/write, clients read-only; remove departing staff the same day.</li><li>Enable the recycle bin and snapshots (7–30 days); check a snapshot before deleting; never empty the bin directly.</li><li>Have two people write the same file at once and see whether a conflict warning or lock appears.</li><li>Restore a version from last week from a snapshot; unplug the NAS and confirm an offline copy still opens.</li></ol>

## Worked example

Set-up: a TVCN composite drill, not a client case or lab test. A 3-person team with 2 editors and 1 client, 1 NAS with 2 mirrored disks, 30-day snapshots and 1 offline drive; 2 people write 1 file at once and power is unplugged in 1 check.

| Step | Input and action | Observable result |
|---|---|---|
| 1 | Create 3 accounts: 2 editors read/write, 1 client read-only, and keep 1 permission table | 3 roles are visible in 2 checks and the client has 0 write permissions |
| 2 | Enable the bin and 30-day snapshots, delete 1 test file and recover it | 1 file returns from the bin and 30 days of snapshots are active |
| 3 | Have 2 people write the same file at once and watch for 1 conflict warning | 1 conflict warning or lock appears with 0 silent overwrites in 2 checks |
| 4 | Restore 1 version from a snapshot 7 days old | 1 old version opens with content matching the record |
| 5 | Unplug the NAS in 1 check and open media on the offline drive | 1 offline copy is readable with 0 dependence on the NAS |
| 6 | Check the 2-disk mirror and rehearse 1 failed-disk rebuild | 2 disks mirror correctly and 1 rebuild finishes |

What goes wrong: if step 3 shows no conflict when 2 people write 1 file, write access is too broad. Revoke the extra write permissions and retest in 1 pass; do not leave it for later.
Final decision: all 5 checks, permissions, bin, conflict, snapshot and offline copy, must pass before the NAS serves as a collaboration drive; fix any failing item first.

## Failure and fix

| Symptom | Real cause | Fix |
|---|---|---|
| Two people edited one file and one set of changes vanished | Everyone had write access with no permission or conflict mechanism | Remove unnecessary write access by role and enable conflict warnings or locking |
| A file was deleted and even the bin is empty | Snapshots were off, or the bin was emptied directly | Enable 7–30 day snapshots and check them before deleting |
| A drive failed and RAID did not rebuild | No rebuild drill was ever done; RAID was treated as backup | Practise failed-drive rebuilds regularly and keep an offline copy |
| Unplugging the NAS took all the media offline | The collaboration drive was the only storage | Add an offline drive and an offsite copy, then verify it opens unplugged |

## Why a NAS is not a backup

Sharing and backup are two different jobs. A NAS lets many people access the same file and keep versions, but fire, accidental deletion and ransomware will take every copy on it at once — including the mirror in RAID. Backup means another copy in another place: a powered-off offline drive, an offsite copy, and snapshots that can actually be restored. The test is blunt: unplug the NAS and can you still open the media? If yes, you have a backup; if not, you have put all your eggs in a more expensive basket.

## When not to use a NAS

For one person, one project and a modest amount of media, a NAS costs more in power, management and maintenance than a directly attached SSD. Copy a drive or use a cloud link when someone needs the media. One test: is the time saved by team collaboration worth more than the time spent setting up the NAS, managing permissions and doing backups? If not, keep the flow simple with an SSD.

## Check

<ul><li>User groups and read-only permissions are set, not open write for all</li><li>The recycle bin is on and deleted files are recoverable</li><li>A two-writer test produces a conflict warning or lock</li><li>A random version from last week restores from a snapshot</li><li>An offline copy opens with the NAS unplugged</li></ul>

## Reusable output

<a href="../../assets/templates/nas-record.en.md" download>Download the NAS: Shared Storage, Shared Rules work record (Markdown)</a>

The template has a permission sheet, conflict and restore logs, failure attribution and an acceptance column. Record only observable facts, not spec labels.

## Limits

- No pricing, warranty, firmware compatibility or unit-level QC; check official specs, rental-house tests and return terms.
- Permissions, recovery and backup are three independent judgements; each has its own test here and one conclusion is not transferred to another.
- Team size and network conditions shift the thresholds; acceptance is always on the target project's real collaboration and restore drill.

> Intent split: this page covers the practical details of "NAS: Shared Storage, Shared Rules"; start with <a href="https://learn.tvcn.org/article/buy-storage/">Buying Project Storage: Speed, Capacity, and Backup</a> for the cluster-level judgement, then return here.

<!-- SOURCES_START -->
**Working note, not a lab report.** TVCN editors compiled this page from public tutorials and production experience; it has no independent test data behind it. In practice, tool specs, prices, regional availability and software versions change over time, so treat the numbers as starting points.

**Check it yourself before you commit.** Run the steps once with your own camera, software version and location, and keep a 30-second to 2-minute sample. If the result differs, trust your own record and change one variable at a time.

<!-- SOURCES_END -->
