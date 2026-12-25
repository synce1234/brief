# Morning Brief: December 25, 2026

A very quiet Christmas Day. Nothing in your focus areas was confirmed as released on Dec 25. 🆕 marks items from Dec 23–24 that yesterday's brief missed; older items show their dates.

## Top 3
1. **Google Play fees change in South Korea, Türkiye and South Africa on Dec 31.** If you sell there, check your billing setup this week.
2. 🆕 **Two speech papers worth reading**: SPARC (live transcription that labels speakers) and Search-ASR (web search to get names right).
3. **ML Kit's on-device speech recognition for Android is now in beta**, reportedly since Dec 8.

## Speech Recognition
- 🆕 **SPARC: streaming ASR with speaker labels (Dec 23)**: One end-to-end model transcribes continuous audio in fixed chunks and says who spoke. On full-length AMI meetings the authors report 31.9% cpWER (word errors including wrong speaker) on mixed headset audio and 44.7% on a distant mic. They put the closest earlier streaming system above 80%. ([arXiv 2612.38703](https://arxiv.org/abs/2612.38703))
- 🆕 **Search-ASR (Dec 23)**: A speech agent that searches the web to recover names and entities it would otherwise get wrong. The authors report beating the open-source baselines they tested on English and Chinese entity benchmarks. ([arXiv 2612.38649](https://arxiv.org/abs/2612.38649))
- **No new release**: Whisper (v20250625), NeMo Speech (3.1.0), ESPnet (202612.post1), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6), sherpa-onnx (v2.0.4).

## Competitive Landscape
No announcement dated Dec 24–25 from Google, Apple, Deepgram, ElevenLabs or AssemblyAI turned up.

- **Google ML Kit GenAI Speech Recognition (beta)**: Google's API page lists `com.google.mlkit:genai-speech-recognition:1.0.0-beta1`. A third-party blog dates the beta to Dec 8. Google's release notes appeared to still show alpha2, so confirm the version before adopting it. ([API page](https://developers.google.com/ml-kit/genai/speech-recognition/android), [blog](https://www.forasoft.com/blog/article/voice-activated-mobile-apps-ai-nlp-integration))

## AI Applications and Trending Models
- 🆕 **Z.ai GLM-5.4 open weights (Dec 23)**: A model of about 754B parameters; the default download is about 780 GB, so this is for servers only. The license is custom, with a revenue clause for companies selling access to the model. Reports disagree on the threshold, so read the license file itself. ([Pandaily](https://pandaily.com/zhipu-ai-glm-5-4-open-weights-754b-loop-transformer), [Digital Applied](https://www.digitalapplied.com/blog/glm-5-4-open-weights-licence-hardware))
- **NVIDIA's model plans (about Dec 22)**: Jensen Huang said on a podcast that NVIDIA will be a "frontier AI model company", naming five open-model lines including Nemotron. He said it does not need to lead in general-purpose language models. ([Sulat](https://news.sulat.com/2026/12/24/nvidia-frontier-models/), [The Factum](https://thefactum.ai/articles/9a1410fe-3d32-4525-9cc4-4ef944e56ccc))
- **Mistral Discovery (Dec 22)**: An internal team of about a dozen people building open AI for physics, chemistry and maths. ([Mistral](https://mistral.ai/news/mistral-discovery))
- **Claude Code**: No release since 2.1.358, covered yesterday. ([releases](https://github.com/anthropics/claude-code/releases))

**Hugging Face trending, Dec 25** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1493), not checked against Hugging Face): Qwen4-35B-A3B and DeepSeek-V4.1-Flash-1214 are still listed. Not in yesterday's brief: GLM-5.4, NemoChonk-Nano-95B-A7B-Preview (Mistral), Muse-Glimmer-1.5-30B (Meta, image and text) and loyal-6gb (a compressed 6 GB model for chat and tool use). No ASR models were listed.

**GitHub trending today** ([list](https://github.com/trending?since=daily)):

| Repo | What it is | Stars today |
|---|---|---|
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | Mobile app that runs AI coding agents on the phone | 2,386 |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UI/UX design skill for agents | 1,963 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | Turns websites into typed API clients | 1,522 |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Controls coding agents from any computer or phone | 1,283 |
| [Thysrael/Horizon](https://github.com/Thysrael/Horizon) | AI news radar that writes daily briefings | 1,026 |

Also relevant to voice: [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) (293 today) turns Amazon Echo devices into local Home Assistant voice satellites.

## Android App Development
Nothing new: no Android Developers Blog posts since Dec 17 and no AndroidX releases since Media3 on Dec 21.

## Advertising and IAP
- **Google Play fees, effective Dec 31**: New fees and wider billing choice reach South Korea, Türkiye and South Africa. For South Korea, reported rates on new installs are 20% for one-time purchases and 10% for subscriptions. One-time purchases on existing installs are reported at 25%. An extra 5% for using Google Play Billing is reported for South Korea and Türkiye. **To do:** confirm the rates and any enrollment steps in Play Console Help. ([Google's fee page](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en), [compliance notes](https://github.com/mjmirza/app-store-compliance/pull/2491), [Türkiye report](https://shiftdelete.net/en/google-play-turkiye-alternative-billing-lower-fees))
- **AppLovin and Criteo, next step Dec 29**: Criteo shareholders vote on moving the company from Luxembourg to Delaware, which must happen before it can accept AppLovin's $1.5B offer. A second vote would cover the deal itself, with closing targeted for mid-2027. ([Paperjam](https://en.paperjam.lu/article/applovin-has-set-its-sights-on-criteo-which-must-first-leave-luxembourg))
- **Japan's smartphone law, one year on (Dec 18)**: The regulator published its first monitoring report. Standard commissions are now reported at 26% for Apple and 25% for Google Play. ([CEA Digi Law](https://ceadigilaw.org/en/blog/japan-smartphone-law-one-year-lower-fees))
- **New Zealand (open until Jan 26, 2027)**: The Commerce Commission is consulting on a Google and Epic agreement that would cap some Play fees until 2032. ([App Developer Magazine](https://appdevelopermagazine.com/google-play-fees-review-opens/))

---
**Coverage limits:** arXiv, Hugging Face and Google's ML Kit and Play Console Help pages were blocked by this session's network settings. Only GitHub and developer.android.com pages were read directly; everything else, including both papers and the Play fee rates, rests on search summaries or third-party notes. No arXiv papers from Dec 24–25 turned up, but the listings could not be checked. Benchmark numbers are the authors' own.
