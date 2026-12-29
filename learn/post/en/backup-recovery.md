---
id: post.assets.backup-recovery.en
site: post
type: article
lang: en
route_role: core
translation_key: post.assets.backup-recovery
translation_status: ai_edited
title: 'Backup Recovery: Rehearse One Restore'
summary: Backup is not finished when the copy ends; restore one random file to prove
 it.
slug: backup-recovery
aliases:
- backup-recovery
canonical_site: post
canonical_path: /en/article/backup-recovery/
status: published
diagram: /images/diagrams/en/backup-recovery.svg
diagram_alt: 'Structure diagram for Backup Recovery: Rehearse One Restore.'
diagram_caption: 'The diagram lays out Backup Recovery: Rehearse One Restore as a working sequence: first, Follow 3-2-1: three copies, two media types, one off-site; next, Restore one random file to another machine.'
difficulty: beginner
stage: field-note
format: handbook
authors:
- TVCN Post Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
depth: deep
deep_minutes: 9
related: [post.vfx.cg-integration, post.vfx.cleanup, shoot.camera.composition]
source_kind: sourced
sources:
- S70
- S35
- S29
- S61
content_type: practical-guide
formats: []
stages: ["delivery"]
---
<p>A backup is not done until a random file restores. Test recovery, not just copying.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="backup-recovery-core">
 <img src="/images/diagrams/en/backup-recovery.svg" alt="Structure diagram for Backup Recovery: Rehearse One Restore.">
 <figcaption>The diagram lays out Backup Recovery: Rehearse One Restore as a working sequence: first, Follow 3-2-1: three copies, two media types, one off-site; next, Restore one random file to another machine.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-backup-recovery-deep-check">
 <img src="/images/diagrams/en/post-backup-recovery-check-en.svg" width="1280" height="720" alt="Backup Recovery: Rehearse One Restore three-step field check diagram">
</figure>

## The timeline answer
<p><strong>Backup is not finished when the copy ends; restore one random file to prove it.</strong></p>

## Put 3-2-1 on the desk

<p>Three copies: card/in-camera, on-set SSD and backup drive. Two media types: SSD/HDD or LTO. One offsite: cloud or another building. RAID is not backup; it survives a dead drive, not deletion, ransomware or fire.</p><ol><li>Checksum the card copy before formatting. Do not wipe the card until two readable copies exist.</li><li>Power and carry the on-set SSD and backup drive separately; never in the same bag.</li><li>Check the backup log at wrap. Rerun a failed job immediately; do not wait until the studio.</li></ol>

## Restore drill

<ol><li>Pick a random file, not the one just copied; restore it from the backup to another machine.</li><li>Open or relink it and confirm it plays and imports into the NLE. File size alone is not proof.</li><li>Log restore time, path and checksum; have a different person run the next drill.</li></ol><p>Drill quarterly, and at least once before a project delivery.</p>

## Fake backups

<ol><li>RAID as backup: a second drive dies during rebuild and everything is gone. RAID is not version history.</li><li>Sync as backup: delete locally and the cloud deletes too. Sync is not backup.</li><li>Backing up only in the same building: fire or flood takes both. Offsite must be offsite.</li><li>Copying without checksums: a bad file passes silently until someone opens it.</li></ol>

## Restore log

<p>Every drill logs date, random file, source drive, checksum, target machine, open result, duration and operator. A drill without an open result does not pass.</p>

## Boundary

## Scope and limits

Do not copy without restoring; a failing drive does not warn you

## How to do it

<ol><li>Follow 3-2-1: three copies, two media types, one off-site.</li><li>Restore one random file to another machine.</li><li>Open it, confirm playback or relink, and record the recovery time.</li></ol>

## Worked example

<p>Sample dry run for "Backup Recovery: Rehearse One Restore" (illustrative only): (1) Follow 3-2-1: three copies, two media types, one off-site. (2) Restore one random file to another machine. (3) Open it, confirm playback or relink, and record the recovery time. Check Three copies, two media types and one offsite copy are identifiable; each has a checksum. If the check fails for "Backup Recovery: Rehearse One Restore", redo the related step rather than hiding the gap.</p>

## Reusable output

<a href="../../assets/templates/backup-recovery-record.en.md" download>Download the Backup Recovery: Rehearse One Restore work record (Markdown)</a>

## Check

| Check | Pass signal | Record |
|---|---|---|
| Check 1 | Three copies, two media types and one offsite copy are identifiable; each has a checksum. | Pass / fail, with date |
| Check 2 | A random file restores on another machine and plays or relinks. | Pass / fail, with date |
| Check 3 | Restore time, steps and checksum are logged; another person can repeat it. | Pass / fail, with date |
| Check 4 | Two readable copies exist before card formatting; the backup log has no failed jobs. | Pass / fail, with date |
| Check 5 | Three copies, two media types, and one off-site copy can all be named. | Pass / fail, with date |
| Check 6 | A random file restores on another machine and opens. | Pass / fail, with date |
| Check 7 | Recovery time and steps are logged so the next test repeats them. | Pass / fail, with date |

<!-- SOURCES_START -->
## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Fake backups" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check terminology and method against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check terminology and method against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)

<!-- SOURCES_END -->
