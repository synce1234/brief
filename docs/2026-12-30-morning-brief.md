# Morning Brief: December 30, 2026

🆕 marks news from Dec 29–30. Other items are ones earlier briefs missed, with their dates.

## Top 3
1. 🆕 **TinyASR is now Apache 2.0**, for both code and models. This settles the license conflict in yesterday's brief: you can ship it in a closed-source Android app.
2. 🆕 **Fixed UI-TARS MCP packages are on npm.** Update today if you use any of them.
3. 🆕 **Alibaba launched Qwen-Audio-4**, including speech recognition for 153 languages. It is API only, with no open weights.

## Speech Recognition
- 🆕 **Telegram TinyASR relicensed (Dec 29)**: Changed from GPL-3.0 to Apache 2.0. The README says this covers the model files too. ([GitHub](https://github.com/dkaraush/tinyasr), [commits](https://github.com/dkaraush/tinyasr/commits/main), [The New Stack](https://thenewstack.io/telegram-tinyasr-apache-license/))
  - **Use the GitHub version.** The crates.io package (0.1.0, Dec 16) is still GPL-3.0-or-later.
  - **For Android:** the README mentions a C API but no ready-made Android or JNI package, so expect to write that layer yourself.
  - **Context biasing** (steering recognition toward chosen words) was added on Dec 19.
- 🆕 **Long-Context Adaptation and Test-Time Self-Training for ASR on Dysarthric Speech (Dec 29)**: Adapts recognition to impaired speech using long recordings. ([arXiv 2612.46818](https://arxiv.org/abs/2612.46818))
- **Speech-LLM for Faithful Disfluency-aware L2 Transcription (Dec 25)**: Compares ways to pair language models with speech models when transcribing second-language speakers, keeping their hesitations. ([arXiv 2612.42382](https://arxiv.org/abs/2612.42382))
- **SPARC, streaming speaker-attributed ASR (Dec 23)**: One model transcribes and labels speakers live. Chunk length sets the trade-off between accuracy and delay. ([arXiv 2612.38703](https://arxiv.org/abs/2612.38703))
- **sherpa-onnx (Dec 28)**: Refreshed its prebuilt models for Rockchip NPUs, mainly RK3562 builds of Paraformer and SenseVoice. The library itself is still v2.0.4. ([releases](https://github.com/k2-fsa/sherpa-onnx/releases))
- **No new release**: Whisper (v20250625), NeMo Speech (3.1.0), ESPnet (202612.post1), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6).

## Competitive Landscape
- 🆕 **Alibaba Qwen-Audio-4 (Dec 30)**: Three hosted models. ([TechNode](https://technode.com/2026/12/30/alibaba-launches-qwen-audio-4-models-trained-partly-on-its-own-ai-chips/), [DEV](https://dev.to/paullovelace/qwen-audio-4-live-costs-27-cents-a-minute-full-duplex-voice-tops-tts-boards-but-tts-and-asr-ekg))
  - **ASR**: 153 languages, with real-time speaker separation. Alibaba claims 42.2% fewer errors on average than its previous model across 16 languages, but gave no per-language results or price.
  - **Live**: real-time voice conversation, from about ¥0.18 ($0.027) per minute.
  - **TTS**: 138 languages. Reported as first on the Artificial Analysis text-to-speech leaderboard.
- **Google and Apple**: No speech product announcement from Dec 29–30 turned up.

## AI Applications and Trending Models
- 🆕 **UI-TARS MCP fix published (CVE-2026-81735, CVSS 10.0)**: The npm registry shows new versions from today, about 15:16–15:33 UTC. Yesterday's brief said none existed.
  - **To do:** move to `mcp-http-server` 1.2.5, and to 1.2.30 of `@agent-infra/mcp-server-commands`, `mcp-server-filesystem` and `mcp-server-browser`.
  - **The fix is narrow.** In the published `mcp-http-server` code, the default address changed from all network interfaces to `127.0.0.1`. I saw no built-in login, so do not set `--host 0.0.0.0`; stdio is still safest.
  - If a server was ever reachable from a network, rotate its keys. Updating does not undo a break-in.
- 🆕 **Gemini 4 code theft, more detail (Dec 29–30)**: The attacker reportedly used a vulnerability involving an employee credential. Google says it saw no access to customer, user or training data, and still has not said clearly whether model weights were taken. ([PBS](https://www.pbs.org/newshour/nation/google-says-hacker-stole-gemini-4-ai-code-in-christmas-intrusion), [Al Jazeera](https://www.aljazeera.com/economy/2026/12/30/google-says-hackers-stole-code-from-gemini-ai-models), [Tom's Hardware](https://www.tomshardware.com/tech-industry/cyber-security/google-reports-that-hackers-got-their-hands-on-copies-of-code-related-to-its-latest-gemini-4-models-company-stops-short-of-saying-that-crucial-model-weights-were-stolen))
- 🆕 **Ant Group Duo 1.2 (reported Dec 29)**: Video-call AI. The code is Apache 2.0, but the weights' license reportedly grants no rights in the US, EU, UK or South Korea. ([Tech Times](https://techtimes.com/articles/333101/20261229/chinas-ant-group-releases-duo-12-video-call-ai-model-license-excludes-us.htm))
- **ElevenLabs reminder**: Its default voices are reported to expire tomorrow, Dec 31.
- **Claude Code**: Still at 2.1.358 (Dec 24). ([releases](https://github.com/anthropics/claude-code/releases))

🆕 **Hugging Face trending, Dec 30** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1541), not checked against Hugging Face): Qwen4-35B-A3B and Muse-Glimmer-1.5-30B variants dominate, and TinyASR is reported in the top 5. Others listed:
- **openbmb/MiniCPM-o-5_5**: compact any-to-any model aimed at on-device use
- **inclusionAI/Ling-3.3-flash**: vision-language model for agents
- **tencent/Hy4.1-flash**: text model tuned for speed

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)), selected:

| Repo | What it is | Stars today |
|---|---|---|
| [cursor/plugins](https://github.com/cursor/plugins) | Cursor plugin specification and official plugins | 2,631 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that make 2D game art | 2,252 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Engineering skills for coding agents | 1,703 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | UI design guidance for coding agents | 1,077 |
| [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | Text-to-speech in 30 languages with voice cloning, Apache 2.0 | 487 |

## Android App Development
- **No new Android Developers Blog post** since yesterday's quantum-resistant TLS item, and no AndroidX release since Dec 21.
- **New garbage collection trigger in Android Runtime (Dec 17)**: Android is adding time-based triggering, which changes when apps' memory is collected. Worth reading before the Feb 15 Google Play memory rules. ([blog](https://developer.android.com/blog))

## Advertising and IAP
- **Google Play fees change tomorrow, Dec 31**, in South Korea, Türkiye and South Africa. Korean press now gives detailed rates for Korea. ([e-focus](https://www.e-focus.co.kr/news/articleView.html?idxno=3003429), [Solution News](https://www.solnews.co.kr/news/articleView.html?idxno=85308), [Google's fee page](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en))
  - **First $1M a year**: 10% service fee.
  - **Existing installs, above $1M**: 25% service fee plus 5% for Google Play Billing, so still 30%.
  - **External web payment**: now allowed, with a 20% service fee on ordinary purchases.
  - **Still unconfirmed by Google**: its page says billing fees outside the launched markets are "forthcoming", so the 5% for Korea rests on press reports. Check Play Console before changing prices.
- **Ads**: No notable news from Dec 29–30 turned up.

---
**Coverage limits:** arXiv, Hugging Face, Android Weekly and some news sites were blocked by this session's network settings. Read directly: GitHub pages, the npm and crates.io registries, and developer.android.com. Everything else, including the papers, Google's fee page and news reports, rests on search summaries. The full arXiv listings for Dec 29–30 could not be checked. Benchmark numbers are the vendors' own.
