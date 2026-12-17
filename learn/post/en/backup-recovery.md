---
id: post.assets.backup-recovery.en
site: post
type: article
lang: en
route_role: core
translation_key: post.assets.backup-recovery
translation_status: reviewed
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
diagram_caption: 'Watch "Follow 3-2-1: three copies, two media types, one" and "Restore
  one random file to another machine."; judge whether removing one shot makes the
  scene faster rather than muddier.'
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
---
<!-- DEEP_DIVE_START -->
<p>A backup is not done until a random file restores. Test recovery, not just copying.</p>
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="backup-recovery-core">
  <img src="/images/diagrams/en/backup-recovery.svg" alt="Structure diagram for Backup Recovery: Rehearse One Restore.">
  <figcaption>Watch "Follow 3-2-1: three copies, two media types, one" and "Restore one random file to another machine."; judge whether removing one shot makes the scene faster rather than muddier.</figcaption>
</figure>
<!-- DIAGRAM_END -->
<figure data-media-id="post-backup-recovery-deep-check">
  <img src="/images/diagrams/en/post-backup-recovery-check-en.svg" width="1280" height="720" alt="Backup Recovery: Rehearse One Restore three-step field check diagram">
  <figcaption>Compare these three checks before starting: Follow 3-2-1; Restore one random file to another machine. If any item is off, redo it before moving on.</figcaption>
</figure>

## Start with the answer

Task:Three copies: card/in-camera, on-set SSD and backup drive.

Conclusion:Backup is not finished when the copy ends; restore one random file to prove it.

<p><strong>Put 3-2-1 on the desk</strong></p>
<p>Three copies: card/in-camera, on-set SSD and backup drive. Two media types: SSD/HDD or LTO. One offsite: cloud or another building. RAID is not backup; it survives a dead drive, not deletion, ransomware or fire.</p><ol><li>Checksum the card copy before formatting. Do not wipe the card until two readable copies exist.</li><li>Power and carry the on-set SSD and backup drive separately; never in the same bag.</li><li>Check the backup log at wrap. Rerun a failed job immediately; do not wait until the studio.</li></ol>

<p><strong>Restore drill</strong></p>
<ol><li>Pick a random file, not the one just copied; restore it from the backup to another machine.</li><li>Open or relink it and confirm it plays and imports into the NLE. File size alone is not proof.</li><li>Log restore time, path and checksum; have a different person run the next drill.</li></ol><p>Drill quarterly, and at least once before a project delivery.</p>

<p><strong>Fake backups</strong></p>
<ol><li>RAID as backup: a second drive dies during rebuild and everything is gone. RAID is not version history.</li><li>Sync as backup: delete locally and the cloud deletes too. Sync is not backup.</li><li>Backing up only in the same building: fire or flood takes both. Offsite must be offsite.</li><li>Copying without checksums: a bad file passes silently until someone opens it.</li></ol>

<p><strong>Restore log</strong></p>
<p>Every drill logs date, random file, source drive, checksum, target machine, open result, duration and operator. A drill without an open result does not pass.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "Backup Recovery: Rehearse One Restore"; it does not replace CG Integration: Match Light, Shadow, Atmosphere, Cleanup: Remove the Mistake, Keep the Information, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Use 3-2-1: three copies, two media types, one offsite | This page only covers "Backup Recovery: Rehearse One Restore"; it does not replace CG Integration: Match Light, Shadow, Atmosphere, Cleanup: Remove the Mistake, Keep the Information, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Follow 3-2-1: three copies, two media types, one off-site | Do not copy without restoring; a failing drive does not warn you |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

<p>Use 3-2-1: three copies, two media types, one offsite. Restore one random file to another machine and open it.</p>

<ol><li>Follow 3-2-1: three copies, two media types, one off-site.</li><li>Restore one random file to another machine.</li><li>Open it, confirm playback or relink, and record the recovery time.</li></ol>

## Worked example

Conditions: Backup is not finished when the copy ends;

| Step | Operation | Observable result |
|---|---|---|
| 1 | Follow 3-2-1: three copies, two media types, one off-site | Three copies, two media types and one offsite copy are identifiable |
| 2 | Restore one random file to another machine | A random file restores on another machine and plays or relinks |
| 3 | Open it, confirm playback or relink, and record the recovery time | Restore time, steps and checksum are logged; another person can repeat it |

<!-- RECALC_CHECK -->
<p>Recalculation check: substitute the 1, 3, 2, 1, 2, 3 from the example back into the same formula to verify the result; if any input or unit price changes, recalculate on the same basis before comparing.</p>

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| This page only covers "Backup Recovery: Rehearse One Restore"; it does not replace CG Integration: Match Light, Shadow, Atmosphere, Cleanup: Remove the Mistake, Keep the Information, Composition: Tell the Eye Where to Look | Follow 3-2-1: three copies, two media types, one off-site. | Restore one random file to another machine. | Three copies, two media types and one offsite copy are identifiable |
| Do not copy without restoring; a failing drive does not warn you | Open it, confirm playback or relink, and record the recovery time | Check 1 is only staged ("Three copies, two media types, and one off-site copy can all be named | A random file restores on another machine and plays or relinks |
| Backup is not finished when the copy ends; | Three copies: card/in-camera, on-set SSD and backup drive. | Do not copy without restoring; a failing drive does not warn you | Restore time, steps and checksum are logged; another person can repeat it |

## Failure and fix

<p>Do not copy without restoring; a failing drive does not warn you.</p>

<p>Any one of these means stop and fix it before post:</p><ul><li><strong>1.</strong> Check 1 is only staged ("Three copies, two media types, and one off-site copy can all be named"); another camera position or location exposes it.</li><li><strong>2.</strong> Check 2 is left to post or a verbal explanation ("A random file restores on another machine and plays or relinks"); nothing on set can be rechecked.</li><li><strong>3.</strong> Do not copy without restoring; a failing drive does not warn you.</li></ul>

## Reusable output

<a href="../../assets/templates/backup-recovery-record.en.md" download>Download the Backup Recovery: Rehearse One Restore work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "This page only covers "Backup Recovery: Rehearse One Restore"; it does not replace CG Integration: Match Light, Shadow, Atmosphere, Cleanup: Remove the Mistake, Keep the Information, Composition: Tell the Eye Where to Look", with "Follow 3-2-1: three copies, two media types, one off-site." as the first action and "Three copies, two media types and one offsite copy are identifiable" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "" and note the date, conditions and observed result while running "Follow 3-2-1: three copies, two media types, one off-site.". If any of the three items does not match, return to step one and write down why.

## Check

<ul><li>Three copies, two media types and one offsite copy are identifiable; each has a checksum.</li><li>A random file restores on another machine and plays or relinks.</li><li>Restore time, steps and checksum are logged; another person can repeat it.</li><li>Two readable copies exist before card formatting; the backup log has no failed jobs.</li></ul>

<p>This page passes on three observable checks, not slogans:</p><ul><li><strong>1.</strong> Three copies, two media types, and one off-site copy can all be named.</li><li><strong>2.</strong> A random file restores on another machine and opens.</li><li><strong>3.</strong> Recovery time and steps are logged so the next test repeats them.</li></ul>

<ul><li>Three copies, two media types, and one off-site copy can all be named.</li><li>A random file restores on another machine and opens.</li><li>Recovery time and steps are logged so the next test repeats them.</li></ul>

## Extend

<p><strong>10-minute exercise:</strong> Take 30 seconds of footage and make an A/B, changing only "Follow 3-2-1: three copies, two media types, one". Note one timecode and one difference before keeping it.</p>





<figure class="article-photo" data-media-id="photo-post-seihav-arriving-storeb-03-color-grade" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-seihav-arriving-storeb-03-color-grade-400.webp 640w, /assets/media/derived/photo-post-seihav-arriving-storeb-03-color-grade-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-seihav-arriving-storeb-03-color-grade-800.webp" alt="Licensed stock context photo related to Backup Recovery: Rehearse One Restore (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Backup Recovery: Rehearse One Restore. <span class="media-credit">Photo: Marius Vassnes · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-post-oldanimationbuilding" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-post-oldanimationbuilding-400.webp 640w, /assets/media/derived/photo-post-oldanimationbuilding-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-post-oldanimationbuilding-800.webp" alt="Licensed stock context photo related to Backup Recovery: Rehearse One Restore (not a test of this page)" width="1280" height="960" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Backup Recovery: Rehearse One Restore. <span class="media-credit">Photo: Coolcaesar · CC BY SA 4.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Directing Debut: Protect Performance Before Coverage](https://story.tvcn.org/en/article/directing-debut/) upstream, [Live Encoding: Bitrate, Uplink, Backup](https://shoot.tvcn.org/en/article/live-encoding/) downstream and [Proxy and Cache: Do Not Fill the Drive First](https://post.tvcn.org/en/article/proxy-cache/) sideways.

## References and further reading

- [S70] [FFmpeg: Documentation](https://ffmpeg.org/documentation.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Fake backups" section against FFmpeg codec/muxing documentation, not a delivery spec; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261210112517/https://ffmpeg.org/documentation.html)
- [S35] [Avid: Resource Center](https://www.avid.com/resource-center) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "On set" section against Avid resource center, not an independent review; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215033628/https://www.avid.com/resource-center)
- [S29] [YouTube: Upload Encoding Specs](https://support.google.com/youtube/answer/1722171?hl=en) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Do this" section against YouTube upload encoding recommendations, not creative standards; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20261215065700/https://support.google.com/youtube/answer/1722171)
<!-- SOURCES_END -->

