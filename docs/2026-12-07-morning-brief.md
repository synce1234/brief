# Morning Brief — 2026-12-07 (Monday)

> Coverage: the last 24h (Dec 6–7) through the past week. **Few items are dated exactly Dec 6–7.** It was a weekend, and NeurIPS 2026 opened Dec 6. Most items below are from Dec 1–5. Several sources are aggregators, so check figures against the primary source.

---

## 🎙️ Speech Recognition

### Google Gemini 4 Live + Live Translate (Dec 2) — *competitive landscape*
Google says time to first audio is **0.39s**, more than 3× faster than Gemini 3.8 Live. Live Translate does speech-to-speech translation in 70+ languages. Both are in the Gemini API / Live API, and every audio stream carries a SynthID watermark. Gemini-built-in glasses go on sale **Dec 10**. VentureBeat says it costs about 3× less than ElevenLabs and OpenAI's flagship voice models. All latency figures come from Google's own tests.
- [VentureBeat](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x) · [Android Headlines](https://androidheadlines.com/2026/12/google-gemini-4-live-translate-launch.html) · [TestingCatalog](https://testingcatalog.com/google-launches-gemini-4-live-and-gemini-4-live-translate)

### NeurIPS 2026 (Dec 6–12): speech papers to watch
- **Qualcomm — "Depth through Recurrence: Towards Ultra-Efficient On-Device ASR."** Uses a few weight-shared recurrent blocks to fit ASR on watches and glasses. Qualcomm is also demoing real-time speech translation on smart glasses. [Edge AI & Vision](https://www.edge-ai-vision.com/2026/12/qualcomm-at-neurips-2026-from-research-breakthroughs-to-ai-you-can-hold-wear-and-drive/)
- **Factorized Self-Supervised Speech Tokenization** (accepted at NeurIPS). [arXiv:2611.18898](https://arxiv.org/abs/2611.18898v1)
- **Fine-Tuning a Transducer for Impaired Speech** (SAPC2 workshop). Examines where the WER gains actually come from and what that means for evaluation. [arXiv:2611.07587](https://arxiv.org/abs/2611.07587)
- **BrainWhisperer (Tether).** Neural speech decoding that adapts a pre-trained ASR model instead of training one from scratch for each patient. [TechCrunch (sponsored)](https://techcrunch.com/sponsor/tether/neurips-2026-ai-papers-you-dont-want-to-miss-at-worlds-biggest-ai-research-conference/)
- Datasets in the program include **WAXAL** (African-language speech) and **CS-Dialogue** (Mandarin–English code-switching). [Paper Digest](https://www.paperdigest.org/2026/10/neurips-2026-papers-highlights/)

### VISAI OpenSpeech (Dec 1, unverified)
A 337M-parameter encoder-decoder ASR model for Thai, English and Chinese, plus a streaming variant. The authors say they release the weights and an ONNX inference server, with adjustable inference cost. The arXiv ID looks odd, so verify before relying on it. [Source](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01)

*No new releases found from Whisper, ESPnet, NeMo or SpeechBrain in the last 24h.*

---

## 🤖 AI Applications & Trending Models (Hugging Face / GitHub)

### Qwen4-35B-A3B tops the Hugging Face trending chart
An Alibaba open-weight MoE model with about 3B active parameters, a 1M-token context and an Apache 2.0 license. It was #1 on HF trending on Dec 5 and still leads on Dec 7. This follows the API-only **Qwen4-Max** (Nov 16). Alibaba says more open-weight Qwen4 sizes are coming.
- [Trendoday HF 12/05](https://trendoday.com/hugging-face/models/2026/12/05) · [agents-radar 12/07](https://github.com/duanyytop/agents-radar/issues/4650) · [Alibaba Cloud: Qwen4-Max](https://www.alibabacloud.com/press-room/alibaba-unveils-qwen4-max) · [MLQ weekly](https://mlq.ai/news/ai-models-shipped-this-week-qwen4-amazon-ergo-and-gemini-4-live)

### Other models trending on HF
- **thinkingmachines/Inkling-2-Mini.** Ranked #1 for 9 days in a row as of Dec 2. [note.com](https://note.com/fujimotec/n/nd4bb2f627e3f?hl=en)
- **Lightricks/LTX-2.5.** Video generation, about 14K likes and 3.1M downloads.
- **baidu/Unlimited-SVG**, **Amazon-FMR/Ergo** (Ergo 1.0 released Dec 1), **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** (ternary quantization, relevant to on-device use).
- [news-radar 12/04](https://github.com/datnguyenquy94/news-radar/issues/1280) · [news-radar 12/05](https://github.com/datnguyenquy94/news-radar/issues/1291)

### Other LLM releases this week
- **GLM 5.4 (Z.ai)** is generally available on Amazon Bedrock as of Dec 4, but only for eligible customers. [DEV](https://dev.to/damogallagher/glm-54-on-bedrock-gated-ga-loop-transformer-price-and-quota-gotchas-16g8)
- **MiniMax M4.** Listed at 2.74T parameters, $0.80 / $3.10 per 1M tokens. [llm-stats](https://llm-stats.com/llm-updates)
- **NVIDIA Nemotron-Cascade (14B) won a NeurIPS Best Paper award.** [emergent.sh](https://emergent.sh/news/nemotron-cascade-wins-neurips-best-paper-14b)
- Rumors only: Claude Sonnet/Opus 5.6 and "Gemini 4 Krypton," based on code strings. [KuCoin](https://www.kucoin.com/news/flash/december-ai-model-race-anthropic-google-xai-deepseek-openai-and-zhipu-to-launch-new-models)

### GitHub
I found no December trending list yet. In late November, agent tooling led the charts: ARTEX (autonomous pentesting), Google Research's paper-orchestra, and skills and harness repos. [Trendshift wk47](https://trendshift.io/weekly/2026/47) · [OSS Insight live](https://ossinsight.io/trending/ai)

---

## 📱 Android / Ads & IAP

- **Nothing new in the last 24h.** The Android Developers Blog has moved from Blogger to [developer.android.com/blog](https://developer.android.com/blog). The latest indexed posts are from mid-October and cover Play discovery and an AI model for Android developers.
- **Play policy:** the Oct 29 policy round's 30-day compliance window has passed. The location-permission rule becomes mandatory on **Jan 27, 2027**. Japan seller authorization was due **Dec 1**, or payments are held globally. [Play Policy updates](https://support.google.com/googleplay/android-developer/answer/17134731?hl=en)
- **Chargebacks:** developers are expected to cover disputed IAP amounts. The effective date is unconfirmed. [PocketGamer.biz](https://www.pocketgamer.biz/google-play-to-shift-chargeback-costs-to-android-developers-in-2026/)

---

## ✅ Takeaways
1. **Gemini 4 Live** raises the bar for real-time voice latency and price. Benchmark your ASR or voice stack against its Live API.
2. **Qwen4-35B-A3B** (Apache 2.0, about 3B active parameters) is worth evaluating as an on-device or edge LLM backend for speech apps.
3. Follow NeurIPS this week for on-device ASR and speech tokenizer work (Qualcomm, factorized SSL tokenization).
