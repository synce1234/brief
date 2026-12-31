# Morning Brief: December 31, 2026

🆕 marks news from Dec 30–31. Other items are ones earlier briefs missed, with their dates.

## Top 3
1. 🆕 **ESPnet shipped a security fix today.** If you use ESPnet, move to 202612.post2 before loading anyone else's model.
2. 🆕 **Google Play's new fees start today** in South Korea, Türkiye and South Africa.
3. **AdMob mediation on Android needs a build change in early 2027** if your app stays on the older Google Mobile Ads SDK.

## Speech Recognition
- 🆕 **ESPnet 202612.post2 (Dec 31)**: Fixes a flaw where loading a crafted model can run code on your machine. It is rated high severity (CVSS 8.8). ([release](https://github.com/espnet/espnet/releases/tag/v.202612.post2), [advisory](https://github.com/espnet/espnet/security/advisories/GHSA-q956-wxp9-mf6h))
  - **Affected:** 202612.post1 and earlier. This is separate from the flaw post1 fixed on Dec 8.
  - **ESPnet3:** setting `trust_user_code=False` does not protect you.
  - **ESPnet2:** affected when loading third-party models with `enh_s2t_task=True`.
  - **To do:** `pip install -U "espnet==202612.post2"`. It contains only this fix.
- **LLaDA3.0-Live, Ant Group (Dec 28)**: A 7.9B voice model for Chinese and English that listens while it speaks. The code is reported as Apache 2.0, but sources disagree on whether that covers all the weights, so check before commercial use. ([Neurohive](https://neurohive.io/en/news/llada3-0-live-ant-group-open-full-duplex-voice-model/), [Runtime Wire](https://runtimewire.com/article/ant-group-s-new-voice-model-keeps-listening-while-speaking))
- **dots.scribe technical report (December)**: Transcribes meetings and overlapping speech with speaker labels, in Chinese, English and Cantonese. One model directory lists open weights under Apache 2.0, which I could not confirm. ([arXiv 2612.37240](https://arxiv.org/abs/2612.37240), [directory](https://www.llmreference.com/model/dots-scribe))
- **No new release**: Whisper (v20250625), NeMo Speech (3.1.0), SpeechBrain (v1.1.2), whisper.cpp (v1.9.6), sherpa-onnx (v2.0.4). TinyASR on crates.io is still the Dec 16 version (0.1.0), from before the Apache 2.0 change.

## Competitive Landscape
No speech recognition launch dated Dec 30–31 turned up from Google, Apple, OpenAI, ElevenLabs, Deepgram, AssemblyAI or ByteDance.

## AI Applications and Trending Models
- **MiniCPM-o 5.5 is open (Dec 29)**: Yesterday's brief only listed it as trending. It sees, listens, speaks and calls tools in real time, and both code and weights are Apache 2.0. ([GitHub](https://github.com/OpenBMB/MiniCPM-o))
  - **On device:** the authors report it running in real time on an M4 iPad with about 7.6 GiB of memory.
  - **For your work:** the README gives no word error rate in text and does not mention Android support for this version.
- 🆕 **Kanti Tiny (on Hacker News this week)**: English text-to-speech in 254 KB, engine included, in plain C99 under Apache 2.0. The authors say it gets about 1 in 5 rare words wrong. ([GitHub](https://github.com/kantiai/kanti-tts))
- 🆕 **Gemini 4 code theft**: The FBI is reported to be investigating. Google still has not said whether model weights were taken. ([MLQ](https://mlq.ai/news/google-says-an-attacker-copied-gemini-4-hydrogen-and-carbon-code/))
- 🆕 **Coding tools**: Qwen Code SDK 0.35.1 is out (Dec 31). Claude Code is still at 2.1.358 (Dec 24). ([digest](https://github.com/datnguyenquy94/news-radar/issues/1553), [Claude Code](https://github.com/anthropics/claude-code/releases))

🆕 **Hugging Face trending, Dec 31** (from a [third-party digest](https://github.com/datnguyenquy94/news-radar/issues/1550), not checked against Hugging Face): Qwen4-35B-A3B and Muse-Glimmer-1.5-30B variants still dominate. TinyASR and neutts-mini-1 are the two speech models listed. Not in our recent briefs:
- **mistralai/NemoChonk-Nano-95B-A7B-Preview**: English and French chat model
- **zai-org/GLM-5.4**: text and image model
- **LoyalAI/loyal-6gb**: chat model with tool use, compressed to about 6 GB

🆕 **GitHub trending today** ([list](https://github.com/trending?since=daily)), selected:

| Repo | What it is | Stars today |
|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | Engineering skills for coding agents | 1,482 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Gives AI agents access to web data | 1,192 |
| [opendatalab/MinerU](https://github.com/opendatalab/MinerU) | Converts PDFs and Office files to Markdown or JSON | 971 |
| [shinyobjectz/raea](https://github.com/shinyobjectz/raea) | Makes video, motion graphics and games from prompts | 430 |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | ByteDance's agent framework for long-running tasks | 403 |
| [OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o) | Real-time multimodal model, covered above | 208 |

## Android App Development
Nothing new: no Android Developers Blog post since Dec 29 and no AndroidX release since Dec 21. The AdMob change below does affect Android builds.

## Advertising and IAP
- 🆕 **Google Play fees, effective today**: No change to the rates in yesterday's brief. The extra 5% for using Google Play Billing is announced for Türkiye, but for South Korea it still rests on press reports. Check Play Console before changing prices. ([Türkiye](https://shiftdelete.net/en/google-play-turkiye-alternative-billing-lower-fees), [Korea analysis](https://dev.to/younkyum/koreas-dec-31-google-play-10-fee-doing-the-real-math-22m2), [Google's fee page](https://support.google.com/googleplay/android-developer/answer/16954621?hl=en))
- **AdMob and Ad Manager mediation adapters are switching SDKs (announced Dec 11)**: Once Google's Next-Gen ads SDK reaches 2.0.0 in early 2027, new Android adapters will depend on it instead of the older SDK. ([Google](https://developers.google.com/ads/blog/posts/2026/12/prepare-for-android-mediation-adapters-built-with-next-gen))
  - **Already on Next-Gen:** nothing to do.
  - **Staying on the older SDK:** exclude the `ads-mobile-sdk` module in your app's Gradle file when you update adapters, or you may get duplicate-symbol build errors. ([instructions](https://developers.google.com/admob/android/mediation/exclude_next_gen_sdk_modules))
  - **Deadlines for the older SDK:** support is reported to end June 30, 2027, with shutdown on June 30, 2028.

---
**Coverage limits:** arXiv, Hugging Face, Google's support and developer documentation sites, and some news sites were blocked by this session's network settings. Read directly: GitHub pages, the PyPI, npm and crates.io registries, and developer.android.com. Everything else, including the papers, Play fees, the AdMob notice and news reports, rests on search summaries or third-party digests. The arXiv listings for Dec 30–31 could not be checked. Benchmark numbers are the authors' or vendors' own.
