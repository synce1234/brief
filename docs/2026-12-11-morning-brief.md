# Morning Brief — 2026-12-11 (Friday)

> Window: the past ~24h, with a few earlier items from this week for context. Several figures come from vendor claims or aggregators and have not been checked independently.

---

## 🎙️ Speech Recognition (top priority)

### Google launches Gemini Transcribe 1 and Gemini Transcribe Live 1 (Dec 10) — *competitor*
Two new speech-to-text models replace Google's earlier ones and cost **37% less per minute**. **Transcribe 1** handles recordings up to **8 hours** in **93 languages**. **Transcribe Live 1** handles real-time voice agents and phone audio in **88 languages**. Both accept up to **1,000 custom terms**. They are available now in the Gemini API and AI Studio, with Chrome and Antigravity support coming next. One report cites a 2.6% streaming WER from Artificial Analysis. Sources disagree on some details.
- [BetaNews](https://betanews.com/article/gemini-transcribe-speech-to-text/) · [N環球](https://nglobenews.com/en/article/us-google-gemini-transcribe-1-live-speech-models-2026-12-10) · [Newzino](https://newzino.com/story/gemini-transcribe-models-launch)

### OpenAI GPT-6.3 Astra understands audio natively (Dec 11) — *competitor*
OpenAI's new flagship is its first model that can understand context that includes **audio** and on-computer actions. It is 25% faster than GPT-6.2, and standard pricing has not changed. This matters for anyone building on ASR because end-to-end audio LLMs keep taking over jobs that used to need a separate transcription step.
- [CNBC](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)

### VoxNexus-ASR-v1: open, on-device streaming Zipformer transducer (arXiv, Dec 9)
This preprint releases open-weight Zipformer transducers for Mandarin and English. They support **0.96 s causal streaming** and offline decoding. The authors say the English model beats Whisper large-v3-turbo and comes close to Canary-1B-v2 on the Open ASR Leaderboard sets. The license is **non-commercial**, and the claims have not been checked independently.
- [arXiv 2612.14803](https://arxiv.org/abs/2612.14803)

### Earlier this week (context)
- **Alibaba Qwen-Audio-3.1** (Dec 8) does transcription that labels each speaker in multi-speaker recordings. A TTS-Flash variant followed on Dec 9. [Alibaba Model Studio](https://www.alibabacloud.com/help/en/model-studio/newly-released-models)
- **Cohere Transcribe 2 (2B) and Transcribe 2 Nano (450M)** (Dec 7) are open-weight under **Apache 2.0**. Cohere says the 2B model ranks first among open-weight models on the Open ASR Leaderboard at **4.39 avg English WER**. It covers 14 languages and runs on vLLM from day one. [ThakiCloud write-up](https://thakicloud.com/tech-blog/en/llmops/cohere-transcribe-2/)
- **Microsoft MAI-Transcribe-2.5** (Dec 3, preview) covers 65 languages and accepts up to 10k bias keywords. **Fish Audio Transcribe Stream 2** (Dec 2) is a real-time STT model for voice agents. [nocode.mba tracker](https://www.nocode.mba/ai-release-tracker/2026/12)
- **Apple:** nothing new on speech-to-text.

**Takeaway:** Commercial STT prices keep falling (Google −37%) while custom-term limits grow (1k to 10k). Among open weights, Cohere Transcribe 2 (Apache 2.0) now looks like the main baseline to compare against Whisper, Canary and Parakeet.

---

## 🤖 AI Applications & Trending Models (HuggingFace / GitHub)

### OpenAI GPT-6.3 Astra (Dec 11)
This new flagship is aimed at coding, professional work and visual design. It follows complaints about GPT-6.2. [CNBC](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)

### Hugging Face trending: Qwen4-35B-A3B and LTX-2.5
- **Qwen/Qwen4-35B-A3B** is the first open-weight Qwen4 model. It is a MoE model with about 3B active parameters, a 1M-token context, and image and text input. It is the top trending model, and the unsloth GGUF quantization has the most downloads.
- **Lightricks LTX-2.5** generates video from text or from images. It has stayed near the top of the trending list since early December.
- Other names that keep showing up: Inkling-2-Mini, baidu/Unlimited-SVG, a multimodal embedding model from Mistral, and Google's cellgemma-e4b.
- Source: aggregated digests ([Dec 11 digest](https://github.com/datnguyenquy94/news-radar/issues/1351), [Trendoday](https://trendoday.com/hugging-face/models/2026/12/09)). Check them against huggingface.co/models.

### Other releases this week
- **Google Nano Banana 3** (Dec 8) is the next version of Google's image model, rolling out to the Gemini app, Search and the paid API.
- **Canva Cora** (Dec 9) is Canva's new AI family for creatives, in Standard, Premium and Ultra tiers. [Nation Thailand](https://nationthailand.com/pr-news/pr-news/40074512)
- **Amazon Ergo** (~Dec 1) is Amazon's first open-weight model. **MedGemma 2** is also out.

### GitHub
No dated daily-trending snapshot for Dec 10 turned up. The November roundups show agent harnesses and coding-agent tools still leading. [Analytics Vidhya Nov 2026](https://www.analyticsvidhya.com/blog/2026/11/top-github-repositories-november-2026/) · [OSS Insight AI trending](https://ossinsight.io/trending/ai)

---

## 📱 Android App Development

- **Dec 9: migrating Views to Compose with Android Studio.** Google says the Views toolkit is now in **maintenance mode** as Android goes Compose-first.
- **Dec 8: ML Kit Decisions API (Alpha)** adds on-device decision-making. It could help with on-device personalization, for example deciding when to show ads or IAP offers.
- **Dec 4: first beta of Android 18** (listed in the blog feed).
- **Dec 3:** Android 17 QPR2 source published to AOSP.
- **Compose:** the latest stable release is still **November '26** (Compose 1.13, BOM 2026.11.01). It adds progressive blur (`Modifier.blur { }` with `BlurRadiusSpec`) and per-line line height, and needs Kotlin 2.2+ and compileSdk 37.1. The December release has not appeared yet.
- Sources: [Android Developers Blog](https://developer.android.com/blog) · [Compose Nov '26](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)

---

## 💰 Ads & IAP
Nothing specific turned up in the last 24h. A Dec 6 roundup mentions changes to Play developer verification and Play fees. [Mean CEO](https://blog.mean.ceo/android-news-december-2026/)

---

## ✅ Suggested follow-ups
1. Benchmark **Cohere Transcribe 2 / Nano** against your current ASR stack on in-domain audio, since its Apache 2.0 license allows commercial use.
2. Try **Gemini Transcribe Live 1** for streaming latency and custom-term biasing as a competitive reference.
3. Read **VoxNexus-ASR-v1** for its on-device streaming Zipformer recipe.
4. Try the **Android 18 beta** and the **ML Kit Decisions API** alpha.
