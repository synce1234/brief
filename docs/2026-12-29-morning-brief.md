# Morning Brief: December 29, 2026

🆕 marks news from Dec 28–29. Other items are ones earlier briefs missed, with their dates.

## Top 3
1. 🆕 **Android is changing its default TLS settings from January 2027.** Check your servers and any certificate pinning before March.
2. **Telegram released TinyASR**, offline speech recognition in 75 languages at about 30–38 MB per language. Its license is unclear, so settle that before using it in an app.
3. 🆕 **ByteDance's UI-TARS MCP servers are under attack**, and the npm packages are still unpatched.

## Speech Recognition
- **Telegram TinyASR (reported as Dec 17 or 24)**: Now on the Hugging Face trending list. It does streaming, punctuation, word timestamps and language identification, and is written in Rust with a C API. ([GitHub](https://github.com/dkaraush/tinyasr), [Hugging Face](https://huggingface.co/TelegramMessenger/TinyASR))
  - **Accuracy (authors' figures)**: English FLEURS word error rate is 7.8%, against 11.6% for Google ML Kit and 7.4% for Apple Speech.
  - **Cost on device**: about 120 MB of RAM, and about 48× real time on a Galaxy Z Fold7.
  - **License conflict**: the GitHub repo says Apache 2.0, but the Hugging Face card is reported as GPL-3.0, which would require publishing the source of an app that ships it. Ask the authors before shipping.
- **"A Bag of Tricks for Training a Frontier LLM-Based 1B ASR Model" (December)**: A full training recipe for a 995M-parameter English model. Reported average word error rate is 7.67%, against 7.89% for Qwen3-ASR-0.6B. No released weights turned up. ([arXiv 2612.15931](https://arxiv.org/abs/2612.15931))
- **Streaming Contextual Biasing for On-Device Speech LLMs (Dec 16)**: Helps a small streaming model recognize names from a long personal list. Retrieving only the likeliest entries made each decoding step 1.9× faster than using the full list. ([arXiv 2612.27663](https://arxiv.org/abs/2612.27663))
- **No new release**: Whisper (v20250625), NeMo Speech (3.1.0), ESPnet (202612.post1), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6), sherpa-onnx (v2.0.4).

## Competitive Landscape
No speech product announcement dated Dec 28–29 from Google or Apple turned up. Missed earlier:

- **Mistral Voxtral 3.1 (Dec 21, public preview)**: Three transcription models, one of them real-time, plus one text-to-speech model. Transcription costs $0.0035–$0.008 per minute (about $0.21–$0.48 per hour). Mistral claims 37% fewer errors than ElevenLabs Scribe v3, but its release notes reportedly give no benchmark figures. ([MLQ](https://mlq.ai/news/mistrals-voxtral-31-claims-37-fewer-transcription-errors-than-elevenlabs/), [explainx](https://explainx.ai/blog/mistral-voxtral-3-1-four-audio-models-37-percent-fewer-errors-elevenlabs-claimed-vs-verified-december-2026))
- **OpenAI Skydive (Dec 14)**: Controls a Mac by voice or text from the ChatGPT desktop app, using a live video feed of the screen. ([9to5Mac](https://9to5mac.com/2026/12/14/openai-launches-skydive-a-new-way-to-control-your-mac-by-voice-with-chatgpt/))

## AI Applications and Trending Models
- 🆕 **UI-TARS MCP servers exploited (CVE-2026-81735, CVSS 10.0)**: In HTTP mode the servers accept commands without a login. VulnCheck reported attacks on Dec 26. The fix is in the source code but had not reached npm as of Dec 28. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/), [HOL](https://hol.org/blog/bytedance-ui-tars-81735-mcp-rce))
  - **To do:** look for `mcp-http-server`, `@agent-infra/mcp-server-commands` and `@agent-infra/mcp-server-filesystem` in your projects. Remove them or run them over stdio only. If one was exposed on a network, rotate your keys.
- 🆕 **Google says Gemini 4 code was stolen (disclosed Dec 29)**: An attacker copied code for Gemini 4 Hydrogen and Carbon from a cloud test environment on Dec 24–25. Google found no evidence that customer or user data was accessed. It has not said whether model weights were taken. ([CyberScoop](https://cyberscoop.com/google-sec-disclosure-gemini-4-carbon-hydrogen-code-theft-breach/), [The Next Web](https://thenextweb.com/news/google-gemini-4-code-stolen-hydrogen-carbon-breach))
- 🆕 **Claude Desktop update (Dec 28)**: The hidden device check covered yesterday is reported as removed in versions 20.3155.2 and 19.39161.8. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/), [digest](https://github.com/diclogic/ai-daily-digest/issues/258))
- **ElevenLabs default voices expire Dec 31**: One digest reports that all 19 default voices stop working then. Check your voice IDs if you use its text-to-speech. ([digest](https://github.com/diclogic/ai-daily-digest/issues/258))
- **Claude Code**: Still at 2.1.358 (Dec 24). ([releases](https://github.com/anthropics/claude-code/releases))

🆕 **Hugging Face trending, Dec 29** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1531), not checked against Hugging Face): LTX-2.5, DeepSeek-V4.1-Flash-1214 and neutts-mini-1 are still listed. Not in our recent briefs:
- **TelegramMessenger/TinyASR**: speech recognition, covered above
- **sand-ai/MAGI-2**: generates video with audio
- **nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF**: 4B text model for local use

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)):

| Repo | What it is | Stars today |
|---|---|---|
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | Autonomous red-team agent | 2,514 |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that make 2D game art | 2,028 |
| [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) | Unofficial WeChat client for desktop, CLI and agents | 1,875 |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | CLI that lets agents read and search sites | 1,682 |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | AI news radar | 1,223 |

## Android App Development
- 🆕 **Quantum-resistant TLS on Android 12 and newer (Dec 29)**: Rolls out automatically through Google Play system updates. ([post](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era))
  - **January 2027**: `HttpsURLConnection` and OkHttp in its default setup start preferring the new X25519MLKEM768 key exchange. Check that servers, CDNs and firewalls accept larger, multi-packet connection requests.
  - **Shortly after Chrome's March 2027 change**: Android stops trusting public root and intermediate certificates that use ECDSA P-256. P-256 leaf certificates still work.
  - **To do:** review certificate pins before March, and update OkHttp, Cronet and any bundled TLS library.
- **Google Play memory and code-size rules, from Feb 15, 2027 (announced Dec 9)**: Apps over the memory limits, or eligible apps with too little DEX code optimization, may lose visibility or face limits on updates and new installs. **To do:** check the memory figures in Android vitals and confirm R8 is on. ([announcement](https://support.google.com/googleplay/android-developer/answer/19029379?hl=en), [requirements](https://support.google.com/googleplay/android-developer/answer/17492799?hl=en))
- **AndroidX**: No releases since Dec 21.

## Advertising and IAP
- **Google Play fees change on Thursday, Dec 31** in South Korea, Türkiye and South Africa. No new detail today: the extra 5% Google Play Billing fee is still unconfirmed for South Korea and South Africa. Check [Google's fee page](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en).
- 🆕 **Criteo shareholders approved the move to the US (Dec 29)**: About 96% voted in favor, and the move is due to take effect Jan 1. This does not approve AppLovin's $1.5B offer, which still needs a works council consultation, a second vote and regulators. ([PPC Land](https://ppc.land/criteo-wins-96-vote-to-become-american-applovin-is-waiting/))

---
**Coverage limits:** arXiv, Hugging Face, Android Weekly and many news sites were blocked by this session's network settings. Only GitHub and developer.android.com pages were read directly. Everything else, including the papers, Play Console Help pages and news reports, rests on search summaries or third-party digests. No arXiv speech papers from Dec 28–29 turned up, but the listings could not be checked. Benchmark numbers are the authors' or vendors' own.
