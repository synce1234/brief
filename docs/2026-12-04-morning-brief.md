# Morning Brief: 2026-12-04 (Friday)

> Window: roughly Dec 3–4, 2026. Several items come from aggregators and catalog listings, so their dates are marked "unconfirmed" where no first-party announcement was found.

## 🎙️ Speech Recognition

**Quiet 24 hours for first-party ASR launches.** No new release was found from OpenAI Whisper, ESPnet, NeMo or SpeechBrain, and no new ASR paper with open weights was found on arXiv eess.AS.

- **VISAI OpenSpeech: Thai/English/Chinese encoder-decoder ASR (reported Dec 1)**: A 337M-parameter model with a streaming variant and adjustable inference cost. The weights are being released along with an ONNX inference server that supports word boosting and WebSocket streaming. *Worth a look for low-resource and multilingual on-device ASR.* ([report](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01))
- **New commercial STT listings on OpenRouter (Dec 1–3, unconfirmed)**: Microsoft *Azure LLM Speech* (100+ languages, diarization, timestamps, phrase lists), *Fish Audio Transcribe 2 Pro*, and *Gemini 3.5 Transcribe*. These dates are probably when the models were added to the catalog, not when they launched. Gemini 3.5 Transcribe launched in public preview on Aug 26 and powers Gboard's Rambler dictation. ([OpenRouter STT collection](https://openrouter.ai/collections/speech-to-text-models), [Gemini 3.5 Transcribe docs](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-transcribe))

### Competitive landscape (Google / Apple / commercial)
- **Google**: Gemini 3.5 Transcribe is spreading to more surfaces (Gboard Rambler, Antigravity, Chrome coming). It handles 85+ languages, code-switching, diarization and filler-word cleanup. It is the main commercial benchmark to track. ([9to5Google](https://9to5google.com/2026/08/26/gemini-3-5-transcribe/))
- **Apple**: No new announcement in the window.
- **Microsoft**: Azure LLM Speech showing up on OpenRouter points to a push into LLM-based fast transcription (unconfirmed).

## 🤖 AI Applications & Trending Models

### Hugging Face trending
- **Lightricks/LTX-2.5**: Diffusion model for image-to-video and text-to-video. It is at the top of today's trending digest (~13.9k likes).
- **Qwen3.8-27B (Alibaba)**: Now the most-liked model on Hugging Face (~20.8k likes). ([The Decoder](https://the-decoder.com/alibabas-qwen3-8-27b-becomes-hugging-faces-most-liked-model/))
- **Inkling-2-Mini**: Four GGUF and quantized variants are in the top 30, which shows strong demand for running it locally.
- **Also trending**: ibm-granite/granite-docling-v2-2b (document parsing), Ternary-Bonsai, Kandinsky-ImageSR-2.0, MiniCPM5-15B-A2.5B, and a quantized Qwen4-35B-A3B MoE build for MLX.
- Sources: [HF trending](https://huggingface.co/models?sort=trending), [news-radar digest 12-04](https://github.com/datnguyenquy94/news-radar/issues/1280)

### GitHub trending
- **obra/superpowers**: Top of today's AI list (~332k stars, about +900 in a day). It is a skills library for coding agents.
- **Firecrawl**: Connects agents to the web. Still trending.
- **mvanhorn/last30days-skill**: An agent skill for social search.
- **TauricResearch/TradingAgents**: Multi-agent LLM framework for financial research (~124.8k stars).
- **thedotmack/claude-mem**: Persistent memory tooling for Claude Code. On the weekly list.
- Sources: [GitHub trending weekly](https://github.com/trending?since=weekly), [gittok AI trends 12-04](https://github.com/Chestnuts-Sisyphus/gittok/issues/2188)

## 📱 Android App Development
- **Android 17 QPR2 is live in AOSP (Dec 3)**: The source for the quarterly platform release is now public. It is a minor SDK release with no planned behavior changes, but it adds call-forwarding confirmation restrictions and changes how self-broadcasts are delivered. ([blog](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp), [release notes](https://developer.android.com/about/versions/17/qpr2/release-notes))
- **Vulkan for high-performance Android gaming (Dec 2)**: A how-to on moving rendering to Vulkan. ([blog](https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming))
- **Wear OS 7.1 + Compose library updates (Dec 2, from the Latest Updates page)**: Adds third-party media controls for bridged phone sessions, notification ranking sync, and emulator support for one-handed gestures. ([latest updates](https://developer.android.com/latest-updates))
- **Recent and still relevant**:
  - Jetpack Compose November '26 release (Compose 1.13) is stable.
  - Google Play's adaptive and large-screen quality requirements take effect in April 2027.
  - Android developer verification expands in 2027.

## 💰 Ads & IAP
- No notable developments found in the last 24 hours.

---
*Generated automatically. Rankings and star counts change quickly, so check them against the live pages.*
