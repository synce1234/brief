# Morning Brief: December 22, 2026

Items marked 🆕 are from Dec 21–22. Everything else is recent context since the last brief (Sep 3), with its date.

## Top 3
1. 🆕 **Claude Code 2.1.354 changes your default models** to Opus 5.6 / Sonnet 5.6 and resets effort to medium.
2. **Two on-device ASR releases to evaluate for Android**: Cohere Transcribe 2 Nano (450M, Apache 2.0) and VoxNexus-ASR-v1 (24M/28M, non-commercial license).
3. **Google Play deadlines are close**: developer verification starts going global in January 2027, and foldable quality rules can block app updates from April 2027.

## Speech Recognition
No ASR release or paper dated Dec 21–22 turned up. Recent items:

- **Cohere Transcribe 2 and 2 Nano (Dec 7)**: Open weights, Apache 2.0, 14 languages, word timestamps. Cohere reports 4.39% WER (2B) and 5.22% (450M Nano) on the English Open ASR Leaderboard. Nano is much weaker on code-switching (14.91% vs 7.05%), and a third-party write-up says neither model streams natively. ([Cohere](https://docs.cohere.com/changelog/transcribe-2), [model card](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano), [kju.ai](https://kju.ai/story/cohere-releases-two-open-weight-speech-recognition-models))
- **VoxNexus-ASR-v1 (paper v2, Dec 16)**: Zipformer transducers for Mandarin (28M) and English (24M). One set of weights does both 0.96 s streaming and offline decoding. The authors report 8.03% offline WER for English, against 8.39% for Whisper large-v3-turbo. Free for research and evaluation only. ([arXiv 2612.14803](https://arxiv.org/abs/2612.14803), [summary](https://ibl.ai/blog/voxnexus-24m-speech-model-beats-whisper-turbo-what-it-measured.md))
- **Paper: "Better Selection, Worse Recognition?" (Dec 16)**: A warning for N-best distillation. Listwise KL made a transducer better at picking candidates, but free-decoding CER rose from 6.16% to 8.60%. ([arXiv 2612.26096](https://arxiv.org/abs/2612.26096))
- **ESPnet 202612.post1 (Dec 8)**: Security fix. Loading an untrusted model bundle could run arbitrary code (GHSA-rhch-h54f-88x9). Upgrade if you load third-party bundles. ([releases](https://github.com/espnet/espnet/releases))
- **sherpa-onnx 2.0.4 (Dec 9)**: Adds w2v-BERT 2.0 CTC, icefall Zapformer and VOSK model support. Version 2.0.2 added forced alignment, including Java/Kotlin bindings. ([releases](https://github.com/k2-fsa/sherpa-onnx/releases))
- **NVIDIA NeMo Speech**: Nemotron 3.5 Transcribe (October) is an open-weight offline speech LLM covering 40 languages and recordings up to one hour. ([repo](https://github.com/NVIDIA-NeMo/Speech))
- **No new release**: OpenAI Whisper (still v20250625) and SpeechBrain (v1.1.2, Oct 14).

## Competitive Landscape
- **Tencent Hy ASR 3.0 (Dec 14)**: Mandarin, English, Cantonese and Chinese dialects. Reports conflict on whether the weights are open. ([Baiduwiki](https://baike.baidu.com/en/item/Hy%20ASR%203.0/8596906))
- **Apple iOS 27.3 (Dec 14)**: Siri AI adds Traditional Chinese, Vietnamese, Turkish and Norwegian, plus cross-app actions. Siri AI usage limits are in effect, and Siri Recap and Live Rewind did not ship. ([MacRumors](https://www.macrumors.com/2026/12/14/apple-releases-ios-27-3/), [TechCrunch](https://techcrunch.com/2026/12/14/apple-says-siri-recap-and-live-rewind-wont-ship-with-its-latest-software-update/))
- **OpenAI GPT-Live-1.2 (week of Dec 14)**: Now runs ChatGPT voice mode, with full-duplex video. ([SiliconANGLE](https://siliconangle.com/2026/12/18/foundation-friday-google-openai-and-meta-release-new-ai-models/))
- **AssemblyAI (Dec 8)**: Existing accounts on Universal-3 Pro or 3.5 Pro that don't set `speech_models` were moved to STT-3.7. ([AssemblyAI](https://www.assemblyai.com/blog/assemblyai-vs-deepgram))
- **Soniox**: v5 models were due to retire Dec 15, with traffic routed to v6 (60+ languages, $0.12/hour). ([MarkTechPost](https://www.marktechpost.com/2026/11/03/soniox-stt-v6-agent-text-input-echo-cancellation/))
- **Google**: No new speech-to-text announcement found.

## AI Applications and Trending Models
- 🆕 **Claude Code 2.1.354 (Dec 21)**: Adds Opus 5.6 and Sonnet 5.6 as defaults on most plans, with 1M context. Saved 5.5 picks migrate, and effort starts at medium. Enterprise admins must enable the new models. Versions 2.1.355 and 2.1.356 (Dec 22) list only bug fixes. ([releases](https://github.com/anthropics/claude-code/releases))
- **Claude Code 2.1.353 (Dec 18)**: Skills served from MCP servers are now generally available. ([releases](https://github.com/anthropics/claude-code/releases))
- 🆕 **OpenAI GPT-6.2 Cyber (Dec 21)**: Released only to vetted security defenders. ([TechCrunch](https://techcrunch.com/2026/12/21/openai-is-loosening-restrictions-on-its-models-for-cybersecurity-pros))
- **Google Gemini Helium (Dec 18)**: Midrange model replacing Gemini 4 Hydrogen. Google says some coding tasks cost up to 30% less. ([SiliconANGLE](https://siliconangle.com/2026/12/18/foundation-friday-google-openai-and-meta-release-new-ai-models/))
- **Meta Muse Glimmer 1.5 (about Dec 18)**: 30B open model under Apache 2.0, built to run agents locally. Shipped with an open-source inference engine, muse-inference. ([Meta](https://research.meta.ai/blog/muse-glimmer-1-5))
- **Qwen4-35B-A3B (about Dec 4)**: First open-weight Qwen4 model, Apache 2.0. ([cellcog.ai](https://cellcog.ai/blog/qwen4-35b-a3b/))
- **ByteDance Seedance 2.6 (December)**: Video model with flagship and Flash API tiers. ([AIBase](https://news.aibase.com/flash/13641112513914834))

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)):

| Repo | What it is | Stars today |
|---|---|---|
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Computer-use agent and CLI | 2,494 |
| [google/GNM](https://github.com/google/GNM) | Parametric human models | 2,300 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Launch films generated from code | 1,932 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | Local-first AI meeting notepad | 803 |

## Android App Development
- 🆕 **Media3 1.12.0-rc02 (Dec 21)**: Fixes offloaded audio playback losing up to 10 seconds from the reported position, plus Cast and MediaRouter crashes. Patch releases 1.11.2, 1.10.2 and 1.9.5 came out the same day. ([release notes](https://developer.android.com/jetpack/androidx/releases/media3))
- **Developer verification goes global from January 2027**: Starts with seven distributors, including Google Play, Galaxy Store and Xiaomi. **Action:** check that your identity and apps are registered. ([post](https://developer.android.com/blog/posts/android-developer-verification-2027))
- **Foldable quality rules from April 2027**: Apps below Tier 3 of the adaptive quality guidelines can't publish or update on Google Play. Foldable screenshots are also required. ([post](https://developer.android.com/blog/posts/google-play-adaptive-quality-standards))
- **Garbage collection is changing (Dec 17)**: Time-based triggering is planned as the default on Android 18 for all apps, regardless of target SDK. Testable now on Pixels with Android 17 or on the Android 18 beta. Avoid `System.gc()` and reduce allocation churn. ([post](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering))
- **Android CLI (Dec 15)**: Now covers Compose previews, Crashlytics signals and profiling, with 40+ skills for coding agents. ([post](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling))
- **ML Kit Decisions API alpha (Dec 8)**: On-device decisions using Gemini Nano 4. ([post](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api))
- **Compose**: Stable is 1.13 (November '26 release); 1.14.0-alpha03 landed Dec 16. ([post](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release))
- **Android 18 Beta 1 (Dec 4)**: Starts a biweekly beta cycle. ([post](https://developer.android.com/blog/posts/the-first-beta-of-android-18))

## Advertising and IAP
Nothing dated Dec 21–22 turned up. Recent items:

- **Non-gaming apps lead IAP**: $24.4B in Q3 2026, up 14.6% year over year, while mobile game IAP fell 6.9%. ([Sensor Tower](https://sensortower.com/blog/q3-2026-digital-market-index))
- **AppLovin takes first place on Android ad monetization**: Share rose from 23% to 29% in a Q3 benchmark, while AdMob slipped from 25% to 22%. ([Tenjin](https://tenjin.com/blog/ad-mon-gaming-2026/))
- **AppLovin restricts rival mediation (mid-November)**: Publishers on AdMob or Unity LevelPlay reportedly can't create new AppLovin waterfall lines. Check this if you use hybrid mediation. ([PPC Land](https://ppc.land/applovin-blocks-new-waterfall-lines-for-apps-on-rival-mediation/))

---
**Coverage limits:** arXiv, Hugging Face, Android Weekly, the Play Console policy page and several news sites were blocked by this session's network settings. Items citing them, and most non-GitHub, non-Android items, rest on search summaries, not the original pages. Hugging Face trending and the newest arXiv listings could not be checked. Benchmark numbers are the vendors' or authors' own.
