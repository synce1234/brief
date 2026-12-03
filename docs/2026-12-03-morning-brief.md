# Morning Brief — December 3, 2026

## Speech Recognition
- **Salesforce SOV-Omni-1-Mini (Dec 3)**: An open-weight voice-agent model built on Google's Gemma. It takes spoken requests and turns them into tool calls and actions, combining ASR, reasoning and tool use in one model. Apache 2.0 license, weights on Hugging Face. ([SiliconANGLE](https://siliconangle.com/2026/12/03/salesforce-open-weight-ai-model-that-turns-spoken-requests-into-actions/), [The Next Web](https://thenextweb.com/news/salesforce-sov-omni-1-mini-open-weight-voice-agent-model))
- **Rihal RAWA (Dec 3)**: Rihal calls it the first open-source speech-to-text model for Omani Arabic dialect, fine-tuned and on Hugging Face. It's another example of dialect-specific fine-tuning on open ASR. ([ARY News](https://arynews.tv/rihal-unveils-rawa-omans-first-open-source-dialect-speech-model))
- **VISAI OpenSpeech (arXiv, ~Dec 1)**: A 337M encoder-decoder ASR model for Thai, English and Chinese. Inference cost is adjustable, and there is a streaming variant. Weights are released, along with an ONNX inference server that supports word boosting and WebSocket streaming. ([summary](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01))
- **Haru 4B (released Nov 13, covered Dec 1)**: A full-duplex conversational voice model built on Qwen3.5-4B, Apache 2.0. ([Geeky Gadgets](https://www.geeky-gadgets.com/haru-4b-bidirectional-voice-model/))
- **Silent-speech interfaces**: The startup Tacit showed prototype headphones that turn silently mouthed words into text, and pointed to Apple's purchase of Q.ai as validation. ([The Star](https://www.thestar.com.my/tech/tech-news/2026/12/02/the-next-way-to-talk-to-ai-might-be-not-talking-at-all), [TechSpot](https://www.techspot.com/news/114795-startup-building-headphones-allow-you-talk-ai-without.html))
- I could not get today's arXiv eess.AS listing (arxiv.org is blocked from this environment), so new papers from the last 24h are not covered here.

## Competitive Landscape (Google / Apple / commercial ASR)
- **Google, not confirmed**: VentureBeat has a headline about "Gemini 4 Live" and "Gemini 4 Live Translate", reportedly priced about 3x below ElevenLabs and OpenAI's flagship voice models. I couldn't open the article to check the date or details. The last confirmed launch is Gemini 3.5 Live Translate (June 2026: 70+ languages, speech-to-speech, in Translate and Meet). ([VentureBeat](https://venturebeat.com/technology/google-unveils-gemini-4-live-and-live-translate-undercutting-elevenlabs-and-flagship-openai-voice-models-by-3x), [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-3-5-translate/))
- **Google Android 17 QPR2** ships Auracast voice broadcast with on-device Live Caption and Translation (see the Android section).
- **OpenAI / Apple**: No new speech-to-text announcements in the last 24h.

## AI Applications / Trending Models (Hugging Face, GitHub)
- **HF trending (Dec 3 snapshot)**:
  1. **Qwen/Qwen3.8-27B**: about 20.8K likes and 4.8M downloads. Multimodal (image-text-to-text) conversational model.
  2. **Lightricks/LTX-2.5**: about 13.8K likes. Image/text-to-video.
  3. **facebook/sam3**: Segment Anything extended to video.
  4. **thinkingmachines/Inkling-2-Mini** (+ the unsloth GGUF version, 4.9M downloads): a popular base model for local fine-tunes.
  5. Others: **baidu/Unlimited-SVG** (vector generation) and **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** (a 27B model with ternary weights at about 2 bits).
  - No speech models are in the top trending list today. ([digest](https://github.com/datnguyenquy94/news-radar/issues/1270))
- **GitHub trends (latest weekly/monthly)**: Agent orchestration and AI security/pentest tooling lead. Examples: ARTEX (AI pentesting) and Google Research's PaperOrchestra (multi-agent paper writing). ([Trendshift wk 47](https://trendshift.io/weekly/2026/47), [Analytics Vidhya Nov roundup](https://www.analyticsvidhya.com/?p=259103))

## Android App Development
- **Android 17 QPR2 (SDK 37.2) is live in AOSP (Dec 3)**. It has no target-SDK behavior changes, but a few runtime changes apply to all apps:
  - **App Memory Budgets**: a `<memory-budget>` manifest element, plus `MemoryBudgetManager` with over-budget callbacks.
  - **New exit reasons**: `ApplicationExitInfo.REASON_MEMORY_LIMITER` and `REASON_ANOMALY`.
  - **Self-broadcasts** are now delivered in-process for all apps and no longer keep a process awake. Use WorkManager or AlarmManager instead of broadcast keep-alives.
  - **Picture-in-Picture**: a primary action plus up to two **always-on overlay actions**, such as a CTA or "Skip" during ad playback. This is relevant to ad monetization.
  - **Blur effects**: `RenderNode.setBackdropRenderEffect()` and `SurfaceView.setBlurRegions()`.
  - **Media**: Rust-based, memory-safe in-process FLAC/MP3 decoders, which matter for audio and ASR pipelines.
  - **Coming deprecation**: implicit URI grants on `ACTION_SEND` will go away in a future release. Start adding `FLAG_GRANT_READ_URI_PERMISSION` now.
  - **Build setup**: `compileSdk` with `minorApiLevel = 2`, and guard calls with `SDK_INT_FULL`.
  - ([Android Developers Blog](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp))
- **Vulkan for high-performance Android gaming (Dec 2)**: A how-to post. ([blog](https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming))
- **Recent posts still relevant**:
  - Jetpack Compose November '26 release (1.13 stable).
  - New Google Play adaptive and large-screen quality requirements, in effect April 2027.
  - Android developer verification expanding in 2027.
  - ([blog](https://developer.android.com/blog))

## Advertising & IAP Trends
- No IAP or ad news from the last 24h.
- **Latest context (Sensor Tower, Nov 2026)**:
  - Global IAP revenue reached about $45B, up 4.4% YoY, with downloads flat.
  - ChatGPT is #1 in IAP revenue in the US, Japan, the UK, France and Brazil.
  - Sensor Tower's 2027 Digital Predictions report is due this month.
  - ([Sensor Tower Q3 index](https://sensortower.com/blog/q3-2026-digital-market-index))
- **Ad channels**: YouTube is the fastest-growing major mobile ad channel (over 16% of spend), but in-app ads still lead at 54.8%. The new QPR2 PiP overlay actions give video-ad CTAs and "Skip" controls a native surface. ([AppsFlyer](https://www.appsflyer.com/resources/reports/app-marketing-monetization-report/?lang=en-US))

---
*Coverage notes: arxiv.org and venturebeat.com are blocked from this environment, so the arXiv daily listing and the Gemini 4 Live article were not checked directly. Items marked "not confirmed" need checking at the source.*
