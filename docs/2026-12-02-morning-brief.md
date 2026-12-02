# Morning Brief: 2026-12-02 (Wednesday)

> Focus areas: Speech Recognition (papers, tech, competitors) · AI Applications & Trending Models (Hugging Face, GitHub) · Android Development
> Window: roughly the last 24–48h. Where nothing new turned up, the latest relevant item is shown and labeled as such.

---

## 🎙️ Speech Recognition

**VISAI OpenSpeech: encoder-decoder ASR with adjustable inference cost (new, arXiv Nov 30 / Dec 1)**
A 337M-parameter ASR model for Thai, English and Chinese, plus a streaming variant. Weights and an ONNX inference server are released, with word boosting and WebSocket streaming. Worth a look as a deployable open baseline with a cost/accuracy knob.
[Source](https://voicevox.ai/news/visai-openspeech-an-encoder-decoder-asr-model-with-adjustable-inference-cost-2026-12-01)

**arXiv 2611.37415: Linguistic evaluation of ASR transcription errors (Nov 27)**
Phonetic and linguistic analysis of the errors a state-of-the-art open-source ASR system makes. It analyzes errors rather than proposing a new model, so it is useful for error taxonomy and post-correction work.
[arxiv.org/abs/2611.37415](https://arxiv.org/abs/2611.37415)

**Recent preprint themes (Nov 4–24, via Distill AI index)**
Small (29M) streaming recognizers and word-emission latency, LLM-based multi-talker streaming ASR, and audio-native ASR. No SOTA benchmark claim was confirmed this week.
[Distill AI: speech recognition](https://distillai.ai/topic/speech-recognition)

### Competitive landscape (commercial ASR / voice)
- **Nothing × ElevenLabs:** ElevenLabs will power transcription, speaker identification and the assistant voice on the Nothing Ear Note, which launches Dec 8. [Beebom](https://gadgets.beebom.com/news/nothing-ear-note-elevenlabs-partnership)
- **Deepgram (Nov 23):** The US-only endpoint is now GA. Nova-3 adds 4 languages and gets improved monolingual models for 22 languages. [Voice AI News W48](https://www.voiceaispace.com/news/voice-ai-news-2026-11-29-w48)
- **AssemblyAI:** Three task-specific STT models (Nov 17), following its first TTS model in October. [AlphaSignal](https://alphasignal.ai/news/assemblyai-s-tts-1-beats-elevenlabs-on-speed-with-47ms-first-audio)
- **Google:** Gemini voice in Apple CarPlay (Nov 11). Offline speech recognition and TTS were added to AI Edge Gallery (Nov 10) and are reachable on Android via ML Kit speech APIs. No new Google or Apple speech announcement in the last 24h. [Bloomberg](https://www.bloomberg.com/news/articles/2026-11-11/google-adds-gemini-voice-ai-assistant-to-apple-carplay) · [TUN](https://www.tun.com/home/google-ai-edge-gallery-brings-offline-speech-ai-to-phones/)

---

## 🤖 AI Applications & Trending Models

**Amazon Ergo: open-weight coding/agent model (Dec 1, AWS re:Invent)**
Amazon's open-weight model for coding and multi-step professional work. Amazon reports 74.2 on DeepSWE (vs. 77.9 for Kimi K3.1 Pro), and it runs fast on the new Trainium3SR chip. It is available on Hugging Face.
[CNBC](https://cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html) · [ITPro re:Invent live](https://www.itpro.com/it-infrastructure/live/aws-re-invent-2026-all-the-news-updates-and-announcements-from-the-day-one-keynote)

**AllenAI DR Tulu 2: open deep-research agent (Dec 1, HF blog)**
A 4B open deep-research agent from Ai2.
[Trendoday HF digest](https://trendoday.com/hugging-face/models/2026/12/01)

**Mistral Clipstral: 1.2B open-weight multimodal embedding model**
A new open-weight multimodal embedding model from Mistral, useful for retrieval over mixed media.
[AI model releases tracker](https://af.net/realtime/ai-model-releases-december-2026)

**Hugging Face trending (Dec 1)**
- `thinkingmachines/Inkling-2-Mini` is #1 for 8 straight days. Many quantized and adapter variants are trending alongside it.
- Sulphur-3, Bonsai 27B (ternary GGUF), Kandinsky-ImageSR-2.0 (#5), and the new entry NVIDIA Nemotron-Labs-Image-30B-A3B (#9).
- The theme is efficient and local inference through quantized variants.
[note.com top-10](https://note.com/fujimotec/n/n9a917bb6ef1e?hl=en) · [news-radar](https://github.com/datnguyenquy94/news-radar/issues/1256)

**GitHub trending (Dec 1–2)**
- **elementalsouls/Claude-BugHunter** gained about 1.5k stars in a day (~30.5k total). It is a Claude Code skill bundle for bug hunting and red-team work.
- Agent skill and harness repos dominate the list: obra/superpowers, diagram-design, last30days-skill.
- Steady movers: firecrawl, MoneyPrinterTurbo, minimind (trains a 64M LLM from scratch in about 2h), openvino.
[agents-radar](https://github.com/kouweizhu/agents-radar/issues/1188) · [ai-trending-hub](https://github.com/huiyishalou/ai-trending-hub/issues/237)

**Industry notes (single-source; verify before relying on them)**
- CNBC reports that Anthropic is delaying its next model's pretraining until January.
- An aggregator says OpenAI's newest model meets its "High" self-improvement threshold.
[TechCrunch AI](https://techcrunch.com/category/artificial-intelligence/)

---

## 📱 Android Development

No new release in the last 24h. The latest is the **Jetpack Compose November '26 release**:
- Compose 1.13 is stable, with adaptive Grid and Flexbox layouts, Progressive Blur and Formatted Text.
- Experimental APIs are cut by 52%.
- ConstraintLayout and MotionLayout in Compose are deprecated, and M2→M3 migration is recommended.
- Navigation 3 1.2 is out, and Jetpack AppState is in alpha.

[Android Developers Blog](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release)

---

## ✅ Takeaways
1. **Speech:** A quiet 24h. VISAI OpenSpeech is the only new open ASR release, and it is notable for its adjustable inference cost and ONNX serving.
2. **Competitors:** ElevenLabs is moving into hardware with Nothing (Dec 8). Deepgram and AssemblyAI keep shipping task-specific STT.
3. **Open models:** Amazon Ergo is the headline open-weight release. On HF, quantized and local-inference variants dominate.
4. **Android:** Nothing new since Compose 1.13.

*Note: many trending figures come from third-party digests and may differ slightly from the live Hugging Face and GitHub pages.*
