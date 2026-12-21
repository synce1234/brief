# Morning Brief — December 21, 2026

*Few items are strictly from the last 24 hours; those are marked **[24h]**. The rest is from Dec 14–21. This is the evening edition and adds to the 11:31 UTC brief from today.*

## Top 3
1. **Claude Code 2.1.354 [24h]** makes Claude Opus 5.6 and Sonnet 5.6 the default Opus and Sonnet models on most plans.
2. **NeMo 3.1.0** cuts streaming ASR encoder latency from 22.5 ms to 4.4 ms per step in one NVIDIA benchmark.
3. **Android 18 will change garbage collection for every app**, whatever its target SDK. You can test now.

## Speech Recognition
- **NVIDIA NeMo Speech 3.1.0 (Dec 17)** — Adds serving and fine-tuning for Nemotron 3.5 Transcribe (offline, 40 languages), a SALM fine-tuning toolkit with 16 tutorials, CTC word timestamps, and opt-in CUDA graphs for cache-aware streaming (the latency figure above, on a GH200). Needs Python 3.12+ and PyTorch 2.7+; remote code loading is now off by default. This morning's brief had only a third-party report; it is now confirmed on GitHub. ([release notes](https://github.com/NVIDIA-NeMo/Speech/releases))
- **Streaming Contextual Biasing for On-Device Speech LLMs (arXiv 2612.27663, ~Dec 18)** — Lets a small streaming speech LLM use a long personal name list on the device, through a retrieval head. Claims the lowest entity error of any published streaming system on the IS21 benchmark. Based on search summaries, not the full paper. ([arXiv](https://arxiv.org/pdf/2612.27663))
- **Fish Audio Realtime1-Mini (Dec 14)** — Open-weight voice agent that takes speech in and outputs text or tool calls: a 35B MoE (3B active) plus a turn-detection model. No speech output in the open release. Commercial use is free below $500K annual revenue. ([Fish Audio](https://fish.audio/blog/fish-audio-realtime1-mini/))
- **sherpa-onnx** — v2.0.4 (Dec 9) adds w2v-BERT 2.0 CTC, Vosk-to-ONNX export and Zapformer transducers. On Dec 17 it also published ONNX builds of VoxNexus-MT-0.6B (translation), which has commercial-use conditions. ([releases](https://github.com/k2-fsa/sherpa-onnx/releases))
- **ESPnet 202612.post1 (Dec 8): security fix, upgrade advised** — Loading a malicious model bundle could run arbitrary code (GHSA-rhch-h54f-88x9). ([releases](https://github.com/espnet/espnet/releases))

## Competitive Landscape (commercial speech)
- **OpenAI GPT-Live-1.2 (Dec 18)** — Realtime voice model with live video input, available in the API and as the default voice model for paid ChatGPT tiers. ([OpenAI](https://openai.com/index/introducing-gpt-live-1-2/))
- **Meta Muse Realtime Voice (Dec 17)** — Now open to developers through Meta's API, LiveKit and Pipecat. ([9to5Mac](https://9to5mac.com/2026/12/17/meta-muse-realtime-voice-developers))
- **Tencent Hy ASR 3.0 (Dec 14)** — LLM-based ASR; Tencent claims better accuracy, dialect handling and use of context. ([Longbridge](https://longbridge.com/en/news/308671667))
- **Google / Apple** — No new speech recognition news found.

## AI Applications / Trending Models
- **Claude Code 2.1.354 (Dec 21) [24h]** — Beyond the new default models, adds sending and saving files through connectors and a `sandbox.filesystem.ask` setting. Version 2.1.353 (Dec 18) made skills from MCP servers generally available. ([releases](https://github.com/anthropics/claude-code/releases))
- **Google Gemini Helium (Dec 18)** — Coding and agent model replacing Gemini Hydrogen, reported at the same price: $1.50 in / $7.50 out per 1M tokens. Google claims 40% fewer output tokens on average. ([The New Stack](https://thenewstack.io/google-gemini-helium-model/), [pricing report](https://cryptobriefing.com/google-gemini-helium-pricing-launch/))
- **Meta Muse Glimmer 1.5 (Dec 18)** — 30B open-weight multimodal model for local coding and agents, Apache 2.0. Ships with `muse-inference`, an open-source local inference package. ([Meta](https://research.meta.ai/blog/muse-glimmer-1-5))
- **Mistral 5 Nano and Flash (Dec 17)** — Open-weight previews with 1M-token context: about 95B and 422B total parameters. Companies above $1B revenue and anyone hosting the models as a service need a commercial license. ([Mistral](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview), [DataCamp](https://www.datacamp.com/blog/mistral-5-nano-and-flash))
- **Hugging Face trending [24h]** — Qwen4-35B-A3B, DeepSeek-V4.1-Flash-1214, Mistral's Nano preview, LTX-2.5 (video) and Muse Glimmer 1.5. Audio entries: ACE-Music-V1-Flash and Fish Audio's realtime1-mini-thinker. ([third-party digest, Dec 21](https://github.com/datnguyenquy94/news-radar/issues/1452))
- **GitHub trending [24h]** ([list](https://github.com/trending?since=daily)):
  - [cinetic](https://github.com/Leonxlnx/cinetic) — launch films and motion design from code, +1,919 stars
  - [google/GNM](https://github.com/google/GNM) — parametric human models, +1,826
  - [VoiceStudio](https://github.com/debpalash/VoiceStudio) — local voice cloning, dubbing and transcription, +1,738
  - [anarlog](https://github.com/fastrepl/anarlog) — local-first AI meeting notes, +791

## Android App Development
- **Time-based garbage collection (Dec 17)** — Planned as the default on Android 18 for all apps. Reduce allocation churn, remove `System.gc()` calls, and don't use `Runtime.totalMemory()` or `freeMemory()` to predict collections. Test on a physical Pixel with Android 17 or on the Android 18 Beta. ([Android Developers Blog](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering))
- **Android 18 Beta 2 (Dec 17)** — Mainly bug fixes. Beta 1 listed app builds failing with build tools 38.0.0 rc1; the workaround is an older version such as 37.0.2, and Beta 2's fix list reportedly doesn't mention it. ([release notes](https://developer.android.com/about/versions/18/release-notes), [9to5Google](https://9to5google.com/2026/12/17/android-18-beta-2-everything-new/))
- **Android CLI and skills update (Dec 15)** — Compose Previews, Crashlytics signals, profiling and 40+ skills for AI coding agents. ([blog](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling))
- **Biometric 1.4.0 and Biometric Compose 1.4.0 (Dec 15)** — Biometric login library built for Compose. ([blog](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android))

## Advertising & IAP Trends
- **Google Play year in review (Dec 16)** — Main monetization points ([blog](https://developer.android.com/blog/posts/notes-from-google-play-2026)):
  - The default account recovery period is now 60 days. Google reports up to 18% less involuntary churn for top developers.
  - Rolling out: usage-based billing for AI features, multi-quantity subscriptions, and carts mixing subscriptions with one-time products.
- **AppLovin limits demand outside MAX (about November)** — Publishers on other mediation platforms reportedly can't create new AppLovin waterfall lines; existing ones stay. Unity LevelPlay is hit hardest, while AdMob bidding still works. No official AppLovin statement found. ([PPC Land](https://ppc.land/applovin-blocks-new-waterfall-lines-for-apps-on-rival-mediation/))
- **AppsFlyer (Dec 8)** — 2026 app marketing spend reached $142B: $102B on acquisition and $40.3B on retargeting. ([Advanced Television](https://www.advanced-television.com/2026/12/08/report-customer-acquisition-ad-spend-hits-102bn/))

---
*Checked directly: GitHub pages and the Android Developers Blog posts on garbage collection and Google Play. Other items rely on search summaries because arXiv, Hugging Face and some news sites were blocked in this session. Performance figures are the vendors' own claims.*
