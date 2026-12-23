# Morning Brief: December 23, 2026

A quiet pre-holiday day. 🆕 marks items from Dec 22–23. The rest are recent items that yesterday's brief missed, with their dates.

## Top 3
1. **Google Play memory limits start February 15, 2027.** This matters most if you ship on-device speech models, because heap-loaded weights count toward the limit.
2. 🆕 **chibi-asr**: a 30 MB, Apache 2.0 Japanese recognizer that runs in the browser, now with its weights on Hugging Face.
3. 🆕 **Apple's South Korea payment plan is due today.** Apple and Google were both ordered to allow external payment links in apps.

## Speech Recognition
- 🆕 **chibi-asr weights (Dec 22)**: 27.7M-parameter Japanese model from Simulacra; the code first appeared Nov 24. It shows interim text every 0.64 s and rescores when the speaker stops. Mean CER is 12.1%, behind the similar-sized moonshine-streaming-tiny-ja (10.8%) and Whisper large-v3 (7.0%). The appeal is size and license, not accuracy. ([repo](https://github.com/simulacra-inc/chibi-asr))
- **NVIDIA NeMo Speech 3.1.0 (Dec 17)**: Adds serving and fine-tuning tools for Nemotron 3.5 Transcribe, and CTC word timestamps. Optional CUDA graphs cut median streaming encoder latency from 22.5 ms to 4.4 ms in one GH200 benchmark. Needs Python 3.12+ and PyTorch 2.7+. ([releases](https://github.com/NVIDIA-NeMo/Speech/releases))
- **Paper: Gvoice-Turn (Dec 1)**: One audio-text LLM handles both streaming ASR and word-level turn detection, with 320 ms chunks. Relevant to voice agents. ([arXiv 2612.01745](https://arxiv.org/abs/2612.01745))
- **Paper: CPU streaming ASR for dysarthric speech (December)**: A 66.1M causal Zipformer reaches 19.30% WER on clear speech but 57.28% on unclear speech. ([arXiv 2612.03556](https://arxiv.org/abs/2612.03556))
- **No new release**: Whisper, ESPnet, SpeechBrain, and sherpa-onnx (still 2.0.4).

## Competitive Landscape
No commercial speech-to-text launch dated Dec 22–23 turned up.

- **Deepgram (Dec 15)**: Updated Nova-3 models across 13 languages. ([changelog](https://developers.deepgram.com/changelog))
- **ElevenLabs (Dec 14)**: Realtime speech-to-text gained stereo audio. Scribe v3 (Nov 10) is listed at $0.20/hour for batch and $0.22/hour for live. ([changelog](https://elevenlabs.io/docs/changelog), [pricing summary](https://www.datastudios.org/post/elevenlabs-scribe-v3-live-speech-to-text-27-percent-fewer-errors-0-20-per-hour))
- **Google Gemini 4 Live and Live Translate (Dec 2)**: Real-time audio models at a reported $0.023 per minute of conversation. ([VentureBeat](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x))
- **Voice becomes an interface (mid-December)**: OpenAI's Skydive controls desktop apps by voice on macOS, Anthropic is testing Quick Write on desktop, and Meta introduced Muse Realtime Voice. ([CNBC, Dec 23](https://cnbc.com/2026/12/23/openai-anthropic-meta-expand-ai-voice-tools.html), [Express Gazette](https://www.express-gazette.com/technology-ai/openai-anthropic-and-meta-race-to-turn-spoken-commands-into-a-paid-ai-market-317208))

## AI Applications and Trending Models
No major open-weight model dated Dec 22–23 turned up.

- 🆕 **Claude Code 2.1.357 (Dec 23)**: Bug fixes and reliability only. ([releases](https://github.com/anthropics/claude-code/releases))
- **OpenAI GPT-Ada (Dec 21)**: Invitation-only enterprise preview through a new program called Voyager. ChatGPT subscribers can't use it, and no price is published. ([TechTimes, Dec 22](https://www.techtimes.com/articles/332845/20261222/openai-voyager-opens-gpt-ada-model-select-firms-may-take-share-their-revenue.htm))

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)):

| Repo | What it is | Stars today |
|---|---|---|
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Sandboxed computer-use agent for research, Apache 2.0 (second day at the top) | 2,976 |
| [google-research/harness2](https://github.com/google-research/harness2) | Improves an agent's prompts, tools and memory without changing the model | 839 |
| [openhackai/OpenHack](https://github.com/openhackai/OpenHack) | Open-source penetration testing harness | 821 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Local voice cloning, dubbing and transcription app, AGPL-3.0 (from the Python list) | 587 |

## Android App Development
No Android Developers Blog post since Dec 17, and no AndroidX release dated Dec 22–23.

- **Google Play memory limits (announced Dec 9, effective Feb 15, 2027)**: Apps over the limits may lose store visibility.
  - **Measured:** daily 90th-percentile memory (anonymous RSS + swap) over a rolling 7 days, on Android 13 and up. Limits vary by device RAM and app state.
  - **Bitmaps:** 200 MB in the background and for user-perceived services, 400 MB when cached, on Android 16 and up.
  - **Action:** check Memory usage in Android vitals, release speech models when the app leaves the foreground, and check foreground-service transcription, which has its own limit.
  - Sources: [metric docs](https://developer.android.com/google/play/vitals/memory-usage), [Android vitals](https://developer.android.com/google/play/vitals)
- **AndroidX (Dec 18)**: Activity 1.13.1, Room3 3.1.0-rc01, SQLite 2.8.0-rc01. ([releases](https://developer.android.com/jetpack/androidx/versions/all-channel))
- **AndroidX Biometric 1.4.0 (Dec 15)**: Redesigned, with a new Compose library. ([post](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android))
- **Compose performance skill (Dec 15)**: Guide to finding Compose performance problems with an AI coding agent. ([post](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent))

## Advertising and IAP
- 🆕 **South Korea in-app payments (Dec 22)**: Apple posted a regulator-ordered violation notice on its Korean App Store. Its compliance plan is due Dec 23 and changes are due by Feb 23, 2027. The October order also covers Google, and fined the two a combined 63.7 billion won. ([9to5Mac](https://9to5mac.com/2026/12/22/apple-ordered-to-publicly-acknowledge-app-store-violations-in-south-korea/), [Korea Times](https://www.koreatimes.co.kr/business/companies/20261028/korea-fines-google-apple-combined-476-mil-over-in-app-payment-practices))
- **Ads**: No news dated Dec 22–23 turned up.

---
**Coverage limits:** Hugging Face, the arXiv API, CNBC and Play Console Help were blocked by this session's network settings, so Hugging Face trending and the newest arXiv listings were not checked. Claims from GitHub and the Android blog, AndroidX and memory-metric pages were read at the source. Everything else, including the Play enforcement date and bitmap limits, rests on search summaries. Benchmark numbers are the vendors' or authors' own.
