# Morning Brief — December 1, 2026

## Speech Recognition
- **VISAI OpenSpeech (arXiv, Nov 30)** — 337M-parameter encoder-decoder ASR for Thai, English and Chinese with *adjustable inference cost* (trade accuracy for speed at runtime). The abstract says the weights are released. ([arxiv.org/abs/2611.41102](https://arxiv.org/abs/2611.41102))
- **GigaAM-v4 + GigaAM-Multilingual-v2 (Salute Developers, Nov 27, MIT)** — new open ASR models. GigaAM-v4 covers RU/EN and reports 5.99% average Russian WER, against 16.01% for Whisper large-v3 (vendor numbers). ([voiceaispace.com W48](https://www.voiceaispace.com/news/voice-ai-news-2026-11-29-w48))
- **Reson8 Rumble-2-Flash** — 0.5B ASR model, now open-sourced under Apache 2.0. **Salesforce SOV-Transcribe-1** — open-weight, non-streaming ASR. ([nocode.mba tracker](https://www.nocode.mba/ai-release-tracker/2026/11))
- **Duplex v0 (RightNow AI)** — open full-duplex speech model, reportedly trending on Hugging Face. ([zerohour.day](https://zerohour.day/item/381fd226fe09c2bcc2ed0a2deca79944bd7392a2))
- **Open ASR Leaderboard (EN)** — NVIDIA Nemotron 3.5 Transcribe leads the open models at 6.13% avg WER, just ahead of Qwen3-ASR 1.7B at 6.15% (secondary source; check the live board). ([forasoft.com](https://www.forasoft.com/blog/article/speech-recognition-natural-language-processing))
- **Maya Transcribe (Nov 2)** — Hindi/Hinglish ASR fine-tuned from Qwen3-ASR 0.6B, Apache 2.0. Another sign that Qwen3-ASR is becoming a popular base for fine-tunes.

## Competitive Landscape (Google / Apple / commercial ASR)
- **Amazon Transcribe Turbo (preview, Nov 25)** — next-gen speech-to-text model, plus semantic turn-taking and runtime ASR hints for voice agents. ([nocode.mba](https://www.nocode.mba/ai-release-tracker/2026/11))
- **ElevenLabs Scribe v3 / Scribe v3 Live (Nov 10)** — real-time transcription with speaker diarization and context-aware turn detection.
- **Microsoft Azure Speech** — real-time multichannel STT is now generally available (Nov 9).
- **Google** — offline ASR (100+ languages) and TTS were added to AI Edge Gallery and its developer tools (Nov 10), which matters for on-device Android speech. Voice Remixing was added to Gemini 3.8 Flash TTS (Nov 4). ([androidauthority.com](https://www.androidauthority.com/google-introduces-gemini-audio-3703443/))
- **Apple** — a roundup headline says Siri AI was opened to all developers. No details were found, so treat it as unverified. ([voiceaispace.com W45](https://www.voiceaispace.com/news/voice-ai-news-2026-11-08-w45))
- **Hume AI** shut down its TTS/EVI APIs on Nov 13. If you depended on them, migrate.

## AI Applications / Trending Models (Hugging Face, GitHub)
- **Late-Nov open-weight releases:** Sber **GigaChat 4** (708B total / 41B active MoE, MIT-style weights, Nov 27), Sand AI **MAGI-2 Preview** (video, Nov 27), Yandex **AliceAI Foundation 80B** on HF, Tencent **Hy-MT3** translation model (Nov 24). ([explainx.ai](https://explainx.ai/blog/topics/open-models))
- **Trending on HF:** Ling 3.2 Air (inclusionAI), Arete 27B (NousResearch), Apple DepthPro2, Ternary Bonsai 2.5 27B GGUF (prism-ml; ternary weights aimed at local coding agents), Inkling-2-Mini GGUF. ([indiesignals.net](https://indiesignals.net/trends/huggingface), [dailylaunch.org](https://dailylaunch.org/source/hugging-face))
- **Kimi K3.1 Pro** weights are on HF (early Nov). **Qwen4**: still no open weights confirmed. ([tech-insider.org](https://tech-insider.org/qwen4-four-variants-no-confirmed-open-weights-alibaba-2026/))
- One tracker counts 63 model releases in November, 35 of them open-weight. ([af.net](https://af.net/realtime/ai-model-releases-november-2026/))
- GitHub trend: agent harnesses, coding agents and AI routing gateways still dominate the trending lists. ([glukhov.org](https://www.glukhov.org/developer-tools/comparisons/trending-open-source-ai-projects/))

## Android App Development
- **Jetpack Compose November '26 release is stable** (Nov 18). ([Android Developers Blog](https://developer.android.com/blog/latest))
- **Developer verification expands in 2027** (Nov 19). The first enforcement went live Sept 30 in BR/ID/SG/TH; more regions follow next year.
- **Google Play adaptive app quality requirements** (Nov 18) take effect **April 2027**, with large-screen/foldable expectations. Plan for them now.
- R8 keep-rules guidance for library authors (Nov 17). Android XR dev tools and an open-source Sign in with Google plugin for Unity (Nov 6–10).
- Google Play services v26.47 and the November system updates. ([9to5google.com](https://9to5google.com/2026/11/30/november-2026-google-system-updates/))

## Advertising & IAP Trends
- **Sensor Tower Q3 2026 Digital Market Index**: ChatGPT overtook TikTok as the #1 app worldwide by IAP revenue. Spending is consolidating around non-gaming utility apps and disciplined monetization. ([sensortower.com](https://sensortower.com/blog/q3-2026-digital-market-index))
- **AppsFlyer**: store subscription revenue +105% YoY, against IAP +29% and ads +14%. In gaming, 59% of IAP revenue comes from paid installs, while non-gaming subscription revenue is 70% organic. ([appsflyer.com](https://www.appsflyer.com/resources/reports/app-marketing-monetization-report/?lang=en-US))

---
*Coverage of the last 24 hours was thin, partly because of the US holiday week. This brief covers mostly the past ~7 days, with a few earlier November items for context. Most items come from aggregators and have not been checked against primary vendor sources.*
