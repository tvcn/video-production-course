---
id: tools.guide.crew-management.en
site: tools
type: article
lang: en
route_role: support
translation_key: tools.guide.crew-management
translation_status: reviewed
title: 'Crew Management: Call Sheet, Sign-In, Wrap, and Ownership'
summary: Crew management is not sending a call sheet. It makes everyone know the day, the owner of each risk, and when they can leave. Call sheet, sign-in, and wrap report make a project controllable.
slug: crew-management
aliases:
- crew-management
canonical_site: tools
canonical_path: /en/article/crew-management/
status: published
diagram: /images/diagrams/en/crew-management.svg
diagram_alt: Crew-management three-sheet diagram
diagram_caption: 'Diagram: each sheet has one owner. The call sheet is the day''s only version, not a notification.'
difficulty: intermediate
stage: handbook
format: workflow
authors:
- TVCN Tools Desk
last_verified: '2026-11-29'
review_due: '2027-05-29'
sources:
- S41
- S22
test_context: 'Review setup: Windows 11 workstation + iPhone 13, Chrome 131; bodies/lenses checked against public specs and short samples, not lab instruments.'
known_failures: 'Known failures: grey-channel firmware/warranty vary; samples do not prove retail units; prices and stock expire.'
verified: 2026-11-22
depth: deep
deep_minutes: 9
related: [tools.capability.davinci-node, tools.deep.deep-ai-toolchain, shoot.camera.composition]
source_kind: sourced
---
<!-- DEEP_DIVE_START -->
<!-- DIAGRAM_START -->
<h2>Diagram</h2>
<figure data-media-id="crew-management-core">
  <img src="/images/diagrams/en/crew-management.svg" alt="Crew-management three-sheet diagram">
  <figcaption>Diagram: each sheet has one owner. The call sheet is the day's only version, not a notification.</figcaption>
</figure>
<!-- DIAGRAM_END -->

## Start with the answer

Task:Follow the order and keep a checkable record at each step

Conclusion:Crew management is not sending a call sheet. It makes everyone know the day, the owner of each risk, and when they can leave. Call sheet, sign-in, and wrap report make a project controllable.

<p><strong>Steps to run</strong></p>
1. Call sheet 24 hours ahead with address, contact, hospital, weather backup
2. Every risk has a name and backup
3. Key roles have backups
4. Sign-in records insurance status
5. Change form names affected shots and approver
6. Two backups and a gear count on wrap day

Follow the order and keep a checkable record at each step. Stop at a failed step instead of covering it with a later explanation.

<p><strong>Call sheet: one page decides the day</strong></p>
<p>A call sheet includes call time, address, contact, parking, meals, nearest hospital, weather backup, and each department's call time. Do not write "everyone at 8"; camera, lighting, and makeup need different calls, and one time makes everyone wait.</p><p>Send it 24 hours ahead. Changes go out as a new version at least an hour ahead with "this version governs" in the message. Verbal changes do not count; the set runs on the latest sheet.</p>

<p><strong>Roles and ownership: every risk gets a person</strong></p>
<p>List risks: power, fire, height, traffic, weather, minors, animals, gear damage. Each gets an owner and a backup. The owner is not "everyone"; it is the person who can call a stop.</p><p>Key roles need backups: camera, sound, lighting, producing. A role without a backup is a single point of failure; one illness stops the project.</p>

<p><strong>Sign-in, communication, and changes</strong></p>
<p>Sign-in is not paperwork; it confirms who is on site, who is insured, and who can travel. The sheet lists name, role, phone, arrival, and insurance. A last-minute joiner signs in before entering set.</p><p>Changes go through a small form: who asked, what changes, which shots are affected, who approved. Do not "just grab one more" on set; grabbed shots usually lack light, sound, and clearance.</p>

<p><strong>Wrap: backup, clear, report</strong></p>
<p>Before wrap: confirm media backup, restore the location, and count gear. Backup is not "tomorrow"; two copies must exist that day. Restoration includes props, trash, and keys; gear count follows the rental list.</p><p>The wrap report states what was shot, what was missed, what is needed tomorrow, and any injury/damage/overtime. Send it to producer and director, not the whole crew; the crew only needs tomorrow's call.</p>

<p><strong>Boundary</strong></p>
<p>This page only covers "Crew Management: Call Sheet, Sign-In, Wrap, and Ownership"; it does not replace DaVinci Nodes: Nodes Are Not Filters, AI toolchain: generation, voice, render, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here.</p>

## Conditions

| Input or condition | Where to confirm | Not applicable / common error |
|---|---|---|
| Core use | Summary and field note: Confirm gear, scene and accepta… | This page only covers "Crew Management: Call Sheet, Sign-In, Wrap, and Ownership"; it does not replace DaVinci Nodes: Nodes Are Not Filters, AI toolchain: generation, voice, render, Composition: Tell the Eye Where to Look. When the problem belongs to one of those pages, use that page instead of adding more parameters here. |
| Field conditions | Field practice: Call sheet 24 hours ahead with address, contact, hospital, weather backup | Conclusions may fail when conditions change |
| Source boundary | Source block and original links | The note covers listed conditions only, not a lab test |

## Do this

Call sheet 24 hours ahead with address, contact, hospital, weather backup

## Worked example

Reproduce once with this page's object: Call sheet 24 hours ahead with address, contact, hospital, weather backup

Recompute: send the call sheet 24 hours ahead, log 7:30 call, 8:30 roll and 10:40 move, and keep 1 copy of the weather backup for the day.

## Decision table

| Situation | Preferred action | Alternative | Verification |
|---|---|---|---|
| The call sheet just says "all at 8" and everyone waits on each other | Write a separate call time per role and send it 24 hours ahead | Name a person and a backup for every risk | Camera, lighting, makeup and talent arrive at their own times with no idle waiting |
| Someone drops out and nobody knows who covers | Keep backups for key roles and log insurance status on the sign-in sheet | The change sheet states affected shots and who approved | Any key role can be covered immediately by a backup |
| The call sheet changed verbally and versions are confused | Issue a new sheet an hour ahead and state "use the latest version" in the group | The fix is not overtime; it is a staggered call — camera 7:30 | Only the latest sheet is used and the wrap report matches the day's changes |

## Failure and fix

<p>A six-person cafe shoot called everyone at 8. Camera arrived at 8 with no lights; makeup arrived at 8 with no actor; the actor came at 8:30; the cafe opened at 9. Everyone waited and the first shot rolled at 10:40. Twelve shots were planned, seven were captured.</p><p>The fix is not overtime; it is a staggered call: camera 7:30, lighting 7:30, makeup 8:30, cast 9:00, first shot 9:30. A call sheet is not a notification; it minimizes waiting.</p>

## Reusable output

<a href="../../assets/templates/crew-management-record.en.md" download>Download the Crew Management: Call Sheet, Sign-In, Wrap, and Ownership work record (Markdown)</a>

The template has a condition sheet, step log, failure attribution and acceptance column. Record only observable facts.

<figure data-media-id="tools-crew-management-deep-check">
  <img src="/images/diagrams/en/tools-crew-management-check-en.svg" width="1280" height="720" alt="TVCN explanatory diagram — three-step field check diagram">
  <figcaption>Compare these three checks before starting: check the inputs, run the steps and record the result. If any item is off, redo it before moving on.</figcaption>
</figure>

## Deep read: limits and re-check

Before using the steps above in the field, confirm they still hold. Go through the conditions section item by item; if duration, crew size, gear specification or material count changes, put the new values back into the worked example and recalculate instead of reusing the old verdict.

The first decision-table row describes "The call sheet just says "all at 8" and everyone waits on each other", with "Write a separate call time per role and send it 24 hours ahead" as the first action and "Camera, lighting, makeup and talent arrive at their own times with no idle waiting" as the check. If what you observe differs from that row, stop at the check and record the gap in the template before continuing.

The typical failure on this page is "Skipping the input and scope check in step one and going straight to execution". Treat it as a pre-start check rather than a post-delivery repair. For acceptance, start with "Call sheet 24 hours ahead with address, contact, hospital, weather backup." and note the date, conditions and observed result while running "Call sheet 24 hours ahead with address, contact, hospital, weather backup.". If any of the three items does not match, return to step one and write down why.

## Check

<p>Crew management usually sits in the producer fee: small ¥1,000–3,000/day, mid ¥3,000–8,000/day, large ¥8,000–20,000/day. Skipping production usually doubles the shoot day.</p>

<ul><li>Call sheet 24 hours ahead with address, contact, hospital, weather backup.</li><li>Every risk has a name and backup.</li><li>Key roles have backups.</li><li>Sign-in records insurance status.</li><li>Change form names affected shots and approver.</li><li>Two backups and a gear count on wrap day.</li></ul>



<figure class="article-photo" data-media-id="photo-tools-sports-broadcasting-camp-aug-2018-482a7150-434408226" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7150-434408226-400.webp 640w, /assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7150-434408226-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-sports-broadcasting-camp-aug-2018-482a7150-434408226-800.webp" alt="Licensed stock context photo related to Crew Management: Call Sheet, Sign-In, Wrap, and Ownership (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Crew Management: Call Sheet, Sign-In, Wrap, and Ownership. <span class="media-credit">Photo: Moody College of Communication from Austin, USA · CC BY SA 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<figure class="article-photo" data-media-id="photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-2" data-image-nature="licensed-photo">
<picture><source type="image/webp" srcset="/assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-2-400.webp 640w, /assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-2-800.webp 1280w" sizes="(max-width: 760px) 100vw, 720px"><img src="/assets/media/derived/photo-tools-blackmagic-design-pocket-cinema-camera-4k-491404-2-800.webp" alt="Licensed stock context photo related to Crew Management: Call Sheet, Sign-In, Wrap, and Ownership (not a test of this page)" width="1280" height="854" loading="lazy" decoding="async" style="width:100%;height:auto"></picture>
<figcaption>Stock/documentary context photo, not a test of this page: Crew Management: Call Sheet, Sign-In, Wrap, and Ownership. <span class="media-credit">Photo: Dennis Dudda · CC BY 2.0 · Wikimedia Commons · Licence and source: <a href="https://tvcn.org/en/image-credits/">Image credits</a></span></figcaption>
</figure>

<!-- SOURCES_START -->
Read [Producing & Management](https://tvcn.org/en/article/path-producing/) upstream, [Asset management: structure, proxies, versions](https://post.tvcn.org/en/article/deep-asset-management/) downstream and [Gear Maintenance: Before Call, After Wrap, In Storage](https://tools.tvcn.org/en/article/deep-camera-maintenance/) sideways.

## References and further reading

- [S41] [WGA: Contract and Credit Resources](https://www.wga.org/) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Call sheet: one page decides the day" section against WGA contract and credit resources, not Chinese employment law; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · No public snapshot (checked 2026-12-16)
- [S22] [NPC: Civil Code](http://www.npc.gov.cn/npc/c2/c30834/202006/t20200602_306457.html) — Accessed 2026-11-26. Used to check the terminology/method/rule in the "Roles and ownership: every risk gets a person" section against China's Civil Code, not industry custom; it does not verify numbers, model choices or on-set conclusions derived from this page, and is not a substitute for a test. · [Archived snapshot](https://web.archive.org/web/20250419055803/http://www.npc.gov.cn/npc/c2/c30834/202006/t20200602_306457.html)
<!-- SOURCES_END -->

