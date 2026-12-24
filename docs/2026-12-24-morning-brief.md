# Morning Brief: December 24, 2026

A quiet holiday news day. 🆕 marks items from Dec 23–24. The rest are items the Dec 22 brief missed, with their dates.

## Top 3
1. 🆕 **Tencent opened the weights of Hy4.1 Flash**, a 220B multimodal model with 1M context. It is too large for phones, and the license is custom.
2. 🆕 **OpenAI added text-to-audio generation to ChatGPT and Codex**, useful for app sound effects. There is no API yet.
3. **NVIDIA NeMo Speech 3.1.0 (Dec 17)** adds fine-tuning for Nemotron 3.5 Transcribe and faster streaming ASR.

## Speech Recognition
No ASR release or paper dated Dec 23–24 turned up. Missed last time:

- **NVIDIA NeMo Speech 3.1.0 (Dec 17)**: Serving and fine-tuning for Nemotron 3.5 Transcribe, plus CTC word timestamps and multilingual streaming. Opt-in CUDA graphs cut median streaming encoder step latency from 22.5 ms to 4.4 ms in one GH200 benchmark. **Before upgrading:** it needs Python 3.12+ and PyTorch 2.7+, and remote code loading is now off by default. ([releases](https://github.com/NVIDIA-NeMo/Speech/releases))
- **VoxNexus-MT-0.6B for sherpa-onnx (Dec 17)**: ONNX conversions of a translation model that could follow on-device ASR. INT8 is reported not to work on Linux or Intel Macs; use FP32 or INT4 there. The weights have their own license, with conditions on commercial use. ([releases](https://github.com/k2-fsa/sherpa-onnx/releases))
- **No new release**: Whisper (v20250625), ESPnet (202612.post1), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6).

## Competitive Landscape
Nothing dated Dec 23–24 from Google, Apple or Deepgram turned up. Missed last time:

- **ElevenLabs Scribe v3 and v3 Live (Nov 10)**: ElevenLabs claims 27% fewer word errors than v2 across 102 languages. Live now has speaker diarization. Reported prices are $0.20/hour and $0.22/hour. ([DataNorth](https://datanorth.ai/news/elevenlabs-scribe-v3-claims-27-fewer-transcription-errors-than-v2), [i-SCOOP](https://www.i-scoop.eu/elevenlabs-scribe-v3/))
- **ElevenAI desktop app (early access, Dec 9)**: Combines meeting transcription with dictation in 90+ languages. ([Tech Jacks](https://techjacksolutions.com/ai-tools/elevenlabs/elevenai/))
- **Deepgram Nova-3 (Dec 10)**: Improved models for Arabic, Bengali, Chinese and other languages. ([changelog](https://developers.deepgram.com/changelog))

## AI Applications and Trending Models
- 🆕 **Tencent Hy4.1 Flash (Dec 23–24)**: Mixture-of-experts model with 12B active parameters that takes text and images. The INT4 version is about 215 GB. Large API providers reportedly need a separate license deal. ([MLQ](https://mlq.ai/news/tencent-releases-open-weight-hy41-flash-220b-parameters-12b-active/), [DEV](https://dev.to/paullovelace/tencent-hy41-flash-open-weights-are-live-220b-model-12b-active-6-cents-per-agent-task-and-a-4075))
- 🆕 **OpenAI sound generation (Dec 23–24)**: Makes stereo effects, ambience, instrumental music and scripted speech from text. It is rolling out gradually to paid plans on web and desktop, and in Codex. No voice cloning or audio editing. ([Digital Trends](https://www.digitaltrends.com/computing/chatgpt-can-now-give-your-homemade-games-and-videos-proper-sound-effects/), [i10X](https://i10x.ai/news/openai-sound-generation-chatgpt-codex-pricing-limits-synthid))
- 🆕 **Claude Code 2.1.358 (Dec 24)**: On Windows, auto mode now checks Git Bash `rm` commands with non-literal targets, instead of asking or refusing. Version 2.1.357 (Dec 23) lists only bug fixes. ([releases](https://github.com/anthropics/claude-code/releases))
- **Mistral 5 Flash and Nano (Dec 17, preview)**: Open-weight models with 1M context. Flash has 422B parameters (24.1B active) and costs $0.21 in / $0.60 out per million tokens. ([Mistral](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview))

**Hugging Face trending, Dec 23** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1472), not checked against Hugging Face): Qwen4-35B-A3B, DeepSeek-V4.1-Flash-1214, LTX-2.5 (video), FLUX.3 Klein (images), Apple FLiTo (image to 3D) and ACE-Music-V1-Flash (music). No ASR models were listed.

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)):

| Repo | What it is | Stars today |
|---|---|---|
| [stablyai/orca](https://github.com/stablyai/orca) | Runs fleets of coding agents from desktop or mobile | 3,015 |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | Computer-use agent and CLI | 1,654 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI/UX design skill for agents | 1,267 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Controls coding agents from any computer or phone | 1,050 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Turns websites into typed API clients | 851 |

## Android App Development
No Android Developers Blog posts since Dec 17, and no AndroidX releases since Media3 on Dec 21. Missed last time:

- **Android 18 Beta 2 (Dec 17)**: Lists 11 fixes, including Microsoft Teams onboarding and lock-screen notification crashes. Runs on Pixel 7 and newer. ([Android Authority](https://www.androidauthority.com/android-18-beta-2-3747909/))
- **AndroidX Biometric 1.4.0 (Dec 15)**: Redesigned library, plus a new Biometric Compose library. ([post](https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android))
- **Compose performance skill (Dec 15)**: Google's guide to catching Compose performance problems with a coding agent. ([post](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent))

## Advertising and IAP
Nothing dated Dec 23–24 turned up. Missed last time:

- **AppLovin bids $1.5B for Criteo (Dec 16)**: Binding cash offer of $27.50 per share, which Criteo had not formally accepted when reported. AppLovin wants to bring its consumer ads product to the EU. ([AppLovin filing](https://www.sec.gov/Archives/edgar/data/0001751008/000119312526498548/d175026dex991.htm), [The Desk](https://thedesk.net/2026/12/applovin-offers-1-5-billion-to-acquire-ad-tech-firm-criteo/))
- **Google Play's 2026 recap (Dec 16)**: Rolling out multi-quantity subscriptions, usage-based billing for AI features, and carts that mix subscriptions with one-time products. The default account recovery period is now 60 days, and Google says top developers saw up to 18% less involuntary churn. ([post](https://developer.android.com/blog/posts/notes-from-google-play-2026))
- **Apple in South Korea (Dec 22)**: Apple was ordered to publicly acknowledge App Store violations. This appears to follow October's in-app payment fines of 42.9B won for Google and 20.8B won for Apple. ([9to5Mac](https://9to5mac.com/2026/12/22/apple-ordered-to-publicly-acknowledge-app-store-violations-in-south-korea), [Korea Times](https://www.koreatimes.co.kr/business/companies/20261028/korea-fines-google-apple-combined-476-mil-over-in-app-payment-practices))
- **Apple v. Epic**: Supreme Court arguments over Apple's 27% link-out commission are set for January 11. ([9to5Mac](https://9to5mac.com/2026/12/14/in-scotus-reply-apple-argues-epic-injunction-never-barred-its-27-commission/))

---
**Coverage limits:** arXiv, Hugging Face, OpenAI's help pages and several news sites were blocked by this session's network settings, so the newest arXiv listings could not be checked. Only the GitHub and developer.android.com pages were read directly; everything else rests on search summaries. Benchmark numbers are the vendors' own.
