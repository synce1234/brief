# Morning Brief — December 14, 2026

## Speech Recognition
- **Tencent Hy ASR 3.0 (reported Dec 14)** — A news aggregator reports that Tencent Hunyuan released Hy ASR 3.0, built on the Hy3 LLM (audio encoder + adapter + LLM trained jointly) for noisy, real-world audio. The **preview** launched Aug 4, 2026 with self-reported WER of about 3% (Mandarin 3.34%, English 2.62%, Cantonese 3.12%), coverage of 10 dialect regions, and hotword injection, available via the Tencent Cloud API. I couldn't find a primary Tencent post confirming a December GA, so it's unverified. ([longbridge.com](https://longbridge.com/en/news/308671667), [alphasignal.ai](https://alphasignal.ai/news/tencent-s-hy-asr-3-0-understands-what-you-meant-not-just-what-you-said), [news.qq.com](https://news.qq.com/rain/a/20260804A0CLVP00))
- **VoxNexus-ASR-v1 (arXiv 2612.14803, ~Dec 9–10)** — Compact open-weight streaming ASR models for Mandarin and English. One set of weights handles both 0.96 s causal streaming and offline decoding. The 24M English model reports 8.03% offline / 9.00% streaming WER on the Open ASR leaderboard sets: better than Whisper large-v3-turbo and close to Canary-1B-v2. Highly relevant for on-device Android ASR. ([arxiv.org](https://arxiv.org/abs/2612.14803))
- **Cohere Transcribe 2 + Transcribe Nano (Dec 7)** — Open-weight models under Apache 2.0, with weights on Hugging Face: 2B params, plus a 450M "Nano" built for consumer devices. Already on HF trending (Dec 12 digest). Claims that it tops benchmarks come from a single blog post. ([aiplusinfo.com](https://www.aiplusinfo.com/blog/cohere-transcribe-2-open-speech-recognition/))
- **VISAI OpenSpeech (~Dec 1)** — 337M encoder-decoder ASR for Thai, English and Chinese with adjustable inference cost, plus a streaming variant. Ships an ONNX server with word boosting and WebSocket streaming. ([voicevox.ai](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01))
- **Repos (Whisper / ESPnet / NeMo / SpeechBrain):** no new releases surfaced in the last 24h. The most recent NVIDIA item is still Nemotron 3.5 Transcribe (tech report dated Oct 28). ([research.nvidia.com](https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Transcribe-Technical-Report.pdf))

## Competitive Landscape (Google / Apple / commercial ASR)
- No new Google or Apple speech-recognition announcements found in the last 24h.
- Commercial pressure is coming from open weights instead: Cohere (Transcribe 2), Tencent (Hy ASR 3.0) and compact on-device models such as VoxNexus are narrowing the gap with cloud ASR APIs.

## AI Applications / Trending Models (Hugging Face, GitHub)
- **OpenAI GPT-6.3 Astra (Dec 11)** — Rolling out in ChatGPT and Codex for paid tiers, and coming to the API as `gpt-6.3-astra`. Reported at #2 on the Artificial Analysis intelligence index. ([cnbc.com](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [stocktwits.com](https://stocktwits.com/news-articles/markets/equity/analysts-lower-orcl-price-target-but-remain-constructive-ahead-of-oracle-s-q2-report-open-ai-s-new-ai-model-launch-soothes-sentiment/cN5vo4nR9Cs))
- **DeepSeek V4.1-Flash (~Dec 14, unconfirmed)** — Listed on a release ticker as a 763B "Flash" model co-trained on Huawei Ascend chips. Not confirmed by a primary source. ([pricepertoken.com](https://pricepertoken.com/news/model-releases))
- **Microsoft MAI Code 2.1 (Dec 10)** — Coding model that scores 53 on the AA Coding Agent Index. Coming to GitHub Copilot and Foundry "very soon". ([aiweekly.co](https://aiweekly.co/ai-news-today))
- **Google DeepMind AlphaFold Kinome (Dec 10)** — An AlphaFold 3-based model that predicts kinase–phosphosite relationships. ([aiweekly.co](https://aiweekly.co/ai-news-today))
- **HF trending (Dec 14 digest):** The **Qwen4-35B-A3B** family dominates, with many GGUF quants; the unsloth GGUF has about 28.5M downloads. **Lightricks LTX-2.5** (real-time video) leads non-LLM likes, and **baidu/Unlimited-SVG** and **CohereLabs/cohere-transcribe-2.0** are also trending. These figures come from a third-party digest. ([github.com/datnguyenquy94/news-radar #1380](https://github.com/datnguyenquy94/news-radar/issues/1380), [#1363](https://github.com/datnguyenquy94/news-radar/issues/1363))
- **ByteDance Seed:** nothing new this week. The latest is Doubao Seed Evolving (Nov 2). ([epoch.ai](https://epoch.ai/models/doubao-seed-evolving-nov-2026))

## Android App Development
- No new posts found on the Android Developers Blog in the last 24h. The blog moved off Blogger in mid-October, to [developer.android.com/blog](https://developer.android.com/blog).
- **Jetpack Compose:** the latest stable is still the **November '26 release (Compose 1.13)**, which adds progressive blur and a per-line line-height mode and requires Kotlin 2.2+ and compileSdk 37.1. No December '26 release has been announced yet. ([developer.android.com](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release))

## Advertising & IAP Trends
- **AppsFlyer (Dec 8):** total app marketing spend for 2026 is about $142B: $102B on user acquisition plus $40.3B on retargeting. Partly a full-year projection. ([advanced-television.com](https://www.advanced-television.com/2026/12/08/report-customer-acquisition-ad-spend-hits-102bn/))
- **ChatGPT ads as a UA channel:** non-organic installs from ChatGPT ads grew 182% from September to October. A new channel worth watching. ([appsflyer.com](https://www.appsflyer.com/resources/reports/app-marketing-monetization-report/?lang=en-US))
- Ongoing trends: 59% of gaming IAP revenue comes from paid installs, while non-gaming subscription revenue is about 70% organic. Non-game IAP is the main growth engine.

---
*Last-24h coverage was thin for Android and for Google/Apple ASR. Several items are from the past week, and aggregator-only claims are marked as unverified.*
