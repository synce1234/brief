# Morning Brief: January 1, 2027

🆕 marks news from Dec 31 – Jan 1. Other items are ones earlier briefs missed or dates now close, with their dates.

## Top 3
1. **OpenAI shuts down three text-to-speech models on Wednesday, Jan 6**, and its hosted Whisper API on Feb 26. Check any app or backend that calls them.
2. 🆕 **Plaud confirmed a breach of customer recordings and transcripts.** It matters to anyone storing speech data in the cloud.
3. **Android developer verification starts going global this month.** Confirm that all your package names are registered.

## Speech Recognition
- 🆕 **TinyASR fixes (Dec 31 – Jan 1)**: About 18 commits, many fixing lost text: dropped first words, cut sentences, and speech lost at the start of file chunks. An integration guide was also added. ([commits](https://github.com/dkaraush/tinyasr/commits/main))
  - **To do:** if you are testing it, build from the latest GitHub code. The crates.io package is still the Dec 16 version (0.1.0).
- **Hugging Face speech-to-speech (trending on GitHub today)**: A voice agent that runs entirely on your computer, Apache 2.0. Its default recognizer is Parakeet TDT, and it also supports Whisper, Qwen3-ASR and Nemotron streaming. ([GitHub](https://github.com/huggingface/speech-to-speech))
- **No new release**: Whisper (v20250625), NeMo Speech (3.1.0), ESPnet (202612.post2, yesterday's security fix), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6), sherpa-onnx (v2.0.4).
- **Papers**: No new speech recognition paper from Dec 31 – Jan 1 turned up, but I could not check the arXiv listings.

## Competitive Landscape
- **OpenAI speech shutdowns** ([OpenAI's list](https://developers.openai.com/api/docs/deprecations)):

  | Ends | Models | OpenAI's replacement |
  |---|---|---|
  | **Jan 6** | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` | `gpt-realtime-2.1-mini` |
  | **Feb 26** | `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-transcribe-diarize` | `gpt-transcribe` or `gpt-live-transcribe` |

  - **Neither is a simple rename.** The text-to-speech replacement is reported to use the Realtime API instead of the speech endpoint. `gpt-transcribe` is reported to lack word timestamps and SRT output. ([TTS](https://github.com/framerslab/agentos-extensions/issues/672), [transcription](https://dev.to/rowfeed/whisper-1-shuts-down-on-26-february-2027-how-to-keep-timestamps-and-srt-files-16a))
  - **Open-source Whisper is not affected.** This only concerns OpenAI's hosted API.
- 🆕 **Plaud breach (confirmed Dec 31)**: An intruder reached recordings, transcripts and AI summaries of some customers in Plaud's cloud storage. Plaud has not said how many, and says its devices are unaffected. ([9to5Google](https://9to5google.com/2027/01/01/plaud-says-data-breach-compromised-user-recordings-and-ai-transcripts/), [Plaud's notice](https://security.plaud.ai/notice))
- 🆕 **Microsoft MAI-Transcribe-2.5 promotional price**: The $0.10 per hour rate was listed as ending Dec 31, and no 2027 price turned up. Check before budgeting on it. ([Beri](https://www.beri.net/article/microsoft-mai-transcribe-2-5-speech-to-text-0-10-per-hour-promo-fleurs-4-5-wer-65-languages-azure-speech-foundry-vs-scribe-gemini-gpt-transcribe))
- **Google and Apple**: No speech product announcement from Dec 31 – Jan 1 turned up.

## AI Applications and Trending Models
- 🆕 **ChatGPT Desktop uploaded local code despite opt-outs (reported Dec 31)**: With training and analytics turned off, the app still sent uncommitted code changes to OpenAI. ([Mooth](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass), [HOL](https://hol.org/blog/chatgpt-desktop-code-upload))
  - **OpenAI's response:** it blamed a bug from June, turned the feature off, and says it will delete the data and did not train on it. That has not been independently checked.
  - **Not affected, per Mooth:** the separate Codex CLI, and the desktop app when used with an API key.
  - **To do:** if you opened private repositories in the app, check whether your uncommitted changes held any keys, and rotate them.
- 🆕 **River-1-Base, River AI (Dec 31)**: A 2.66-trillion-parameter model with open weights and a 1M-token context. It is a base model, not a chat model, and far too large for a workstation. The custom license is reported to allow commercial use. ([River AI](https://river.ai/river-1-base), [Chip Dispatch](https://chipdispatch.com/articles/river-ai-releases-2-66t-parameter-open-model-after-7-5m-run))
- 🆕 **Coding tools**: Qwen Code 0.36.0 (Jan 1) now asks for approval when a read-only shell command reads outside the workspace. A 1.0.0 beta is also on npm. Claude Code is still at 2.1.358 (Dec 24). ([Qwen Code](https://github.com/QwenLM/qwen-code/releases))

🆕 **Hugging Face trending, Jan 1** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1559), not checked against Hugging Face): Little changed. Qwen4-35B-A3B and Muse-Glimmer-1.5-30B variants still lead, and TinyASR and neutts-mini-1 are still the speech models listed.

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)), selected:

| Repo | What it is | Stars today |
|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | Engineering skills for coding agents | 1,052 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Gives AI agents access to web data | 912 |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | AI security tester for web apps and APIs | 450 |
| [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | Real-time model that sees, listens and speaks | 365 |
| [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) | Local voice agent, covered above | 225 |
| [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | Tests and security-scans AI agent skills | 153 |

## Android App Development
- **Developer verification goes global this month (announced Nov 19)**: It starts with Google Play, Galaxy Store, Honor, Oppo, Xiaomi, Transsion and Vivo, then expands to all countries and install sources over several months. Google has not given a day. ([post](https://developer.android.com/blog/posts/android-developer-verification-2027))
  - **On Google Play:** Google says 99% of apps are registered automatically. Check Play Console for the rest, including builds you distribute elsewhere. ([overview](https://developer.android.com/developer-verification))
  - **On Galaxy Store:** unverified apps are reported to be hidden and to stop getting updates once enforcement begins. One site gives Jan 27 as the date, which I could not confirm. ([Android Authority](https://www.androidauthority.com/samsung-galaxy-store-unverified-developer-messages-3748487/), [Android Pure](https://androidpure.com/galaxy-store-unverified-apps-january-27))
- **Quantum-resistant TLS**: The default change covered on Dec 29 is also due this month. Test your servers if you have not yet.
- **Nothing else new**: no Android Developers Blog post since Dec 29 and no AndroidX release since Dec 21.

## Advertising and IAP
- 🆕 **Google Play fees, day two**: Google's Korea help page confirms the new service fees from Dec 31. Its fee page is reported to still show no Play Billing fee for South Korea, Türkiye or South Africa as of today, so the extra 5% remains unsettled there. ([Korea help page](https://support.google.com/googleplay/android-developer/answer/11222040?hl=en), [fee comparison](https://dev.to/zoftaa_ltd/app-store-fees-what-apple-and-google-play-take-3jgh))
- **Ads**: No notable news from Dec 31 – Jan 1 turned up.

---
**Coverage limits:** arXiv, Hugging Face and the Android Developers Blog's old address were blocked by this session's network settings. Read directly: GitHub pages, the PyPI, npm and crates.io registries, and developer.android.com. Everything else, including OpenAI's shutdown list, Google's help pages and news reports, rests on search summaries. Whisper, SpeechBrain and ESPnet versions were checked on PyPI only. New Year's Day is a quiet news day.
