---
title: "ByteDance Built the Whole Studio: Seed's Multimodal Stack and the BytePlus Hong Kong Beachhead"
description: "ByteDance's Seed team now ships language, speech, image, video, audio and 3D model families from one vendor — arguably the broadest first-party multimodal catalogue outside Google. What the BytePlus AI Day Hong Kong 2026 show floor revealed, why Seedance is priced like a premium video model rather than a Chinese commodity, and how the copyright bill shaped the export strategy."
pubDate: 2026-09-18
updatedDate: 2026-09-18
tags:
  - ByteDance
  - BytePlus
  - AI Models
  - Multimodal
  - AI Video
  - Hong Kong
  - AI Strategy
author: "Kenny && DSH"
lang: en
---

## The Show Floor at Conrad Hong Kong

On 9 September 2026, BytePlus — ByteDance's enterprise and international cloud arm — ran BytePlus AI Day Hong Kong 2026 at the Conrad Hong Kong: 12:30 to 17:30, two tracks, *Creative Frontiers* and *Agentic Minds*, under the theme *"Agentic Minds, Creative Frontiers"* ([BytePlus](https://www.linkedin.com/posts/byteplus_byteplusaiday-byteplusaiday2026-aidayhk-activity-7491010192504090624-T3fi)).

The headline slot was not a launch: it was a technical deep-dive on Dreamina Seedance 2.5, which BytePlus had already made generally available on 6 August 2026 ([BytePlus](https://www.byteplus.com/en/blog/dreamina-seedance2-5); the BytePlus model index stamps it 7 August). No post-event recap or product announcement followed — which is why the show floor, not the agenda, carries the analytical weight here.

What the floor showed was more useful than a launch would have been. Nobody was selling a model; every booth sold a finished workflow. Dreamina Seedance led with *"Direct Cinematic Video with AI / 電影級影像模型"* and a demo captioned *"本片由 Seedance 2.5 生成"*. Around it: AgentKit and ArkClaw for production agents, VeADK Studio for scaffolding, Lumina as a creative platform, AI Mediakit for vertical trailers, and an LLM application firewall under the Security banner.

![BytePlus AI Day Hong Kong 2026 main stage](/SEARO1-blog/images/byteplus-ai-day-hk-2026-main-stage.jpg)

That's a portfolio, not a model launch. BytePlus's public video pricing does not suggest that low list price is its primary Hong Kong differentiator; what is being sold is a procurement-ready stack — models, agents, creative tooling, infrastructure, security and local channels. Seedance is the showcase product. My reading is that the speech stack and partner-led delivery model may matter more strategically than Seedance alone.

A note on method: BytePlus claims come from first-party pages, price cards, spec tables or press releases; reporting is named and its uncertainty preserved; my own reading is labelled.

---

## One Vendor, Every Modality

Seed's public [model index](https://seed.bytedance.com/en/models) spans language, speech, image, video, audio, 3D and science, and the Seed [blog](https://seed.bytedance.com/en/blog) dates the recent releases: SeedRealtime 5 Aug 2026, Seedance 2.5 31 Jul 2026, Seed Audio 1.0 20 Jul 2026, Seedream 5.0 Pro 8 Jul 2026, Seed2.1 23 Jun 2026.

Breadth here means publicly announced first-party model families spanning those modalities — not benchmark leadership, global API availability, enterprise support quality, regional feature parity or model maturity. On that narrow definition, ByteDance has one of the broadest first-party multimodal catalogues outside Google.

| Modality | ByteDance model | Date |
| --- | --- | --- |
| Language / agents | Seed2.1 (Pro, Turbo), Seed2.0 | 23 Jun 2026 |
| Versionless rolling model | Doubao-Seed-Evolving (1,024K context) | Jul 2026 |
| Speech → text | Seed Speech ASR 2.0 | 16 Mar 2026 |
| Text → speech | Seed Speech TTS 2.0 | 16 Mar 2026 |
| Live interpretation | Seed LiveInterpret 2.0 | 24 Jul 2025 |
| Full-duplex speech | Seeduplex | 9 Apr 2026 |
| Audio-visual realtime | SeedRealtime | 5 Aug 2026 |
| Audio / music | Seed Audio 1.0, Seed-Music | 20 Jul 2026 |
| Image | Seedream 5.0 Pro / Lite | 8 Jul 2026 |
| Video | Seedance 2.5, Seedance 2.0 | 31 Jul 2026 |
| 3D | Seed3D 2.0 | 23 Apr 2026 |
| Open weights | Seed-OSS-36B (Apache 2.0), BAGEL | — |

*Dates are the latest release in each row.*

That breadth is also a purchasing claim. The index is a research catalogue, and BytePlus's commercial variants carry parallel names ([BytePlus AI](https://ai.byteplus.com/en/model)); not every model sits on the same platform, region, contract or price list. LiveInterpret 2.0, for one, was announced on Volcengine. A corresponding name does not by itself prove identical checkpoints, safety layers, feature availability, throughput, latency or regional service terms; buyers should get written confirmation of model version and feature parity.

![Dreamina Seedance booth, BytePlus AI Day Hong Kong 2026](/SEARO1-blog/images/byteplus-ai-day-hk-2026-dreamina-seedance-booth.jpg)

---

## The Speech Stack Is the Underrated Part

If you only track LLM leaderboards, the speech work is the most under-discussed thing ByteDance ships. Seed-ASR folded speech recognition into an LLM rather than bolting a language model onto a CTC/attention encoder, and the [2024 paper](https://arxiv.org/html/2407.04675v1) is still worth reading for why that changes behaviour on contextual and code-switched audio.

Seed LiveInterpret 2.0 (24 July 2025) is the more interesting artifact: end-to-end speech-to-speech simultaneous interpretation rather than a cascade of ASR → MT → TTS. In ByteDance's own company-reported evaluation it claims interpreter-adjacent accuracy, **two-to-three-second latency**, zero-shot voice cloning and a speech-to-text score of **74.8/100** against **47.3** for the nearest baseline ([Seed](https://seed.bytedance.com/en/blog/seed-liveinterpret-2-0-released-an-end-to-end-simultaneous-interpretation-model-featuring-ultra-high-accuracy-close-to-human-interpreters-low-latency-of-3-seconds-and-real-time-voice-cloning); [paper](https://arxiv.org/html/2507.17527v1)). Cascades accumulate latency at every hop and can lose prosodic and contextual information at each boundary. An end-to-end model can reduce those pipeline costs, but it gives operators less modular observability, stage-level control and component-level debuggability than separate ASR, MT and TTS systems. It is also genuinely hard: it has to commit to an interpretation without waiting for the sentence to end.

There's a telling detail in the lineage. When ByteDance published the original **Seed-TTS** work in June 2024, it withheld the weights and code "due to considerations for AI safety" — the risk being voice cloning — and released only the evaluation set ([paper](https://arxiv.org/abs/2406.02430)). Two years later it sells voice cloning as a feature.

The commercial packaging, Seed Speech 2.0, merges TTS 2.0 and ASR 2.0 into one product ([BytePlus](https://www.byteplus.com/en/blog/seed-speech-2-0)). TTS 2.0 uses query–response synthesis, reading the conversation context *and* the response it is about to speak, so pacing is conditioned on the exchange. ByteDance also claims around **90% accuracy reading complex formulas and symbols** — company-reported, but aimed at a real failure mode, since notation is a known weak point for TTS.

**Seeduplex** (9 Apr 2026) is the full-duplex speech LLM, and ByteDance's reported numbers show where the hard problem is: false-response and interruption rates roughly halved, premature responses down 40%, and about 250 ms less latency than a half-duplex baseline ([Seed](https://seed.bytedance.com/en/blog/introducing-seed-full-duplex-speech-llm-attentive-listening-robust-interference-suppression-enabling-more-natural-interaction)). **SeedRealtime** (5 Aug 2026) extends the same idea to audio *and* video, dropping the external voice-activity detector and reading *who* is being addressed from the visual channel ([Seed](https://seed.bytedance.com/en/blog/seedrealtime-audio-visual-full-duplex-llm-released--toward-omni-modal-natural-interaction)).

The pricing contrast makes the commercial asymmetry concrete. **Seed Audio 1.0** (20 Jul 2026) generates speech, sound effects and ambience in one pass and is billed by the minute rather than the character: fal.ai lists ByteDance Seed Audio 1.0 at **$0.1875 per generated minute** ([fal.ai](https://fal.ai/models/bytedance/seed-audio-1.0)), against **$13.86** for a minute of Seedance 2.5 video at 720p — my arithmetic on the rates below.

The strategic point is not that each speech model is novel, but that ByteDance is assembling the pieces for a real-time agent that can hear, interpret, speak, wait, interrupt and be interrupted without treating each action as a separate pipeline boundary.

---

## Video Economics: Seedance 2.5, Retries and Capacity

Seedance 2.5 shipped 31 July 2026. Three changes matter ([Seed](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5)). It generates **30 seconds in a single pass**, with multi-round extension — up from 15 in Seedance 2.0, and roughly where video generation stops being a clip and starts being a scene. It takes **up to 50 reference assets per run** (30 images, 10 videos, 10 audio clips), up from 15. And it adds timestamp-level editing plus green screen and camera-perspective control — the unglamorous features that decide whether an agency can adopt it, because they allow targeted re-edits instead of full regeneration.

One correction: Seedance 2.5 launched at **480p and 720p only**; 1080p arrived later, on 17 August 2026, and BytePlus's own spec table lists no 4K tier for 2.5 (4K exists only on the 2.0 series) ([BytePlus tutorial](https://docs.byteplus.com/docs/ModelArk/2607688)).

Price is metered as tokens:

```
tokens = (input video seconds + output video seconds)
         × width × height × frame rate ÷ 1024
```

At 24fps that works out to about 9,608 tokens per second at 480p, 21,600 at 720p and 48,600 at 1080p. BytePlus's own price examples put a 5-second 720p clip at **$1.156** — about **$0.231 per second** — and the rate card lists **$10.70 per million tokens** at 480p/720p and **$11.70** at 1080p without video input, dropping to **$6.40** and **$7.00** when the input includes video ([BytePlus ModelArk pricing doc](https://docs.byteplus.com/en/docs/ModelArk/1544106)). Those 1080p rates are list: BytePlus ran a limited-time 28% discount on 1080p output that ended 17 September 2026, and has been running Seedance 2.0 mini at 60% off for enterprise accounts until 7 October 2026. Both are time-boxed and eligibility-limited — useful for a pilot, not a multi-year budget.

Here's the full range at 720p with audio, cheapest first:

| Model | Approx. cost per second (720p, with audio) |
| --- | --- |
| Google Veo 3.1 Lite | $0.05 |
| ByteDance Seedance 2.0 mini | ~$0.08 |
| Google Veo 3.1 Fast | $0.10 |
| Kuaishou Kling 3.0 | $0.126 |
| ByteDance Seedance 2.5 | $0.231 |
| Google Veo 3.1 (standard) | $0.40 |

*Indicative list-price comparison only — prices may differ by generation mode, audio inclusion, aspect ratio, frame rate, input assets, minimum duration, API tier, contract terms and temporary promotions. Seedance figures are BytePlus's rate card and its per-second examples (16:9, 24fps, no video input); Veo from [Google Cloud's pricing page](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing); Kling 3.0 from [Kling's rate card](https://kling.ai/dev/pricing). Per-second figures are my arithmetic on those published rates.*

ByteDance's newest video model is **not** the cheap one — roughly 1.8x Kling and 2.3x Google's own fast tier. The cheap model is its *previous* generation at mini tier, which is not the cheapest here either, since Google's Lite tier sits below it; that ordering only flips under promotion.

Run the arithmetic further and a 30-second 720p clip lands near **$6.93**, against about **$17.06** at 1080p (my calculation from the published formula, not a quoted price; BytePlus's 28% 1080p discount, which ended 17 September 2026, took that clip to about $12.28). Resolution isn't a setting here; it's a 2.5x price multiplier. The image side is the opposite: Seedream 5.0 Pro is **$0.045 per image** up to 1.5K and **$0.09** above it, against Nano Banana Pro at roughly **$0.134** ([Google Cloud](https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing)). One 30-second 1080p video clip costs about as much as 380 generated images.

**My reading, and the limit of it:** the available evidence is more consistent with a capacity-constrained pricing model than with a pure premium-positioning story. Video inference is computationally expensive, ByteDance has faced reported capacity pressure, and high-end access in mainland China has reportedly been tied to large framework contracts. But ByteDance has not publicly disclosed the cost structure or the allocation logic behind Seedance pricing, so the causal claim stops there.

The reporting is worth reading carefully. [Caixin](https://www.caixinglobal.com/2026-04-21/computing-shortage-forces-chinese-ai-firms-to-ration-services-102436452.html) reported in April 2026 that ByteDance imposed periodic quotas on Doubao for high-frequency users and disabled a Doubao phone feature over Spring Festival to conserve chips. 36Kr reported that when Volcengine opened Seedance 2.0 API sales to mainland clients that same month, the condition was a Seedance annual framework contract worth at least **RMB 10 million (roughly USD 1.5M)** upfront to unlock the full 2.0 tier — the version handling high concurrency and licensed real-person likeness rights ([KrASIA summarising 36Kr](https://kr-asia.com/how-seedance-put-bytedance-back-in-the-ai-race)). That was Volcengine's China motion; BytePlus publishes no equivalent gate. 36Kr also reported Seedance 2.0 generating over **RMB 100M a month**, with Volcengine's full-year MaaS revenue target raised to **RMB 15bn** — figures Volcengine president Tan Dai publicly disputed in June 2026 as "all wrong… and on the high side" (my translation, [The Paper](https://m.thepaper.cn/newsDetail_forward_33441125); via [KrASIA](https://kr-asia.com/bytedance-raises-volcano-engines-maas-revenue-target-on-seedance-2-0-growth)).

That is evidence of possible capacity pressure, not a public disclosure of ByteDance's allocation policy. In practice, buyers should treat the list price as only one variable. Guaranteed throughput, concurrency, retry behaviour and contractual capacity matter at least as much — because at roughly $6.93 for 30 seconds of 720p, a three-generation attempt budget costs roughly $21 before any successful-shot rate is known. Price the retries, not the list rate.

---

## Rights, Geography and Hong Kong

The copyright arc is the most consequential thing that happened to this product line in 2026, and it is now due-diligence surface. Seedance 2.0 launched in China on 12 February 2026, and within days the internet was full of AI videos of Tom Cruise and Brad Pitt. Disney and Paramount Skydance sent cease-and-desists, and the MPA, SAG-AFTRA and the Human Artistry Campaign weighed in ([Variety](https://variety.com/2026/film/news/paramount-disney-bytedance-cease-and-desist-seedance-ai-infringement-ip-1236663663/)); ByteDance pledged safeguards within days ([Reuters](https://www.reuters.com/world/china/disney-sends-cease-and-desist-bytedance-over-ai-generated-videos-2026-02-16/)).

Six months later, on 16–17 August 2026, the MPA and ByteDance announced a global MOU on IP safeguards covering Seedance and Seedream across TikTok, CapCut and Dreamina, with quotes from MPA chairman Charles Rivkin and ByteDance general counsel John Rogovin ([TikTok Newsroom](https://newsroom.tiktok.com/mpa-and-bytedance-announce-global-agreement-to-protect-intellectual-property-on-ai-video-and-image-generation-models?lang=en); [Reuters](https://www.reuters.com/legal/litigation/bytedance-signs-ai-copyright-pact-with-hollywood-trade-group-2026-08-17/)). Two things matter for buyers. First, it is an MOU, not a licence, and the text is not public: the joint announcement describes no work-level search, no claims route for creators and no licence payments — an absence of disclosure, not evidence that no such arrangements exist. Second, ByteDance's *Public Summary of Training Data Content for Seedance 2.5* — filed as an EU AI Act transparency summary — states the model was trained on **more than 1 billion images and more than 1 million hours each of video and audio**, from a mixture of publicly available, licensed and synthetic data, with the public-web portion collected via its Bytespider crawler ([ByteDance summary, PDF](https://lf3-static.bytednsdoc.com/obj/eden-cn/lapzild-tss/ljhwZthlaukjlkulzlp/transparency/20260803/Public%20Summary%20of%20Training%20Data%20Content%20for%20Seedance%202.5.pdf); [IPS News analysis](https://ipsnews.net/business/2026/09/04/bytedance-says-seedance-2-5-was-trained-on-more-than-a-billion-images-can-creators-check-whether-their-work-was-included/)).

The naming layer sits on top of that. BytePlus sells ByteDance technology to enterprises outside mainland China and Volcengine is the mainland brand; related commercial model families are marketed under different names across the research, mainland-China and international surfaces:

| ByteDance Seed (research) | BytePlus (enterprise) |
| --- | --- |
| Seed2.1 | Dola Seed 2.1 turbo |
| Seedream 5.0 Pro | Dola Seedream 5.0 Pro |
| Seedance 2.5 | Dreamina Seedance 2.5 |

The naming creates a commercial layer between the research brand, ByteDance's consumer identity and the enterprise buyer. Whether that is primarily a branding, legal, regional, procurement or trust-management decision is not publicly documented. My reading is that the separation is commercially useful where ByteDance and TikTok carry political or procurement baggage — but the public record does not establish that as the sole or official rationale.

![AgentKit and ArkClaw booth, BytePlus AI Day Hong Kong 2026](/SEARO1-blog/images/byteplus-ai-day-hk-2026-agentkit-arkclaw-booth.jpg)

Geography limits the story concretely. BytePlus ModelArk runs out of **Johor (ap-southeast-1)** and **Dublin (eu-west-1)** ([region availability](https://docs.byteplus.com/docs/ModelArk/2191806)), and its availability list covers roughly 185 territories — Hong Kong, Taiwan, Singapore, Japan, Korea and Australia included, but **neither mainland China nor the United States**, and not India ([availability doc](https://docs.byteplus.com/en/docs/ModelArk/availability), which carves out "Restricted Models" and defers to availability at the point of purchase). ByteDance's line to reporters was blunt: *"The US is not a market that BytePlus serves, and it never has."* ([India Today](https://www.indiatoday.in/technology/news/story/seedance-20-launched-globally-excluding-us-amid-legal-notices-from-disney-paramount-2896574-2026-04-15)).

ModelArk's published serving regions should not be read as a complete data-residency statement for every BytePlus cloud product. Likewise, the presence of a `cn-hongkong` cloud region does not by itself establish that every Seed model is served, logged or processed in Hong Kong. Buyers should obtain this in writing.

Hong Kong is where that leaves room: ByteDance took the 37th floor of One IFC in October 2023 ([SCMP](https://www.scmp.com/business/article/3216840/tiktok-parent-bytedance-consolidate-hong-kong-offices-one-ifc)); a BytePlus AI Day ran here in 2025 ([event page](https://www.byteplus.com/en/go/hkaiday25)); HKBN Enterprise Solutions signed a cloud and model-development partnership on 7 July 2026 ([HKBN](https://www.hkbn.net/group/tc/newsroom/press-releases/20260707_BytePlus_Forge_Strategic_Collaboration)); a third availability zone went live in the `cn-hongkong` region on 24 August 2026, pitched at banking and insurance ([BytePlus](https://www.linkedin.com/posts/byteplus_were-pleased-to-announce-that-the-third-activity-7497643212753285120-5L-H)); Ultra Instinct Limited, a Mei Ah subsidiary, signed an AI film MOU with BytePlus and HKAPA on 28 August 2026 ([Mei Ah](https://www.meiah.com/entertainment_detail.php?lang=tc&id=216); [HKAPA](https://www.hkapa.edu/press-release/hkapa-signs-strategic-mous-with-cyberport-byteplus-and-ultra-instinct-to-advance-art-tech-and-ai-powered-creative-education)); and AXA Hong Kong and Macau signed an AI MOU on 10 September 2026 ([PR Newswire](https://www.prnewswire.com/apac/news-releases/axa-and-byteplus-sign-strategic-mou-pioneering-ai-driven-transformation-across-insurance-value-chain-302874655.html)).

A telco for mid-market reach, an insurer for regulated-industry credibility, a film company for creative credibility, and a flagship event at the Conrad — a pattern consistent with a partner-led enterprise motion. But an MOU is an announcement, not evidence of revenue or adoption.

---

## What I'd Actually Do With This

On the DeepSeek angle: BytePlus ModelArk resells **DeepSeek-V4-pro** and **DeepSeek-V4-flash** alongside the Dola models, and the **Coding Plan** (Lite $10/month, Pro $50/month) bundles third-party models with documented support for Claude Code, Cursor, Cline and OpenCode ([BytePlus](https://ai.byteplus.com/en/activity/codingplan)). For a Hong Kong developer wanting one billing relationship across DeepSeek, GLM, Kimi and Seed models, that is a real option.

If you build audio or video products, ByteDance is now a serious single-vendor candidate, and the argument is procurement-shaped rather than benchmark-shaped. Six questions for any vendor:

| Buyer question | Why it matters | What to get in writing |
| --- | --- | --- |
| Capacity and quota | Video workloads may be sensitive to capacity pressure and peak demand | Guaranteed throughput, concurrency, rate limits, burst policy, SLA and escalation path |
| Retry economics | A low list price can be outweighed by poor first-pass usability | Pilot acceptance rate using the buyer's own prompts, assets and approval criteria |
| Model parity | Similar branding does not guarantee identical regional features or performance | Exact model version, release date, feature availability, safety controls and update policy |
| Data and region | International and mainland platforms may differ in residency and service terms | Data residency, retention, logging, subprocessors and cross-border transfer terms |
| IP and liability | An industry MOU is not necessarily an enterprise licence or indemnity | Output rights, indemnity, claims process, takedown handling and customer obligations |
| Local support | Hong Kong delivery may depend on partners rather than a self-serve console | Named support owner, implementation responsibility and escalation workflow |

For a serious deployment, the vendor evaluation should be a procurement and operations exercise, not a leaderboard comparison. In Hong Kong, the public evidence points to a partner-led enterprise motion alongside the self-serve API surface. That matters because implementation, procurement and escalation may flow through local partners rather than through documentation alone.

---

## Takeaways

- ByteDance Seed has one of the broadest first-party multimodal catalogues outside Google — language, speech in and out, live interpretation, full-duplex voice, image, video, 3D and open weights — [on one index page](https://seed.bytedance.com/en/models).
- The speech stack is the underrated part: ByteDance's company-reported two-to-three-second end-to-end simultaneous interpretation is worth watching for real-time agent use cases.
- Seedance 2.5's unlock is 30 seconds single-pass with 50 reference assets and timestamp-level editing, not resolution — and at about $0.231/s it is *not* the cheap option. ByteDance has not published its cost structure, so the capacity reading stays an inference.
- The copyright arc makes IP terms a procurement question, not a side story: an MOU is not a licence.

*Disclosure: the show-floor photos were taken at BytePlus AI Day Hong Kong 2026 on 9 September 2026. Rates and spec tiers were read from BytePlus's own pricing and tutorial documentation; competitor rates from Google Cloud's and Kling's pricing pages. Calculated figures are labelled as such.*
