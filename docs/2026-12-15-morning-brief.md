# Morning Brief — December 15, 2026

## Speech Recognition
- **Google launches Gemini Transcribe 1 and Gemini Transcribe Live 1 (Dec 10)**: two new ASR models. *Transcribe 1* handles batch transcription of long recordings, up to about 8 hours, and Google reports 2.2% non-streaming WER on Artificial Analysis. *Transcribe Live 1* does real-time transcription for calls and voice agents across 88 languages. Both are in Google AI Studio and Gemini. They follow the Gemini 3.5 Transcribe release from August. ([biggo.com](https://finance.biggo.com/news/10c1b0a5-4f45-4859-b32b-dc5454a343b5), [futunn.com](https://news.futunn.com/en/post/1007079896/google-has-introduced-two-ai-speech-transcription-models-tailored-for))
- **VoxNexus-ASR-v1 (arXiv 2612.14803, Dec 9)**: compact open-weight on-device streaming ASR, with a 28M Mandarin model and a 24M English model. One set of weights supports both 0.96 s causal streaming and offline decoding, with ONNX and 8-bit MNN exports. The authors report 8.03% offline WER on the Open ASR Leaderboard sets, which beats Whisper large-v3-turbo. These are self-reported numbers, and the license is non-commercial. Relevant for Android on-device ASR. ([arxiv.org](https://arxiv.org/abs/2612.14803))
- **Cohere ASR v2 lands in HF Transformers v5.27.0 (Dec 7)**: Conformer encoder-decoder in two sizes, 2.15B and a 0.45B "nano". Adds language detection, transcript modes and word-level timestamps. `CohereLabs/cohere-transcribe-2.0` is also on the HF trending list. ([releasebot.io](https://releasebot.io/updates/huggingface))
- **VISAI OpenSpeech (early Dec)**: 337M encoder-decoder ASR for Thai, English and Chinese, with adjustable inference cost and a streaming variant. Ships with an ONNX server that supports word boosting and WebSocket streaming. ([voicevox.ai](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01))

## Competitive Landscape (Google / Apple / commercial ASR)
- **Google** is the most active: the Gemini Transcribe 1 and Live 1 launch above, a macOS Gemini app with new voice dictation, and reports of talk-to-type for web fields in Chrome. ([jetstream.blog](https://jetstream.blog/en/mac-gemini-app-new-voice-dictation-features-english/))
- **Google Lyria 4 (today, Dec 15)**: a music-generation model that makes up to 5 minutes of audio. It is adjacent to speech/audio, not ASR. ([zerohour.day](https://zerohour.day/item/734dbc9df24e5aac2d191ea8695e1bf3eb6e3133))
- **Apple**: no new speech or dictation announcements found this week.

## AI Applications / Trending Models (Hugging Face, GitHub)
- **Qwen4-35B-A3B (released Dec 4) leads HF trending**: five variants are in the top 30. `unsloth/Qwen4-35B-A3B-GGUF` has about 28.5M downloads. ([trendoday.com](https://trendoday.com/hugging-face/models/2026/12/13), [news-radar #1380](https://github.com/datnguyenquy94/news-radar/issues/1380))
- **Other trending models**: Lightricks **LTX-2.5** (real-time video generation, the most weekly likes), **Ideogram-4.6-dev**, and **cohere-transcribe-2.0**. ([trendoday.com](https://trendoday.com/hugging-face/models/2026/12/12))
- **OpenAI GPT-6.3 "Astra" (Dec 11)**: a new frontier model aimed at coding, professional work and visual design. ([cnbc.com](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html))
- **DeepSeek V4.1 Flash (Dec 14)**: an open-weight update, reported as trained on both Huawei and Nvidia chips. ([scmp.com](https://www.scmp.com/tech/big-tech/article/3378051/deepseek-reveals-new-ai-model-trained-both-huawei-and-nvidia-chips))
- **GitHub**: MCP servers and agent memory/runtime repos still dominate trending, for example `MemPalace/mempalace` (~53K stars). Live rankings are on [OSS Insight](https://ossinsight.io/trending/ai).

## Android App Development
- No new Android Developers Blog posts found for the last 24h. The December '26 Jetpack Compose release post has not appeared yet; the latest stable is the August release (Compose 1.12). ([android-developers.googleblog.com](https://android-developers.googleblog.com/2026/08/jetpack-compose-august-2026-release.html))
- Reminder: Android 17 (API 37) removes the large-screen orientation/resizability opt-out and blocks modifying `static final` fields for apps that target it. Check this before you bump targetSdk. ([developer.android.com](https://developer.android.com/blog/posts/android-17-is-here))

## Advertising & IAP Trends
- **AppsFlyer annual data trends report (Dec 8)**: 2026 app marketing spend is about **$142B**, of which $102B is user acquisition and $40.3B is retargeting, across 67B paid installs. ([advanced-television.com](https://www.advanced-television.com/2026/12/08/report-customer-acquisition-ad-spend-hits-102bn/))
- AppsFlyer monetization data: 59% of gaming IAP revenue comes from paid installs, while non-gaming subscription revenue is now about 70% organic. ([appsflyer.com](https://appsflyer.com/resources/reports/app-marketing-monetization-report))

---
*Same-day (last 24h) coverage was light. Only Lyria 4 is dated Dec 15. The other items are from the past week (Dec 7–14) and are included as the most recent relevant developments.*
