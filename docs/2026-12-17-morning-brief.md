# Morning Brief — 2026-12-17

> Window: roughly Dec 16–17, 2026, plus a few items from earlier this week. Items come from web search summaries. Primary pages could not be fetched from this session, so check them before relying on the details.

## 1. Speech Recognition

- **Meta opens Muse Realtime Voice to developers (Dec 17).** Meta's realtime voice model is now available through the Meta Model API, LiveKit and Pipecat. It is a new commercial voice-agent option competing with Google's and OpenAI's realtime speech APIs. [9to5mac](https://9to5mac.com/2026/12/17/meta-muse-realtime-voice-developers)
- **Tencent Hy ASR 3.0 (Dec 14).** Built on the Hy3 LLM, with an audio encoder, adapter and LLM working together. Tencent claims better general accuracy and dialect understanding, which makes it a commercial competitor for Chinese and dialect ASR. Source is a finance news aggregator. [Longbridge](https://longbridge.com/en/news/308671667)
- **VoxNexus-ASR-v1 paper (arXiv 2612.14803, revised Dec 16).** Open-weight Zipformer transducers with 28M (zh) and 24M (en) parameters, supporting both streaming and offline decoding, aimed at on-device use. Free for non-commercial use only. [arXiv](https://arxiv.org/abs/2612.14803)
- **Cohere ASR v2 in transformers v5.27.0 (Dec 7).** A Conformer encoder-decoder in 2.15B and 0.45B "nano" sizes. [Releasebot / HF](https://releasebot.io/updates/huggingface)
- **VISAI OpenSpeech (~Dec 1).** A 337M encoder-decoder ASR model for Thai, English and Chinese, with adjustable inference cost. ONNX weights and an inference server are released. [link](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01)
- **NVIDIA NeMo / Whisper:** no new releases found. NeMo Speech v3.0.0 (26.07 container) is still the latest. [GitHub](https://github.com/NVIDIA-NeMo/Speech)

## 2. AI Applications & Trending Models

- **Google Gemini Titanium (Dec 16).** A cybersecurity model that finds vulnerabilities, tests whether they can be exploited and writes patches. It will not be generally available; enterprise access comes through Wiz's Red Agent. [CNBC](https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html)
- **Meta Muse Video 2 and Image 2 (Dec 16).** Muse Video 2 reportedly tops the Arena image-to-video ranking, ahead of Gemini Omni 1.2 Flash. Available in the Muse app and through the Meta API. [WinBuzzer](https://winbuzzer.com/2026/12/17/metas-muse-video-2-beats-google-in-ai-video-preference-tests-xcxwbn)
- **HF trending (Dec 16–17).** `deepseek-ai/DeepSeek-V4.1-Flash-1214` is at #1 on the daily list, Qwen4-35B-A3B is close behind (four variants in the top 30; the unsloth GGUF has about 28.5M downloads), and Lightricks LTX-2.5 leads on weekly likes. [Trendoday](https://trendoday.com/hugging-face/models/2026/12/16) · [news-radar digest](https://github.com/datnguyenquy94/news-radar/issues/1414)
- **Context:** OpenAI shipped GPT-6.3 Astra on Dec 11 (ChatGPT and Codex). [CNBC](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)

## 3. Android App Development

- **AndroidX Biometric 1.4.0 + new Compose companion library (Dec 15).** [Android Dev Blog](https://developer.android.com/blog)
- **Android CLI commands and Android "skills" for AI agents (Dec 15).** Covers Compose Previews, performance, and pulling Firebase crash data. There is also a Dec 15 how-to on catching Compose performance issues with an AI coding agent. [News](https://developer.android.com/news)
- **Google Play year in review (Dec 16)** and **audio experiences for Android XR eyewear (Dec 10).** [Blog](https://developer.android.com/blog)
- **Earlier this month:** Android 17 QPR2 is in AOSP and Android 18 Beta 1 is out. [Atom feed](https://developer.android.com/static/blog/atom.xml)

## 4. Ads & IAP

- **AppsFlyer (Dec 8):** total app marketing spend in 2026 was $142B ($102B acquisition and $40.3B retargeting). [Advanced Television](https://www.advanced-television.com/2026/12/08/report-customer-acquisition-ad-spend-hits-102bn/)
- **Trend:** mobile game IAP is flat to down (H1 2026 −2% YoY to $40B) while ad spend is rising (+8%). Non-gaming subscription revenue is about 70% organic. [PocketGamer.biz](https://www.pocketgamer.biz/mobile-gaming-iap-dipped-2-as-ad-spend-climbed-in-h1-2026/) · [AppsFlyer](https://appsflyer.com/resources/reports/app-marketing-monetization-report)
- No notable ads/IAP news in the last 24 hours.

## Worth a look today
1. Try **Muse Realtime Voice** via LiveKit or Pipecat and benchmark it against Google's and OpenAI's realtime ASR.
2. Read **VoxNexus-ASR-v1** for tiny streaming Zipformer recipes for on-device Android ASR.
3. Look at the **Android agent skills/CLI** for your Compose workflow.
