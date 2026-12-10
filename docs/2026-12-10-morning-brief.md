# Morning Brief — 2026-12-10

Window: the last 24 hours (Dec 9–10, 2026). Releases from earlier in the week that are still relevant are marked *(this week)*.
Caveat: most items come from secondary trackers and digests, not first-party announcements. Check model names, figures and dates against official pages before relying on them.

---

## 1. Speech Recognition

**VoxNexus-ASR-v1: compact on-device streaming ASR (arXiv, Dec 9)** — NEW
Technical report releasing two Zipformer-based streaming models: Mandarin (~28M params) and English (~24M params), built for on-device use. The license is free for research and non-commercial use only. Worth a look as a mobile/edge baseline.
[arXiv 2612.14803](https://arxiv.org/abs/2612.14803)

**Cohere Transcribe 2 and Transcribe 2 Nano (Dec 7)** *(this week)*
Open-weight models: 2B params, plus a 450M Nano variant for edge use. Both cover 14 languages and support word-level timestamps, language ID, and verbatim or clean output. Trackers report an Apache-2.0 license and about 4.97% mean WER on the Open ASR Leaderboard (unverified).
[nocode.mba tracker](https://www.nocode.mba/ai-release-tracker/2026/12)

**Microsoft MAI-Transcribe-2.5 (Dec 3, public preview)** *(this week, competitor)*
Covers 65 languages and accepts up to 10,000 bias/hint keywords, which strengthens commercial contextual biasing.
[af.net release list](https://af.net/realtime/ai-model-releases-december-2026/)

**Fish Audio Transcribe Stream 2 (Dec 2)** *(this week, competitor)*
Real-time streaming ASR with turn detection, aimed at voice agents. Available through the API as `transcribe-stream-2`.

**VISAI OpenSpeech (Dec 1)** *(this week)*
337M-param encoder-decoder model for Thai, English and Chinese, with adjustable inference cost and a streaming variant. Weights and an ONNX inference server are released.
[VoiceVox news](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01)

**Toolkits (Whisper / NeMo / ESPnet / SpeechBrain):** I found no new releases in the window. NeMo's latest public models are still Canary-1B-v2 and Parakeet-TDT-0.6B-v3.

**Trend:** small open-weight ASR models for the edge (Transcribe 2 Nano, VoxNexus, OpenSpeech streaming) are increasingly competing with the commercial APIs.

---

## 2. AI Applications & Trending Models (HuggingFace / GitHub)

**HF trending (Dec 9 digest): Qwen4-35B-A3B leads** — Alibaba's MoE (35B total / 3B active) has about 7.2K likes and about 155K downloads. Quantized and "abliterated" variants are trending alongside it. Qwen3.8-27B, Lightricks LTX-2.5 (video) and Inkling-2-Mini are still on the board.
[news-radar Dec 9](https://github.com/datnguyenquy94/news-radar/issues/1330) · [Dec 10](https://github.com/datnguyenquy94/news-radar/issues/1343)

**Google:** Nano Banana 3 (image model) became generally available Dec 8, on the paid tier only. Gemini 4 Live is in developer preview. MedGemma 2, built on Gemma 4, came out Dec 1. *(this week)*
[opper.ai tracker](https://opper.ai/model-releases)

**OpenAI:** GPT-6.2 Cyber was announced Dec 1 with early access. **Heads-up: the gpt-5 family, o3 and o3-pro shut down in the API on Dec 11 (tomorrow).** Migrate any remaining calls.
[llmgateway timeline](https://llmgateway.io/timeline)

**ByteDance:** No confirmed December launch. Seed Audio 1.5 (Nov 30) is the latest item listed.

**GitHub trending:** No December roundup yet. November's leaders were multi-agent coding tooling (t3code, orca) and skills collections.
[Analytics Vidhya Nov 2026](https://www.analyticsvidhya.com/blog/2026/11/top-github-repositories-november-2026/) · [OSS Insight live](https://ossinsight.io/trending/ai)

---

## 3. Android Development

**Android Developers Blog (Dec 9): "Compose first"** — NEW
Compose is now used by more than 72% of the top 1,000 apps. Views are in maintenance mode, as announced at I/O 2026. The blog also has a companion post on migrating Views UI to Compose with Android Studio.
[Android Developers Blog](https://developer.android.com/blog/latest)

**Compose 1.13.1 stable plus 1.14.0-alpha02 (Dec 2)** *(this week)*
- Runtime, Foundation, UI, Material and Animation are at 1.13.1. Material3 1.6.0-alpha02 and Biometric 1.4.0 also shipped.
- **Breaking:** Compose now targets compileSdk 37, which **requires AGP 9.2.0 or later**.
- `snapshotFlow` moves to the `androidx.compose.runtime` namespace in the 1.14 alphas.
- Remote Compose 1.0.0-alpha25 also shipped.
[Compose Runtime release notes](https://developer.android.com/jetpack/androidx/releases/compose-runtime)

---

## 4. Ads & IAP

There was no AdMob or Google Play announcement in the window. The background trend continues: gaming IAP revenue is down about 2% in H1 2026 while ad spend hit record highs. AppLovin and AdMob together hold about 65% of mobile-gaming ad revenue, and AdMob reports hybrid (ads + IAP) adoption up more than 50% year over year.
[Mobile Marketing Reads](https://www.mobilemarketingreads.com/mobile-gaming-in-app-purchase-revenue-declined-2-in-h1-2026-as-ad-spend-reached-new-highs/)

---

## Competitive Landscape (Google / Apple / commercial ASR)
- **Google:** No new speech product in the window. Gemini 4 Live (voice) is expanding into Search.
- **Apple:** Nothing new found.
- **Commercial ASR APIs:** Microsoft (MAI-Transcribe-2.5), Cohere (Transcribe 2) and Fish Audio all shipped this week, so the field is crowded heading into year-end.

## Action items
1. Read the VoxNexus-ASR-v1 report as an on-device streaming baseline.
2. Evaluate Cohere Transcribe 2 Nano (450M, open weights) against your edge ASR.
3. If you plan to bump Compose to 1.13.1, upgrade AGP to 9.2.0 first.
4. Check that you have no remaining OpenAI gpt-5/o3 API calls before Dec 11.
