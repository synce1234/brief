# Morning Brief: December 28, 2026

A quiet holiday weekend. This covers Dec 26–28, since the last brief was Dec 25. 🆕 marks news from those days; other items are ones earlier briefs missed, with their dates.

## Top 3
1. **Google Play fees change on Thursday, Dec 31** in South Korea, Türkiye and South Africa. Check your billing setup now if you sell there.
2. **A way to improve existing ASR models, including Whisper-v3-Turbo**: a Dec 23 paper reports fewer errors, especially in far-field noise.
3. 🆕 **Anthropic turned off a hidden device check in Claude Desktop** after developers found it.

## Speech Recognition
- **Deep Cross-Layer Attention and Encoder Looping (Dec 23)**: Later encoder blocks can use features from earlier ones, and the last blocks run again when the model is unsure. The authors tested eight open models, including Whisper-v3-Turbo, Parakeet-TDT-0.6B and Qwen3-ASR-0.6B. Average word error rate fell 0.14–2.66 points on standard tests for six of the eight. On noisy far-field speech it fell for all eight, by 2.72 points on average. ([arXiv 2612.39586](https://arxiv.org/abs/2612.39586))
- **SherryOmni 1.0 (Dec 24)**: Adds speech input and output to a frozen Qwen4-35B-A3B by training only about 15M parameters on one GPU. On 273 Spanish banking requests it classified 262 correctly from speech, against 263 from text. (arXiv 2612.40932, [summary](https://github.com/BinWang28/audio-ai-hub/issues/277))
- **SpeechReader (Dec 23)**: Turns speech into plain text describing sounds, timing, pitch and loudness, so an unmodified text LLM can read, edit and generate it. ([arXiv 2612.39974](https://arxiv.org/abs/2612.39974))
- 🆕 **sherpa-onnx models for Rockchip RK3562 (Dec 28)**: Ready-made Paraformer-zh and SenseVoice packages for on-device ASR on that chip. The library itself is still v2.0.4. ([releases](https://github.com/k2-fsa/sherpa-onnx/releases))
- **No new release**: Whisper (v20250625), NeMo Speech (3.1.0), ESPnet (202612.post1), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6).

## Competitive Landscape
No speech announcement dated Dec 26–28 from Google, Apple, Deepgram, AssemblyAI or ElevenLabs turned up. Missed earlier:

- **Google Gemini Transcribe 1 and Transcribe Live 1 (Dec 10)**: Google's new speech-to-text models, one for recordings and one for streaming, in the Gemini API. ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/))
  - **Transcribe 1**: 93 languages and up to 8 hours of audio, at about $0.19/hour. Artificial Analysis reportedly measured 2.18% word error rate, against 2.60% for Gemini 3.5 Transcribe. ([DEV](https://dev.to/paullovelace/gemini-transcribe-1-is-here-8-hour-audio-93-languages-and-19-cents-an-hour-5b66), [review](https://www.buildfastwithai.com/blogs/gemini-transcribe-1-live-1-review))
  - **Live 1**: 88 languages at about $0.38/hour, with no speaker labels or word timestamps. ([OpenTools](https://opentools.ai/news/gemini-transcribe-1-live-1-pricing-limits-api-migration-guide))
- **Microsoft MAI-Transcribe-2.5 (reported as Dec 3 or 5)**: In-house multilingual speech-to-text, listed at $0.10/hour. ([ThursdAI](https://thursdai.news/releases/2026-12))

## AI Applications and Trending Models
- 🆕 **Claude Desktop device check (Dec 27–28)**: Anthropic confirmed a test module, "Umber Finch", meant to catch account farms and resellers, and says it is now off. It reportedly ran even for users who had opted out of usage statistics. Anthropic's Addy Osmani said it did not read chats. Coverage concerns the desktop app, not Claude Code. ([The Next Web](https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic), [Quartz](https://qz.com/anthropic-claude-desktop-hidden-check-resellers-122826))
- **Small open models trail the frontier by about 11 months (Epoch AI, Dec 22)**: This covers open models under 40B parameters, which fit on a 48 GB laptop. The gap is widening, and is wider for factual recall (about 28 months) than for agentic coding and STEM (5–7). ([Epoch AI](https://epoch.ai/data-insights/laptop-open-models-eci-gap), [AI Weekly](https://aiweekly.co/alerts/open-models-under-40b-trail-frontier-by-11-months-epoch-says))
- **Coding tools**: Claude Code is still at 2.1.358 (Dec 24). 🆕 OpenAI Codex shipped a run of 0.181.0 alphas, and Qwen Code reached v0.33.1. ([Claude Code](https://github.com/anthropics/claude-code/releases), [digest](https://github.com/datnguyenquy94/news-radar/issues/1525))

🆕 **Hugging Face trending, Dec 28** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1519), not checked against Hugging Face): Qwen4-35B-A3B, LTX-2.5 and DeepSeek-V4.1-Flash-1214 are still listed. Not in our recent briefs:
- **neuphonic/neutts-mini-1**: multilingual on-device text-to-speech with voice cloning
- **Zyphra/ZONOS3-Small**: audio generation
- **nvidia/Nemotron-Labs-Cascade-3-30B-A3B**: text generation

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)):

| Repo | What it is | Stars today |
|---|---|---|
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | CLI that lets agents read and search sites such as Reddit and YouTube | 2,228 |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | AI news radar | 1,851 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous red-team agent | 1,547 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that make 2D game art | 1,490 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Converts PDFs and Office files to Markdown or JSON | 1,076 |

Also relevant to app work: [lusor-ai/lusor](https://github.com/lusor-ai/lusor) (922 today) gives agents real iPhones and Android devices in the cloud.

## Android App Development
Nothing new: no Android Developers Blog posts since Dec 17 and no AndroidX releases since Dec 21.

## Advertising and IAP
- **Google Play fees, effective Dec 31**: The new model separates a service fee from a 5% fee for using Google Play Billing. The service fee is reported as 10% on the first $1M a year, then 20% on new installs and 25% on existing ones. Whether every rate applies in all three countries is not confirmed, least of all for South Africa. **To do:** check the rates and any enrollment steps in Play Console Help. ([Google's fee page](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en), [PPC Land](https://ppc.land/google-play-developers-face-25-percent-fee-under-new-structure/), [Türkiye report](https://shiftdelete.net/en/google-play-turkiye-alternative-billing-lower-fees))
- **Criteo shareholders vote tomorrow, Dec 29**: Moving to the US needs two-thirds of votes cast. If that fails and the AppLovin deal ends as a result, Criteo owes AppLovin $30M. ([analysis](https://newmoonspecialsituations.substack.com/p/criteo-crto-applovin-us2750-cash))
- **Apple Group Purchases (about Dec 15)**: One buyer can now pay for up to 100 subscription seats. **If you have an iOS app:** this is reportedly on by default for auto-renewable subscriptions, so review it in App Store Connect. Invited members get no App Store transaction, so your server has to track their access. ([Apple](https://developer.apple.com/news/scale-subscriptions-with-group-purchases), [TechCrunch](https://techcrunch.com/2026/12/15/apple-expands-the-app-stores-business-model-by-letting-devs-offer-group-subscriptions/))

---
**Coverage limits:** arXiv, Hugging Face and several news sites were blocked by this session's network settings. Only GitHub and developer.android.com pages were read directly; everything else, including the papers, Play fees and Gemini Transcribe figures, rests on search summaries or third-party notes. No arXiv speech papers from Dec 25–28 turned up, but the listings could not be checked. Benchmark numbers are the authors' or vendors' own unless noted.
