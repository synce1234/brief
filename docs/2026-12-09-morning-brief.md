# Morning Brief — December 9, 2026

> Window: roughly Dec 7–9, 2026. Many items come from secondary aggregators with conflicting dates/figures — vendor numbers are unverified.

## Speech Recognition
- **Cohere Transcribe 2 (2B) + Transcribe 2 Nano (450M) — open weights on Hugging Face** (reported Dec 4–7). 14 languages, adds word-level timestamps and automatic language detection. Claimed 4.39% WER on English Open ASR sets (vs 6.26% for the March 2026 model) and #1 open model on the Open ASR Leaderboard, beating ElevenLabs Scribe v3. Nano targets edge/on-device — worth evaluating for Android. ([aiweekly.co](https://aiweekly.co/alerts/cohere-opens-transcribe-2-2b-and-nano-450m-asr-models-claims-win-over), [docs.cohere.com](https://docs.cohere.com/docs/transcribe))
- **Gvoice-Turn (arXiv:2612.01745)** — 0.6B interleaved audio-text LLM doing streaming ASR *and* word-level turn detection in one model; ships a new streaming turn-detection benchmark. Relevant to voice-agent endpointing. ([arxiv.org](https://arxiv.org/abs/2612.01745))
- **Efficient CPU Streaming ASR for Dysarthric Speech (arXiv:2612.03556)** — 2.70M-param CNN-GRU streaming model, far cheaper on CPU than Zipformer; NeurIPS 2026 workshop, SAP Challenge 2 Track 2. ([arxiv.org](https://arxiv.org/abs/2612.03556))
- **Streaming target-speaker extraction with semantic conditioning (arXiv:2612.05293)** — front-end for multi-talker ASR. ([arxiv.org](https://arxiv.org/abs/2612.05293))
- **VISAI OpenSpeech** — 337M encoder-decoder ASR (Thai/English/Chinese) with adjustable inference cost and a streaming variant. ([arxiv.org](https://arxiv.org/pdf/2611.41102))
- No new Whisper / ESPnet / NeMo / SpeechBrain releases surfaced in the last 24h.

## Competitive Landscape (Google / Apple / commercial ASR)
- **Microsoft Azure LLM Speech 11-2026** (announced Dec 7) — fast transcription API jumps from 50 to 103 languages / 166 locales, no code changes needed; includes Hausa and Yoruba. ([windowsforum.com](https://windowsforum.com/news/azure-llm-speech-11-2026-adds-103-language-transcription-with-no-code-changes.455765/), [wisevoter.com](https://wisevoter.com/world/2026/12/09/microsoft-azure-speech-hausa-yoruba-transcription))
- **Microsoft MAI-Transcribe-2.5** (Dec 3) — 65 languages in preview, up to 10,000 bias keywords; reported 1 h audio in ~6 s. ([elma.sh](https://elma.sh/blog/december-2026-ai-releases))
- **Fish Audio Transcribe 2** (Dec 2) — transcribe-stream-2 (live) and transcribe-2-pro (files). ([nocode.mba](https://www.nocode.mba/ai-release-tracker/2026/12))
- **Google** — Gboard camera-based sign-to-text expanding to more Android phones (accessibility, not speech). No new Google/Apple/OpenAI STT announcements found. ([thebrief.news](https://www.thebrief.news/en/standard/article/49202/googles-sign-to-text-reaches-more-android-phones-through-gboard))

## AI Applications / Trending Models (Hugging Face, GitHub)
- **Qwen4-35B-A3B** dominates HF trending (~7K likes; unsloth GGUF ~14M downloads). Also trending: **Lightricks LTX-2.5** (video), **Amazon-FMR/Ergo**, **openbmb/MiniCPM5-15B-A2.5B**, **google/cellgemma-e4b** (biology), **facebook/universal-brain-base** (brain decoding). ([news-radar 12-09](https://github.com/datnguyenquy94/news-radar/issues/1330), [news-radar 12-08](https://github.com/datnguyenquy94/news-radar/issues/1321))
- **Google DeepMind Nano Banana 3** (image gen/edit) and **Meta Muse Ember 1.1** (small agent model, 30% cheaper) listed Dec 8. **MiniMax M4** — multimodal MoE, 2.74T total / 66B active, 1M context (release date unclear: Dec 3 vs Dec 9). ([llm-stats.com](https://llm-stats.com/llm-updates), [aiweekly.co](https://aiweekly.co/ai-news-today))
- **GitHub trending**: agent tooling keeps leading — thedotmack/claude-mem (+7.5K stars/week), max-sixty/worktrunk (git worktrees for agents), stablyai/orca (AI orchestrator), cactus-compute/cactus (on-device agentic AI — relevant for Android). ([github.com/trending](https://github.com/trending?since=weekly), [startupcorners.com](https://startupcorners.com/digest/devtools-digest-2026-12-09))

## Android App Development
- No notable new Android developer announcements in the last 24h. Context: Android 17 QPR2 shipped early (Nov 10) and its AOSP source (SDK 37.2) is now public; QPR3 expected ~March 2027. The Android Developers Blog has moved to developer.android.com/blog. ([androidauthority.com](https://www.androidauthority.com/android-17-qpr2-aosp-source-code-3742851/), [developer.android.com/blog](https://developer.android.com/blog))

## Advertising & IAP Trends
- No notable developments found in this window.
