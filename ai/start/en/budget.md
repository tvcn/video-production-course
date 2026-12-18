---
related: [ai.start-client-brief.en, ai.start-rights-clearance.en, ai.start-route.en]
price_checked: '2026-12-18'
price_review_due: '2027-01-01'
title: "Hardware and budget: cloud, local or hybrid"
summary: "Do not budget by GPU price. Budget by usable finished seconds: generation × retries + voice + music + edit + subscriptions + electricity. This page gives three configurations and a payback formula."
lang: en
slug: "start-budget"
section: "start"
type: "ai"
level: "intermediate"
deep_minutes: 21
diagram: ""
license: "CC BY-SA 4.0"
source_url: "https://ai.tvcn.org/en/start/budget/"
legacy_path: "/en/start/budget/"
translation_key: "ai.start-budget"
hero_eyebrow: "Start here / Decision page"
updated: 2026-12-18
review_due: '2027-06-18'
source_kind: sourced
last_verified: '2026-12-18'
task: {"Output":"A budget sheet: cloud spend, hardware, electricity, subscriptions, time, payback period.","Time":"30–60 minutes","Cost":"¥0 (calculation only)","Level":"Beginner","Not for":"You want a GPU to make video free. Hardware swaps per-second billing for electricity and time, not zero cost."}
meta: ["Decision page","TVCN AI Desk","Edited 2026-12-18"]
---
## Usable-second cost, not generation price

A platform price of ¥0.5/second is not your finished cost. You generate three takes to pick one, retry, add voice, edit, and spend time selecting. The number that matters is total spend divided by seconds that actually reach the cut.

Example: a 90s drama at ¥0.80/second, 2.5 retries: 90 × 0.80 × 2.5 = ¥180. Add voice ¥30, music/SFX ¥20, edit 3h × ¥50 = ¥150; total about ¥380 per episode.

| Cost line | How to calculate | Easy to miss |
| --- | --- | --- |
| Generation | Finished seconds × price × retry factor | Failed takes, queue time |
| Voice | Characters / 1k price, or subscription | Clone consent, re-records |
| Music / SFX | Subscription or track license | Commercial rights, platform claims |
| Edit | Hours × rate | Selects, captions, revisions |
| Hardware | GPU + RAM + SSD + PSU, amortized 24 months | Electricity, depreciation |
| Subscriptions | Fixed monthly, charged even if unused | Annual lock-in, auto-renew |

## Budget calculator: change the retry factor

| 输入项 | 默认值 |
| --- | --- |
| Finished seconds / video | 90 |
| Price per second (CNY) | 0.80 |
| Retry factor | 2.5 |
| Voice cost / video | 30 |
| Music & SFX / video | 20 |
| Edit hours / video | 3 |
| Edit rate / hour | 50 |
| Videos / month | 4 |

Generation

¥180

Total per video

¥380

Usable cost / second

¥4.22

Monthly total

¥1,520

12-month total

¥18,240

A public-price model, not an account bill. Change the price and retry factor; failed takes and taxes can move the real number.

## Three configurations: what runs, what does not

These are 2026-11 local thresholds. The same GPU changes with model, quantization and resolution; write the test config. Without 16GB VRAM, do not expect stable local 1080p.

| Config | Runs | Barely runs | Do not expect |
| --- | --- | --- | --- |
| 8GB VRAM | SDXL images, Wan 2.2 5B 480/720p short clips | Hunyuan 1.5 low-res/quantized | 14B, LTX 22B, local H3 2K |
| 16GB VRAM | Wan 2.2 5B stable, SDXL/FLUX FP8, Hunyuan 1.5 | Wan 14B quantized, LTX quantized | 4K, 30s batch |
| 24GB VRAM | Wan 14B, Hunyuan 1.5, local H3 768p, LTX quantized | LTX 4K short clips, batch | Local H3 2K, complex direction |
| 32GB+ | Parallel models, LTX 4K, longer batches | Local 2K upscale | ‘Replacing cloud’ blindly |

## Payback formula and two examples

Local payback (months) = (GPU + RAM + SSD + PSU + electricity) / monthly cloud spend. The denominator is what you would actually spend, not what you imagine.

A: 40 × 15s clips/month at ¥3 = ¥120/month. An ¥8,000 16GB card takes 66 months, before electricity. B: 200 × 5s drafts + 20 finals at ¥500/month; local drafts cut cloud to ¥200, payback about 40 months. Local rarely pays back for occasional work.

> Price learning time at ¥50/hour. First local setup is often 8–12 hours, or ¥400–600 before you render a frame.

## Buying order: account first, GPU second

Run one 15s clip on a free tier or the lowest subscription before buying a card. You may discover you do not enjoy video, or that an editor’s AI tools are enough. The GPU-first buyer often ends up with a second router on the desk.

If you do go local: VRAM first, 16GB is the entry line, 24GB is comfortable; 32GB RAM minimum, 64GB for video; keep 200GB free for models and cache.

## Public price audit, not an account bill

This page uses public list prices and published limits. It is not a logged-in account statement: free-tier quotas, regional taxes, queue priority and failed generations can change the real bill. Record the read date and recheck before purchase.

| Item | Public reference | What to verify yourself |
| --- | --- | --- |
| H3 / MiniMax | Per-second pricing and token/credit rules on the official pricing page | Login quota, failed-take charge, 2K availability |
| Seedance | Per-second / credit pricing on the official product page | Queue, native audio, 30s access |
| Kling | Plan and credit pricing on the official pricing page | 4K access, retry policy, regional tax |
| Runway | Plan credits and seat rules | Credit burn per second, watermark |
| HeyGen / Hedra | Plan minutes and avatar limits | Commercial use, extra minutes |
| Local | GPU price + electricity + your hourly rate | Actual tokens/second, fan noise, failure rate |

## Prerequisites

- Your route card from [/en/start/route/](route.md) .
- Planned videos per month, seconds per video, and retry count.
- Local candidate: GPU, VRAM, RAM, SSD, PSU.
- Cloud candidate: current public prices with a read date.

## Steps

1. Fill monthly videos, seconds and retries to get monthly generated seconds.
2. Use public per-second prices and a 2.5 retry factor.
3. Add voice, music, edit and subscriptions.
4. Write the local configuration and amortize hardware over 24 months.
5. Estimate electricity from full-system watts × hours × rate.
6. Run the payback formula; if over 24 months, delay the GPU.
7. Add learning time to the first-year cost.
8. Stress test: 4 retries and a 30% price increase.
9. Save the sheet; recheck in three months, do not edit the old sheet.

## Copy-ready prompts / settings

**Budget formulas (copy to a sheet)**

```text
Cost per finished clip = finished seconds × price per second × retry factor + voice + music/SFX + edit hours × rate
Local payback (months) = (GPU + RAM + SSD + PSU + first-year electricity) / monthly cloud spend
Usable-second cost = total spend / seconds that reach the cut
```

## Checks

- The budget includes a retry factor, not one successful take.
- Local config names VRAM, RAM, SSD and PSU, not only the GPU.
- Cloud spend includes subscriptions/credits, not only per-second.
- Electricity and learning time are included.
- Payback over 24 months is marked ‘delay the GPU’.
- Price read date is written on the sheet.

## Troubleshooting

| Symptom | Cause | First fix | Then |
| --- | --- | --- | --- |
| Local 14B will not run | VRAM/RAM shortage or too high resolution | Use 5B or quantized | Drop to 480p; if it still fails, cloud |
| Cloud bill overruns | Retries and multiple subscriptions | Disable auto-renew; buy project credits | Draft locally |
| GPU sits idle | Bought before a goal | Sell after 30 days unused | Validate with cloud first |
| Electricity higher than expected | Full-system watts + long queues | Log cost per hour | Batch runs, no idle |
| Models fill the SSD | Multiple weights and cache | Keep only the current workflow | External SSD / clear cache |

## Time and cost

| Item | Basis | Note |
| --- | --- | --- |
| Cloud start (20 × 15s/month) | ¥60–200/month | With retries, before labor |
| 16GB local entry | ¥6,000–10,000 hardware | Electricity ¥0.5–2/hour |
| 24GB local step-up | ¥12,000–20,000 hardware | Electricity ¥1–4/hour |
| Hybrid | Hardware + ¥200–500/month cloud | Local drafts, cloud finals |

## Page basis

- Version and date: tool and model parameters were checked on checked 2026-12-18 against official public pages and the cards here. Prices, quotas, queues and regional availability change; re-check the official page before you run it. Next price and version review: 2027-01-01.
- License: the tool or model's own license and commercial terms govern. “Free / open source / see official” here is a finding label, not a licensing conclusion.
- Reproducibility: the steps, prompts, settings and checks are reproducible; queue position, model version and account quota are not. Re-test with the troubleshooting table.
- Asset labels: real footage is marked “not AI-generated”; official screenshots are marked “official public page”; unlabelled images are illustrative, not this page's test output.

## Downloads

- [Budget calculator](../../assets/templates/en/budget-calculator.csv) Seconds, price, retries, voice, labor

## Next

Take the budget to [/en/tools/](../../tools/en/index.md) or [/en/tools/comfyui/](../../tools/en/comfyui.md); if it says delay, stay on cloud.

**相关阅读**

- [Starter route →](route.md)
- [ComfyUI →](../../tools/en/comfyui.md)
- [Tools →](../../tools/en/index.md)
- [Models →](../../models/en/index.md)

**参考来源**（Sources; prices and availability follow the official page.）

- [ComfyUI requirements](https://docs.comfy.org/zh/installation/system_requirements)
- [MiniMax pricing](https://platform.minimaxi.com/docs/guides/pricing-paygo)
- [Runway pricing](https://runway.com/pricing)
