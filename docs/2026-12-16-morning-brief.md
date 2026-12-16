# Morning Brief — 2026-12-16

> **Coverage note:** Search turned up very little dated in the last 24 hours (Dec 15–16). Most items below are from the past ~10 days and are flagged with their dates. Several come from secondary coverage or company-reported benchmarks; check primary sources before relying on the numbers.

---

## 1. Speech Recognition

### Cohere Transcribe 2 (2B) + Transcribe 2 Nano (450M) — open weights, Dec 7
Apache-2.0 ASR models on Hugging Face covering 14 languages. Cohere reports a **4.39% average WER** on the Open ASR Leaderboard's English sets (Nano: 5.22%) and says this beats some commercial APIs. The Nano model is built to run on device.
- [letsdatascience.com](https://letsdatascience.com/news/cohere-releases-transcribe-2-and-450m-nano-open-speech-model-4aafaa08) · [siliconreport.com](https://www.siliconreport.com/cohere-launches-transcribe-2-with-lower-error-rate-adds-450m-nano)

### Apple paper: 995M-parameter ASR recipe — arXiv, Dec 10
**7.67% average WER** across 9 English benchmarks, slightly ahead of Parakeet-TDT v3, Canary-1B-v2 and Qwen3-ASR-0.6B. How it was built: pseudo-labels from Whisper and Parakeet on 10M hours of licensed speech, combined with ROVER, then RL post-training with GRPO using negative WER as the reward. *Based on one secondary write-up; the arXiv ID is not confirmed.*
- [aiweekly.co](https://aiweekly.co/alerts/apple-paper-details-995m-asr-recipe-beating-parakeet-canary)

### VoxNexus-ASR-v1: compact on-device streaming ASR — arXiv, Dec 9
A 24M-parameter streaming model in English and Mandarin with open weights. The authors claim it beats Whisper Turbo on their own benchmarks. Relevant for Android and on-device work.
- [ibl.ai summary](https://ibl.ai/blog/voxnexus-24m-speech-model-beats-whisper-turbo-what-it-measured.md)

### Tether TranscribePsy2 — open multilingual ASR (early Dec)
Batch-only models covering European languages. Benchmarks are against the Open ASR Leaderboard as of Dec 2.
- [letsdatascience.com](https://letsdatascience.com/news/tether-ai-research-releases-transcribepsy2-open-multilingual-ddee0d80)

**Context:** NVIDIA Nemotron 3.5 Transcribe (late Oct) still tops the English open-model leaderboard. → [Open ASR Leaderboard](https://huggingface.co/blog/open-asr-leaderboard)

## 2. Competitive Landscape (Google / Apple / commercial ASR)
- **Apple:** The ASR recipe paper above is the main signal. It shows Apple doing large-scale pseudo-labelling plus RL fine-tuning for WER.
- **Cohere** is now positioning open-weight ASR directly against commercial APIs.
- **Google:** No speech-specific announcement found in the last 24h.

## 3. AI Applications & Trending Models (Hugging Face / GitHub)
- **Qwen4 builds dominate HF trending.** They held 9 of the top 20 trending spots on Dec 7. Qwen4-35B-A3B (Apache-2.0, multimodal) was the first open Qwen4, released Dec 3–4. → [tproger.ru](https://tproger.ru/news/sborki-qwen4-zanyali-8-iz-20-mest-v-tope-trendov-hugging-face)
- **Ideogram 4.6 Dev (Dec 9):** 9.3B open-weights flow-matching model for image generation and editing. → [Global AI Community week 49](https://globalai.community/blog/model-releases-week-49-2026)
- **Ai2 SPECTER3 (Dec 8):** Four Apache-2.0 embedding models for searching scientific papers and patents. → [beevr.ai tracker](https://beevr.ai/blog/ai-model-releases-december-2026)
- **MiniMax M4:** Weights are promised after safety evaluations and were not on HF as of Dec 7.

## 4. ByteDance
- **Seed3D 3.0:** Image-to-3D with 4K geometry and 8K textures. Announced Dec 2; sources date the release between Dec 2 and Dec 14. Weights are closed and there is no API yet. → [cryptobriefing](https://cryptobriefing.com/bytedance-seed3d-3-0-4k-geometry-8k-textures/)
- **Seedance 3.0 (video)** is reportedly due in late December. → [TechNode](https://technode.com/2026/12/01/bytedance-reportedly-plans-seedance-3-0-release-in-late-december/)

## 5. Android App Development
- No new Android Developers Blog posts found for December. The blog announced on Oct 15 that it is moving off Blogger to [developer.android.com/blog](https://developer.android.com/blog), so check there directly.

## 6. Ads & IAP Trends
- **AppsFlyer annual data trends report (Dec 8):** Covers 67B paid installs. Customer-acquisition ad spend reached **$102B**. → [Advanced Television](https://www.advanced-television.com/2026/12/08/report-customer-acquisition-ad-spend-hits-102bn/)
- **Ongoing trend:** Gaming IAP fell about 2% YoY in H1 2026 while ad spend grew. Non-gaming apps and subscriptions are driving growth. → [PocketGamer.biz](https://www.pocketgamer.biz/mobile-gaming-iap-dipped-2-as-ad-spend-climbed-in-h1-2026/)

---

### Worth a closer look today
1. **Cohere Transcribe 2 Nano (450M):** Benchmark it against your current on-device ASR.
2. **Apple's ROVER + GRPO (−WER reward) recipe:** A useful approach if you are fine-tuning your own models.
3. **VoxNexus 24M streaming model:** A candidate for low-footprint Android ASR.
