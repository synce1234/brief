# Morning Brief — 2026-11-30 (Monday)

> **Window note:** The last 24 hours (US Thanksgiving weekend, Sat–Sun) were quiet. Several outlets (e.g. AiNews.com) paused Nov 26–28 and resume Dec 1. No major announcements dated Nov 29–30 turned up in the focus areas. The items below are the most significant developments from the **past ~2–3 weeks** that may have been missed. Several dates come from aggregators and may not match the primary source exactly.

---

## 🎙️ Speech Recognition

**Salesforce SOV-Transcribe-1: open-weight ASR, Apache 2.0 (Nov 12)**
A Whisper-large-v3 encoder paired with a Gemma 4 26B-A4B MoE LM (~26.6B total, ~4.6B active parameters). It does non-streaming ASR in 7 European languages on audio up to 30 minutes. It supports prompt-based **context biasing** (names, domain terms) and **style control** (verbatim vs. written form). Artificial Analysis reports an AA-WER of ~2.3%, the best among open-weight models. It is weaker on noisy earnings-call audio (~25.7% WER). Weights are on Hugging Face.
- [AlphaSignal](https://alphasignal.ai/news/salesforce-s-sov-transcribe-1-beats-every-open-weight-speech-model-at-2-3-error) · [OrcaRouter overview](https://www.orcarouter.ai/blog/sov-transcribe-1-salesforce-open-weights-speech-model)

**Reson8 Rumble-2-Flash: 0.5B multilingual ASR (Nov 18)**
A small speech-to-text model covering 40+ languages under Apache 2.0, with a reported 6.6% average WER on the Open ASR Leaderboard. Its size makes it a candidate for on-device or edge use.

**NVIDIA Nemotron 3.5 Transcribe: promptable transcription (Oct 28, still leading)**
An open-weight model that takes instructions before transcribing. It holds the lowest English average WER (~6.1%) among open models on the HF Open ASR Leaderboard. Commercial reference point: Microsoft's Azure AI Speech LLM 2607 (Sept) focused on multilingual and code-switched audio.
- [The New Stack](https://thenewstack.io/nvidia-nemotron-promptable-transcription/) · [Open ASR Leaderboard blog](https://huggingface.co/blog/open-asr-leaderboard)

**Related speech generation (Nov 12)**
- **Zyphra ZONOS3-Mini:** real-time voice cloning and steerable TTS, 43 languages, ~100M active parameters, Apache 2.0. [HF blog](https://huggingface.co/blog/Zyphra/zonos3-mini)
- **Haru-4B:** a speech-to-speech model under the NVIDIA Open Model License.

**Trend to watch:** ASR is converging on an **"audio encoder + LLM decoder"** design (Salesforce, NVIDIA, Cohere Transcribe earlier in 2026). Prompting for biasing and formatting is becoming a standard feature, which shrinks the gap with commercial APIs from Google and Apple.

---

## 🤖 AI Applications & Trending Models (Hugging Face / GitHub)

**Open-weight LLM releases (Nov 19–22)**
- **Thinking Machines Inkling 2 Mini** (~Nov 20–21): MoE with 26.4B total and 3.4B active parameters. Rated the best US open-weight model that fits a 64 GB Mac mini.
- **Tencent Hy4 / Hy4-flash** (Nov 19–20): open weights. One benchmark ties it with Kimi K3.1 Pro as the most accurate open model.
- **Sarvam-105B** (Nov 22), **Ayb-0.5-9B** (Nov 20) and **Baseten bison-1** (Nov 20) are also open-weight.
- Earlier in Nov: **Kimi K3.1 Pro** (Nov 5) and **DeepSeek V4.1 Flash** (early Nov).
- [Nov 2026 release tracker](https://www.nocode.mba/ai-release-tracker/2026/11) · [Plotly: best US open-weight models](https://plotly.com/blog/best-us-open-weight-models-2026/)

**HF trending snapshot (Nov 13)**
7 of the top 20 trending models are built on a **Qwen** base. Image, video, 3D, speech and segmentation models take 9 of the 20 slots. [Presenc AI](https://presenc.ai/research/huggingface-trending-models-november-2026)

**Frontier context (mid-Nov)**
Anthropic Claude Fable 5.2 (Nov 9) and OpenAI GPT-6.2 Astra/Sol (~Nov 18). In industry news, NVIDIA announced Jensen Huang's resignation as CEO (Nov 12). [The Neuron, Nov 18](https://www.theneuron.ai/digest/everything-that-happened-in-ai-today-wednesday-november-18-2026/)

---

## 📱 Android App Development

**Jetpack Compose November '26 release: Compose 1.13 stable**
- BOM `2026.11.01`. Requires **Kotlin 2.2+** and **compileSdk 37.1**.
- New: **progressive blur**, `LineHeightStyle.Mode.PerLine`, **Material 3 1.5.0**, and a static-analysis **performance skill** you run through the Android CLI.
- [Release post](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) · [Latest updates](https://developer.android.com/latest-updates)

**Android Studio:** a Stable update shipped Nov 5 and a Canary on Nov 16.

**Heads-up:** The Android Developers Blog **moved off Blogger** (Oct 15). The new home is [developer.android.com/blog](https://developer.android.com/blog), so update RSS feeds.

---

## 💰 Ads & IAP

No notable developments found in the last 24 hours. Cyber Monday (today) is a peak for seasonal IAP promotions and ad CPMs.

---

## ✅ Suggested follow-ups
1. Benchmark **SOV-Transcribe-1** and **Rumble-2-Flash** against your current ASR stack, especially Rumble-2-Flash for on-device latency.
2. Plan the Compose BOM 2026.11.01 upgrade. Check that the Kotlin 2.2 and compileSdk 37.1 requirements fit your toolchain.
3. Check the HF Open ASR Leaderboard for new entries once outlets resume coverage on Dec 1.
