# Morning Brief — 2026-12-08 (Tuesday)

> Covers roughly Dec 7–8, 2026. Several items come from aggregator sites. Items marked ⚠️ could not be checked against a primary source.

---

## 🎙️ Speech Recognition

### Cohere Transcribe 2 + Transcribe 2 Nano (450M), released Dec 7 ⭐ top item
Cohere released an update to its open ASR model: **Transcribe 2 (2B)** and **Transcribe 2 Nano (450M)**, both Apache-2.0 and both covering 14 languages. New in this version: **word-level timestamps (10 ms)**, automatic language detection, and verbatim and clean output modes. Cohere claims the lowest English WER of any open-weight model and says Nano runs on-device and outperforms the earlier 2B model. Reported speeds are over 8,700x real-time for the full model and over 20,000x for Nano, both on one H100. Reported WER figures disagree: one source gives 4.97% for the full model and 5.77% for Nano, another gives 4.39% and 5.22%. Check the HF model card before quoting a number.
**Why it matters:** The original model had no timestamps and no diarization, which were its biggest gaps. This release adds timestamps, and Nano is a realistic candidate for on-device Android ASR.
- [Cohere blog](https://cohere.com/blog/transcribe-2) · [HF: cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) · [TechCrunch](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/)

### Alibaba Qwen-Audio-3.1: Understanding and ASR-Flash ⚠️
Alibaba Cloud Model Studio lists **Qwen-Audio-3.1-Understanding**, which does ASR plus speaker-attributed transcription, and an LLM-based multilingual **ASR-Flash** model with domain hotword support. The dates on the listing are inconsistent: Dec 8 in one place, Sep/Nov elsewhere.
- [Model Studio: newly released models](https://www.alibabacloud.com/help/en/model-studio/newly-released-models)

### New arXiv papers (low-resource / compact ASR)
- **Paxa PoopeyASR**: a 50.5M-parameter syllable-rate recognizer for Thai and English. Weights and inference code are released. [arXiv](https://arxiv.org/html/2612.05198v1)
- **VISAI OpenSpeech**: a 337M encoder-decoder ASR model for Thai, English and Chinese with adjustable inference cost. Weights are released. [link](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01)
- ICASSP 2027 submissions (speech extraction and enhancement) are showing up on arXiv. Browse the [eess.AS weekly listing](https://arxiv.org/list/eess.AS/pastweek?show=100).

### Competitive landscape (Google / Apple / commercial)
Nothing new from Google or Apple speech teams in the last 24h. For context: Google's offline **AI Edge Foresight** meeting-transcription app for Mac shipped in October ([link](https://pasqualepillitteri.it/en/news/21914/google-foresight-mac-offline-meeting-transcription)). The commercial field (Microsoft MAI-Transcribe-2, OpenAI GPT-Transcribe, Speechmatics) is summarized in [Gladia's 2026 ASR review](https://www.gladia.io/blog/a-review-of-the-best-asr-engines-and-the-models-powering-them).

---

## 🤖 AI Applications & Trending Models (HuggingFace / GitHub)

### Qwen4-35B-A3B leads HF trending
Released Dec 4, this is the first open-weight **Qwen4** model. It is a natively multimodal MoE (text, image and video in; text out) with about 3B active parameters, a **1M-token context**, and an Apache-2.0 license. It ships in BF16, FP8, GGUF and MLX formats, with day-0 support in transformers, llama.cpp, vLLM, SGLang and MLX. Reported DeepSWE v1.1 score is 61.8. As of Dec 8 the Qwen4-35B-A3B family holds the top 3 HF trending spots.
- [MarkTechPost](https://www.marktechpost.com/2026/12/04/alibaba-qwen4-35b-a3b-open-weight-moe-1m-context/) · [TechNode](https://technode.com/2026/12/04/alibaba-opens-qwen4-35b-a3b-with-multimodal-input-and-million-token-context/) · [HF trending digest 12-08](https://github.com/datnguyenquy94/news-radar/issues/1321)

### Other trending and new releases
- **Lightricks LTX-2.5** (video generation): still near the top of HF trending. ([digest](https://github.com/datnguyenquy94/news-radar/issues/1321))
- **Meta Muse Ember 1.1** (Dec 8): a small proprietary multimodal model, available only through the API. Meta claims better coding, agentic and document-reading results at about half the cost per task. ([VentureBeat](https://venturebeat.com/technology/meta-launches-updated-small-proprietary-model-muse-ember-1-1-cutting-per-task-costs-in-half))
- **Vidu S3** (Shengshu AI, Dec 7): real-time 1080p video models. ⚠️ Aggregator source only. ([llm-stats](https://llm-stats.com/llm-updates))
- **Gemini Nano Banana 3** (Google, Dec 8). ⚠️ Aggregator source only. ([llmgateway timeline](https://llmgateway.io/timeline))
- **NVIDIA Nemotron-Cascade (14B)** won a NeurIPS Best Paper award. ([link](https://emergent.sh/news/nemotron-cascade-wins-neurips-best-paper-14b))
- **AWS Ergo** (Dec 1, re:Invent): an open-weight model. ([CNBC](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html))

---

## 📱 Android Development

- No new Android Developers Blog post in the last 24h.
- **Compose releases (Dec 2):** Stable is **1.13.1** for Runtime, UI, Foundation, Material and Animation. Compose Material **1.14.0-alpha02**, Material3 **1.6.0-alpha02** (stable 1.5.0), and Compose Remote Foundation **1.0.0-alpha08** were also released. [Release notes](https://developer.android.com/jetpack/androidx/versions/all-channel)

## 💰 Ads & IAP

- No new AdMob or Play Billing announcements in the last 24h.
- Ongoing: the Play policy update from Oct 29 gives at least 30 days to comply, so check your apps. The legacy Mobile Ads SDK is being retired in favour of the GMA Next-Gen SDK, with ads stopping by 2028. AdMob added AI agent tools on Nov 16. [Play policy](https://support.google.com/googleplay/android-developer/answer/18100766) · [SDK sunset](https://ppc.land/google-forces-android-developers-off-legacy-mobile-ads-sdk-by-2028/) · [AdMob AI tools](https://www.techrepublic.com/pt/article/news-google-admob-ai-agents-developer-tools/)

---

### ✅ Action items
1. Benchmark **Cohere Transcribe 2 Nano** against Whisper and Parakeet on your own test set, both on-device and on server.
2. Try **Qwen4-35B-A3B** (GGUF) for local multimodal and agent use.
3. If you use Compose, update your apps to stable 1.13.1.
