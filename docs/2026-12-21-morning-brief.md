# Morning Brief — December 21, 2026

*The routine started on Dec 18 and was interrupted, so this brief covers roughly Dec 14–21.*

## Speech Recognition
- **Tencent Hy ASR 3.0 (Dec 14)** — Tencent Hunyuan's new ASR is built on the Hy3 LLM, with the audio encoder, adapter and LLM working together. Claimed gains: overall accuracy, using context to tell similar words apart, 9 Mandarin dialect regions, and difficult audio conditions. ([longbridge.com](https://longbridge.com/en/news/308671667), [Baidu Baike](https://baike.baidu.com/en/item/Tencent%20Hunyuan%20Hy%20ASR%203.0/8597014))
- **VoxNexus-ASR-v1 (arXiv 2612.14803, revised Dec 16)** — technical report on compact streaming ASR that runs on the device. Releases open-weight Zipformer transducers: zh-28M and en-24M. The license is non-commercial, research and evaluation only. Relevant if you ship ASR inside a mobile app. ([arxiv.org](https://arxiv.org/html/2612.14803v1))
- **Cohere Transcribe 2 / Transcribe 2 Nano (early Dec, updated Dec 7)** — two open-weight ASR models from Cohere. ([releases.fru.dev](https://releases.fru.dev/companies/cohere/2026-12))
- **NVIDIA NeMo Speech v3.1.0 (reported Dec 17)** — adds SALM (speech-augmented LM) fine-tuning. Only a third-party changelog reports this; check NVIDIA's GitHub releases page. ([aitoolchain.io](https://aitoolchain.io/tools/nemo-speech/))
- **ESPnet 202612.post1 (Dec 8)** — new CalVer release on PyPI. It continues the OWSM work: Whisper-style multilingual ASR, translation, language ID and timestamps. ([pypi.org](https://pypi.org/project/espnet/202612.post1/))
- No new releases from Whisper or SpeechBrain this window.

## Competitive Landscape (Google / Apple / commercial ASR)
- Nothing new found from Google or Apple this window. Apple's Gemini-based Siri, which improves dictation and recognition, continues to roll out. ([aibusiness.com](https://aibusiness.com/speech-recognition/apple-taps-google-gemini-siri), [macrumors.com](https://www.macrumors.com/2026/04/22/google-gemini-powered-siri-2026/))
- Commercial ASR keeps moving toward open weights and LLMs. Cohere (open weights) and Tencent (built on an LLM) both shipped this month.

## AI Applications / Trending Models (Hugging Face, GitHub)
- **Qwen4-35B-A3B family (released Dec 4)** holds the top of HF trending as of Dec 20. The base model and many quantized versions fill the top spots, and a coding-distilled variant is also popular. ([news-radar Dec 20](https://github.com/datnguyenquy94/news-radar/issues/1442), [Wikipedia: Qwen](https://en.wikipedia.org/wiki/Qwen))
- **DeepSeek-V4.1**: quantized builds and community fine-tunes are trending. ([news-radar Dec 17](https://github.com/datnguyenquy94/news-radar/issues/1414))
- Also trending: **Amazon Ergo** (1.1T params, Dec 1), **LTX-2.5** (Lightricks video), and **thinkingmachines/Inkling-2-Mini-Base** (MoE). ([HF blog: State of Open Source Fall 2026](https://huggingface.co/blog/huggingface/state-of-os-hf-fall-2026))
- GitHub trending is still mostly agent tooling: orchestration, AI pentesting and agents, plugin harnesses. No December weekly roundup was found yet. ([Analytics Vidhya, Nov 2026](https://www.analyticsvidhya.com/blog/2026/11/top-github-repositories-november-2026/), [trendshift.io](https://trendshift.io/weekly/2026/47))

## Android App Development
- **Compose 1.14.0-alpha03 (Dec 16)** follows Compose 1.13.1 stable and 1.14.0-alpha02 from Dec 2. ([Compose Runtime release notes](https://developer.android.com/jetpack/androidx/releases/compose-runtime))
- **Biometric 1.4.0 + new Biometric Compose 1.4.0 (Dec 15)**: there is now a Compose-native biometric auth library. ([Android Developers Blog](https://developer.android.com/blog/latest))
- **Android Developers Blog posts:** Android CLI updates (Dec 15), using your AI coding agent to find Compose performance problems, and migrating Views UI to Compose with Android Studio (Dec 9). Views is now in maintenance mode. ([developer.android.com/blog](https://developer.android.com/blog))
- No Android Studio release found this month.

## Advertising & IAP Trends
- **AppsFlyer annual data trends report (Dec 8)**: 2026 app marketing spend totals **$142B**. That is $102B on user acquisition and $40.3B on retargeting, based on 67B paid installs across 45K apps. ([advanced-television.com](https://www.advanced-television.com/2026/12/08/report-customer-acquisition-ad-spend-hits-102bn/), [AppsFlyer](https://www.appsflyer.com/resources/reports/app-marketing-monetization-report/))
- Context: Sensor Tower's Q2 2026 all-app IAP revenue was $43.6B (+5.3% YoY). Gaming IAP fell 2% in H1, while gaming ad spend rose 8%. ([pocketgamer.biz](https://www.pocketgamer.biz/global-mobile-iap-revenue-reached-436bn-up-53-year-on-year/))
