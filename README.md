# Wivy by wiv.ai pricing: per-clip, per-image and per-voiceover rates, why there is no plan to pick, and which of the two Wivy products you're actually paying for (full model price table)

Wivy does not sell plans. At wivy.ai you top up one credit balance and pay per generation, and the only rate the company states in its own public material is **Seedance 2.5 from $0.04 per second**, which puts a 10-second clip at about **$0.40**.

The other half of that query points at a different product. wiv.ai sells AI spend management software, listed on AWS Marketplace at **$5.00 per user seat per hour**. One is a media API billed by the second and by the image; the other is a FinOps dashboard billed by the seat-hour. Neither site says whether the two share an owner, so this article prices each on its own terms, works out what a finished ad really costs on Wivy, and marks which numbers are official and which come from a third party.

> **If you only want the buying answer:** skip the plan question entirely. There are no tiers to compare, so the decision is which model and how many seconds. Start with Seedance 2.5, because that's where the verified discount is steepest, and keep the first balance small until you've watched one render come back. 👉 [Create a Wivy account and run a single Seedance 2.5 clip at $0.04/s](https://wivy.ai/sign-up?ref=likk)

## How Wivy's billing works, since there's no plan table to compare

You pay per generation from one credit balance. Every model carries a per-second or per-image price, and the company states that the same prices apply in the app, through MCP, and through the API. That last part matters more than it sounds: a clip rendered by asking Claude or ChatGPT to call Wivy costs the same as one rendered from your own code with a scoped API key in Cursor.

The catalog spans Seedance, Kling, Veo, GPT Image, Nano Banana and ElevenLabs, plus others the company describes only as "and more." Wivy's X account named Seedance 2.5, HappyWan, MAGI-2, Nano Banana 3 and Eleven v4 in its December 9 launch post. One endpoint, one key, one bill, with a consistent request format across providers.

So "how much does Wivy cost" collapses into three variables: which model, which resolution, how many seconds.

## Per-model rates: one official number, the rest from a third party

Wivy's own copy points readers to a pricing table above its FAQ. Every rate below except Seedance 2.5 comes from a December 9 roundup posted by an X user, who also listed the comparable rate on fal for the same models. Those figures have not been confirmed line by line against Wivy's own table, so read them as a solid indication of relative cost and check the exact number in your dashboard before loading a large balance. Ten-second figures are simple multiplication of the per-second rate.

| Model | Price | Typical job | Best for | Entry |
| --- | --- | --- | --- | --- |
| Seedance 2.5 (official) | $0.04/s | 10s = $0.40 | Cinematic ads, product shots | [Start with Seedance 2.5](https://wivy.ai/sign-up?ref=likk) |
| Kling 4.0 | $0.09/s at 720p | 10s = $0.90 | UGC-style clips, motion | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |
| Wan 3.0 | $0.015/s | 10s = $0.15 | Faceless channels, bulk B-roll | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |
| MAGI-2 | $0.078/s | 10s = $0.78 | 1080p hero shots | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |
| HappyWan | from $0.03/s | 10s ≈ $0.30 | Fast test runs before the final render | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |
| GPT Image 2.5 | $0.0288/image | $0.03 per still | Thumbnails, product photos | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |
| Nano Banana 3 | $0.0576/image at 2K | $0.06 per still | Character edits, consistency | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |
| Eleven v4 | $0.0672 per 1k characters | ~1,000 characters ≈ $0.07 | Voiceover | [Same balance, same key](https://wivy.ai/sign-up?ref=likk) |

Two rows carry a resolution qualifier because the source does: Kling 4.0 at 720p, Nano Banana 3 at 2K. Higher settings will cost more, and the exact multiplier isn't public.

## What one finished ad actually costs

The same December 9 post puts a complete ad at roughly **$0.70** on Wivy against $3+ for the same pieces on fal. The arithmetic holds:

- Product image on GPT Image 2.5: $0.0288
- 15 seconds of Seedance 2.5 at $0.04/s: $0.60
- Voiceover at $0.0672 per 1,000 characters: about $0.07, roughly 1,000 characters of script

Total: $0.6988, which rounds to the $0.70 quoted. The internal consistency is a good sign for a single-source table, though it doesn't make the numbers official.

What that breakdown tells you is where the money goes. The still image is almost free at 2.9 cents; video seconds do the damage. Drop the spot to 10 seconds and the same ad lands at about $0.50. Render eight hook variants of the 15-second cut and you've spent $4.80 on video alone before a single image or voice track. This is why the model choice matters more than anything else on the pricing page: at Kling 4.0's $0.09/s, the identical 15-second cut costs $1.35 instead of $0.60.

## Where the 70% claim holds and where it doesn't

Wivy's launch post says "Save 70%+" and "all models up to 5× cheaper & 3× faster." Run the arithmetic on the third-party price list and that headline belongs to one model.

Seedance 2.5 at $0.04/s against fal's $2.15 for 10 seconds works out to **81% cheaper, about 5.4×**. That's the line the marketing was written around. The rest lands in a much narrower band:

- Kling 4.0: $0.09 vs $0.157 per second, about 43% cheaper
- GPT Image 2.5: $0.0288 vs $0.053 per image, about 46% cheaper
- Nano Banana 3: $0.0576 vs $0.120 at 2K, about 52% cheaper
- Eleven v4: $0.0672 vs $0.10 per 1,000 characters, about 33% cheaper

So if your work is mostly Kling-style UGC clips or Eleven voiceovers, budget for a third to half off the competing rate, not 70%. Wan 3.0, MAGI-2 and HappyWan have no comparison figure in that post at all, so there's nothing to claim for them either way. 👉 [Wivy's current per-model rates are on its pricing page](https://wivy.ai/?ref=likk) if you want to re-check before committing volume.

## The wiv.ai side: $5.00 per seat-hour, and when that's the right buy

Wiv AIr, wiv.ai's spend-visibility product, is sold through AWS Marketplace on a single billing dimension: **$5.00 per user seat per hour**, metered on active provisioning. Add a seat and its hourly charge starts; remove it and the charge stops. There are no refunds, the subscription has no end date and can be cancelled at any time, and monitored cloud spend doesn't affect the bill. The product stores usage metadata only, never prompts or source code.

A seat held open for a full month is roughly 730 hours, or about **$3,650** if provisioning never pauses. That number only makes sense against a monitored AI bill large enough to hide that much waste in it.

The company's other product, also branded Wivy on the wiv.ai site, is a FinOps agent that connects OpenAI, Anthropic, Bedrock, Azure OpenAI and Vertex AI, reports spend by team and user, finds root causes, and executes optimizations after human approval. It quotes prompt caching as typically 40–70% cheaper for repeated-prompt workloads and flags model migration as often the largest single saving. wiv.ai publishes no list price for that agent; its G2 listing shows a free trial and directs pricing questions to sales.

If your problem is "we can't explain last month's AI bill," that's the tool category you want. If your problem is "I need a 15-second product video," it's irrelevant to you, and the two price structures have nothing in common beyond the name.

## What Wivy's site doesn't tell you

There is no published free tier or starter credit, no refund terms, no stated minimum top-up, no watermark or commercial licensing language, and no invoicing or enterprise payment detail in the public material. None of that means the terms don't exist; it means you'll see them in the dashboard, not on the homepage, and you should read them before you fund a large balance.

Two vendor claims deserve a separate label. "No concurrency or hourly limits" comes from Wivy's own launch post, not from a terms page. "Trusted by 10,000+ companies" is marketing copy with no audit behind it.

## The only public feedback is a launch thread

Everything currently visible about Wivy in public is replies under its own December 9 post, which is a promotional setting. One user ran a bitrate test and said Wivy and Krea gave the best results, with Kreatorflow producing the highest bitrate but a less cinematic image, and added that Wivy's prices edge out the competition. Others called a cheaper video API a win for builders, and one producer said they make a full animated series for the price of dinner out. There is no independent long-form review, no rating score, and no account of a refund or a support escalation that I could find. Treat the sentiment as encouraging and unverified.

## Picking a model by job

Match the model to the deliverable and the price follows:

- Storyboards, timing tests, anything you'll throw away: Wan 3.0 at $0.015/s, or HappyWan from $0.03/s when you want a slightly better draft before the final.
- The finished spot with a product in frame: Seedance 2.5 at $0.04/s. It's also where your discount against the competition is largest.
- Motion-heavy UGC-style footage: Kling 4.0 at $0.09/s in 720p.
- 1080p hero frames: MAGI-2 at $0.078/s.
- Stills and thumbnails: GPT Image 2.5 at $0.0288 each.
- A character who has to look the same across five shots: Nano Banana 3 at $0.0576 at 2K.
- Narration: Eleven v4 at $0.0672 per 1,000 characters.

Before you pay, confirm two things in the account: what the credit terms actually say about expiry and refunds, and that the model and resolution you need are available at the rate you saw. The $0.04/s Seedance figure is the one number the company states itself; the others are worth a look at the live table.

👉 [Open a Wivy account and start with a small balance on Seedance 2.5](https://wivy.ai/sign-up?ref=likk). One clip at $0.40 tells you more about whether this fits your pipeline than any comparison table will.
