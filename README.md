# Local AI GPU VRAM Guide & Measured RTX 5090 / 4090 / 3090 Benchmarks (2026)

[![Interactive GPU Finder](https://img.shields.io/badge/Interactive%20Finder-furkangozukara.com%2Ffinder-0284C7?style=flat-square)](https://furkangozukara.com/finder/)
[![Benchmarks DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25260853-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.25260853)
[![Hardware Matrix DOI](https://img.shields.io/badge/Hardware%20Matrix%20DOI-10.5281%2Fzenodo.25266010-1682D4?style=flat-square)](https://doi.org/10.5281/zenodo.25266010)
[![Hugging Face Space](https://img.shields.io/badge/Hugging%20Face-SECourses%20Finder-FF9D00?style=flat-square)](https://huggingface.co/spaces/MonsterMMORPG/SECourses-Local-AI-Finder)
[![YouTube @SECourses](https://img.shields.io/badge/YouTube-@SECourses%20(530%2B%20Videos)-FF0000?style=flat-square)](https://www.youtube.com/@SECourses)

Curated by **Dr. Furkan Gözükara, Ph.D.** (Assistant Professor of Computer Engineering, Mersin University & Founder of **SECourses**) — [ORCID `0000-0001-9379-2163`](https://orcid.org/0000-0001-9379-2163) · [Wikidata `Q142331607`](https://www.wikidata.org/wiki/Q142331607) · [OpenAlex `A5091733798`](https://openalex.org/A5091733798).

> **Interactive Web App:** Filter 88+ local AI apps, 1-click installers, presets, and guides by your exact GPU VRAM at **[furkangozukara.com/finder/](https://furkangozukara.com/finder/)** (also mirrored on [Hugging Face Spaces](https://huggingface.co/spaces/MonsterMMORPG/SECourses-Local-AI-Finder) and [Claude Artifact](https://claude.ai/artifact/Cy53d9MhwfuzrwXMFwzNzE)).

> [!IMPORTANT]
> **The apps, 1-click installers and VRAM presets measured here are on Patreon:** [ComfyUI installer](https://www.patreon.com/posts/105023709) · [SwarmUI installer and model downloader](https://www.patreon.com/posts/114517862) · [Upscaler Pro](https://www.patreon.com/posts/150202809) · [Musubi Tuner app](https://www.patreon.com/posts/137551634) · **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use them in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

---

## 1. GPU VRAM Compatibility Matrix (4 GB to 96 GB+)

| VRAM Tier | Representative GPUs | Validated Local Inference | Validated Training & Notes |
|---|---|---|---|
| **4 GB** | GTX 1650 / RTX 3050 Mobile | Wan 2.1 1.3B (`480x832`, ~3.5 GB), AuraSR stills (<5 GB) | FLUX LoRA via Kohya SS GUI (FP8 + block swap + selective layers) |
| **6 GB** | RTX 2060 / 3060 Laptop / 4050 | FramePack I2V, Ultimate TTS (IndexTTS 2.5 / OmniVoice / AuK), Whisper batch 2 | FLUX DreamBooth, Qwen Image LoRA, Wan 2.2 LoRA (Musubi), SDXL DreamBooth (Kohya) |
| **8 GB** | RTX 3070 / 4060 / 5060 | FlashVSR+ HD video upscaling, SeedVR2 (GGUF/FP8 + swap), Z-Image Turbo | OneTrainer SDXL (8.5 GB), Ostris AI Toolkit 8 GB config, Kohya FLUX LoRA |
| **12 GB** | RTX 3060 12G / 4070 / 5070 | SUPIR image upscaler, Wan 2.2 FP8/GGUF + block swap, ComfyUI/SwarmUI presets | OneTrainer SDXL DreamBooth (`10.3 GB` on RTX 3060, `3.72 s/it`), Musubi 12 GB presets |
| **16 GB** | RTX 4080 / 5070 Ti / 5080 | FLUX.1-dev NF4 v2 recommended tier, 4K video upscaling, Whisper batch 16 | Fast FLUX, Qwen Image & Wan 2.2 LoRA training with minimal swapping |
| **24 GB** | RTX 3090 / 3090 Ti / 4090 | FLUX.1-dev FP8 (`19.33 GB` peak, `1.6 it/s` on 4090), Wan 2.1 14B (~17 GB) | Kohya SDXL Tier 1 (`16.3 GB`), OneTrainer SDXL (`1.45 s/it` on 3090 Ti) |
| **32 GB** | RTX 5090 (`sm_120`, CUDA 13) | NVFP4, Wan 2.1 CausVid (`8.4 s/it`), FlashVSR+ 4K (`1m 45s`), FaceFusion `60 FPS` | Full-speed FLUX, Qwen Image & Wan 2.2 fine-tuning; Canary-Qwen `168x` real-time |
| **48 – 96 GB+** | RTX A6000 / PRO 6000 / H100 / H200 | Wan 2.1 FP16 (`~57 GB` on 96 GB PRO 6000), multi-GPU SwarmUI backends | Studio batch training; H200 NVL (`141 GB HBM`) fastest for heavy fine-tunes |

Full archived PDF report (permanent DOI): **[10.5281/zenodo.25266010](https://doi.org/10.5281/zenodo.25266010)**

---

## 2. Highlighted Measured GPU Speed Benchmarks

Measured from real SECourses tutorial runs (full live table on [furkangozukara.com](https://furkangozukara.com/guides/gpu-benchmarks-rtx-5090-4090-3090-ai-speeds/) and Zenodo DOI [10.5281/zenodo.25260853](https://doi.org/10.5281/zenodo.25260853)):

| Workload | Model & Settings | GPU | Measured Speed |
|---|---|---|---|
| **Text-to-Video** | Wan 2.1 + CausVid LoRA, 8 steps, 576x1008 | RTX 5090 vs 3090 Ti | `8.4 s/it` (`90 s`) vs `18.2 s/it` (`170 s`) |
| **Talking Avatar** | LongCat Avatar 1.6, 15 s 720p (8 / 4 / 3 steps) | RTX 5090 | `12m 35s` / `6m 33s` / `4m 24s` |
| **Ref-to-Video + Audio** | FastH3 Omni, 5 s 1344x768 with sound | RTX 5090 | `56.0 s` |
| **4K Video Upscaling** | FlashVSR+ Turbo vs MiniMax Open-H3 vs SeedVR2 (5 s -> 4K) | RTX 5090 | `1m 45s` vs `6–7.5 min` vs `8–10 min` |
| **Text-to-Image** | FLUX SRPO NVFP4 / Fibo 2.0 Turbo / SANA 1024px | RTX 5090 / 4090 / 3090 / 3060 | `5.7 s` (FLUX NVFP4) / `1.9 s` (Fibo Turbo) / `2s / 4s / 9.5s` (SANA) |
| **Speech Transcription** | Canary-Qwen INT8 vs Whisper large-v3 INT8 (1h 29m lecture) | RTX 5090 | `32 s` (`168x RT`) vs `1m 15s` (`71x RT`) |
| **Offline Voice Cloning** | IndexTTS 2.5 (31 s speech) / OmniVoice (10x 32 s takes) | RTX 5090 | `18 s` / `26.5 s` |
| **Local AI Music** | ACE-Step 1.5 XL full song (Torch Compile warm) | RTX 5090 | `20 – 30 s` (`8.3 GB` peak with INT8 ConvRot) |
| **Face Swap** | FaceFusion 3.5 real-time | RTX 5090 | `60 FPS` |

### Watch the tests and low-VRAM tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=yOj9PYq3XYM"><img src="https://img.youtube.com/vi/yOj9PYq3XYM/maxresdefault.jpg" width="100%" alt="Generate AI Images 2x Faster in ComfyUI and SwarmUI: NVFP4 and CUDA 13 on RTX 50 Explained"></a><br><a href="https://www.youtube.com/watch?v=yOj9PYq3XYM"><b>Generate AI Images 2x Faster in ComfyUI and SwarmUI: NVFP4 and CUDA 13 on RTX 50 Explained</b></a><br><a href="https://furkangozukara.com/videos/make-ai-images-2x-faster-on-rtx-50-gpus-nvfp4-with-cuda-13-in-comfyui/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=XDzspWgnzxI"><img src="https://img.youtube.com/vi/XDzspWgnzxI/maxresdefault.jpg" width="100%" alt="Which FLUX Dev Model Format Is Fastest? GGUF, FP8 Scaled, NVFP4 and BF16 Tested in ComfyUI"></a><br><a href="https://www.youtube.com/watch?v=XDzspWgnzxI"><b>Which FLUX Dev Model Format Is Fastest? GGUF, FP8 Scaled, NVFP4 and BF16 Tested in ComfyUI</b></a><br><a href="https://furkangozukara.com/videos/stop-using-gguf-for-flux-dev-fp8-scaled-and-nvfp4-run-up-to-2x-faster/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=QHa7-HG5cgE"><img src="https://img.youtube.com/vi/QHa7-HG5cgE/maxresdefault.jpg" width="100%" alt="Every AI Video Upscaler Tested and Timed: RelayVSR Takes Gold at 60 Seconds"></a><br><a href="https://www.youtube.com/watch?v=QHa7-HG5cgE"><b>Every AI Video Upscaler Tested and Timed: RelayVSR Takes Gold at 60 Seconds</b></a><br><a href="https://furkangozukara.com/videos/night-race-to-4k-relayvsr-beats-flashvsr-and-seedvr2-on-the-same/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ezD6QO14kRc"><img src="https://img.youtube.com/vi/ezD6QO14kRc/maxresdefault.jpg" width="100%" alt="How to Train a Z-Image Turbo LoRA on an 8GB GPU With Ostris AI Toolkit (Step by Step)"></a><br><a href="https://www.youtube.com/watch?v=ezD6QO14kRc"><b>How to Train a Z-Image Turbo LoRA on an 8GB GPU With Ostris AI Toolkit (Step by Step)</b></a><br><a href="https://furkangozukara.com/videos/train-an-ai-on-your-own-photos-with-an-8gb-gpu-z-image-turbo-lora/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=djv29eWBBag"><img src="https://img.youtube.com/vi/djv29eWBBag/maxresdefault.jpg" width="100%" alt="Tela C++/CUDA Engine: MiniMax H3 Up to 2x Faster for Text to Video, Image to Video and Avatars"></a><br><a href="https://www.youtube.com/watch?v=djv29eWBBag"><b>Tela C++/CUDA Engine: MiniMax H3 Up to 2x Faster for Text to Video, Image to Video and Avatars</b></a><br><a href="https://furkangozukara.com/videos/tela-c-cuda-engine-minimax-h3-up-to-2x-faster-for-text-to-video-image/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ptuLL0C72Ms"><img src="https://img.youtube.com/vi/ptuLL0C72Ms/maxresdefault.jpg" width="100%" alt="Old Manual AI Setup vs New 1-Click Installer: CUDA, cuDNN, Python and VS Build Tools on Windows"></a><br><a href="https://www.youtube.com/watch?v=ptuLL0C72Ms"><b>Old Manual AI Setup vs New 1-Click Installer: CUDA, cuDNN, Python and VS Build Tools on Windows</b></a><br><a href="https://furkangozukara.com/videos/stop-installing-cuda-and-python-by-hand-one-click-gets-your-pc-ready/">Chapters, notes and transcript</a></td>
</tr>
</table>

---

## 3. Cloud GPU Pricing Snapshot (RunPod vs Massed Compute vs SimplePod)

| GPU / Resource | SimplePod (Jan 2026) | Massed Compute w/ coupon `SECourses` | RunPod Reference |
|---|---|---|---|
| **RTX 4090 (24 GB)** | `$0.36 / hr` | — | `$0.59 / hr` |
| **RTX 5090 (32 GB)** | `$0.44 / hr` | Coupon supported | `$0.89 / hr` |
| **RTX PRO 6000 (96 GB)** | `$0.79 / hr` | `$1.47 / hr` | `$1.84 – $2.08 / hr` |
| **RTX A6000 ADA / L40S (48 GB)** | — | `$0.56 / hr` / `$0.61 / hr` | `$0.86 / $0.95 / hr` |
| **H100 PCIe / A100 SXM4 (80 GB)** | — | `$1.76 / hr` / `$0.92 / hr` | `$2.57 / hr` (H100) |
| **100 GB Persistent Storage / Month** | `$3 / mo` | Included | `$7 / mo` |

Full comparison & reliability notes: [RunPod vs Massed Compute vs SimplePod Guide](https://furkangozukara.com/guides/runpod-vs-massed-compute-vs-simplepod/)

---

## 4. All 15 Canonical Guides on `furkangozukara.com`

1. [RTX 5090 vs 4090 vs 3090 Ti: Measured AI Speeds](https://furkangozukara.com/guides/gpu-benchmarks-rtx-5090-4090-3090-ai-speeds/)
2. [Best Local Video Upscaler in 2026 (Topaz Video AI Alternative)](https://furkangozukara.com/guides/best-local-video-upscaler-topaz-alternative/)
3. [SeedVR2 vs FlashVSR+ Video Upscaling Compared](https://furkangozukara.com/guides/seedvr2-vs-flashvsr-video-upscaling/)
4. [Local ElevenLabs Alternative: Offline Voice Cloning, TTS & AI Music](https://furkangozukara.com/guides/elevenlabs-alternative-local-voice-cloning-tts/)
5. [Best Local TTS & Voice Cloning Models Compared](https://furkangozukara.com/guides/best-local-tts-voice-cloning/)
6. [ComfyUI 1-Click Installer With Sage Attention on Windows](https://furkangozukara.com/guides/comfyui-1-click-install-sage-attention-windows/)
7. [SwarmUI Install Guide: ComfyUI Backend, 105+ Presets & Model Downloader](https://furkangozukara.com/guides/swarmui-install-guide-presets-model-downloader/)
8. [Wan 2.2 Local Video Generation Requirements & Setup Guide](https://furkangozukara.com/guides/wan-2-2-local-video-generation-guide/)
9. [How to Train a LoRA on a Low VRAM GPU (4 GB, 6 GB & 8 GB)](https://furkangozukara.com/guides/train-lora-on-low-vram-gpu/)
10. [Kohya FLUX LoRA Training Settings by VRAM](https://furkangozukara.com/guides/kohya-flux-lora-training-settings-vram/)
11. [Qwen Image LoRA Training Locally](https://furkangozukara.com/guides/qwen-image-lora-training-local/)
12. [FaceFusion Install Guide for Windows & Cloud GPUs](https://furkangozukara.com/guides/facefusion-install-windows-cloud/)
13. [RunPod vs Massed Compute vs SimplePod for AI Compared](https://furkangozukara.com/guides/runpod-vs-massed-compute-vs-simplepod/)
14. [AI Requirements Installer for Windows & Ubuntu (Python, CUDA 13, cuDNN)](https://furkangozukara.com/guides/ai-requirements-installer-windows-ubuntu/)
15. [How to Fix CUDA and C++ Build Errors for Python AI Apps on Windows](https://furkangozukara.com/guides/fix-cuda-cpp-build-errors-python-ai-windows/)

### Newer guides with VRAM and speed tests

- [Best Local AI Image Model 2026: 6 Tested on Text, Edits and VRAM](https://furkangozukara.com/guides/best-local-ai-image-model/): Six open image models on 11 poster and photo-edit jobs: seconds, peaks, text errors, side-by-side outputs, a pick per GPU from 8 to 32 GB, free ComfyUI steps.
- [Best Local AI Video Model 2026: MiniMax H3 vs LTX-2.5 vs Wan 2.2](https://furkangozukara.com/guides/best-local-ai-video-model-minimax-h3-ltx-2-5-wan-2-2/): One photo, one prompt, three models on our RTX 5090: MiniMax H3, LTX-2.5 and Wan 2.2 times, VRAM and frames, picks by VRAM, free ComfyUI and SwarmUI setup.
- [CUDA Out of Memory in ComfyUI: Fixes by Error Text and Stage](https://furkangozukara.com/guides/fix-cuda-out-of-memory-comfyui-swarmui/): CUDA out of memory in ComfyUI or SwarmUI? Match the error and failing node to its fix, see why --lowvram stopped helping, and what lower VRAM cost in 3 tests.
- [MiniMax H3 ComfyUI Video Guide: Setup, VRAM and RTX 5090 Tests](https://furkangozukara.com/guides/minimax-h3-comfyui-swarmui-local-video-guide/): MiniMax H3 in ComfyUI or SwarmUI: files, VRAM by card, settings. RTX 5090, 5.2 s clip: 274.4 s stock 20 steps, 68.7 s 8-step preset, 46.9 s Tela Spark.
- [LTX-2.5 in ComfyUI: Setup, VRAM, Speed, Audio and Low-VRAM Runs](https://furkangozukara.com/guides/ltx-2-5-comfyui-local-video-guide/): LTX-2.5 in ComfyUI: files, setup, enhancer trap, audio to video. RTX 5090: 5 s 1280x704 clip in 40 to 56 s, 23 to 24 s with a new seed; low-VRAM runs.
- [FLUX 3 Klein ComfyUI and SwarmUI Setup: Files, VRAM, Speed](https://furkangozukara.com/guides/flux-3-klein-comfyui-swarmui-setup/): Run FLUX 3 Klein in ComfyUI or SwarmUI: the right files for 8 to 32 GB, first-test settings, photo edit and layout box steps, and measured GPU timings.
- [Ideogram 4.6 Dev: Local Setup, VRAM by GPU and Tested Speeds](https://furkangozukara.com/guides/ideogram-4-6-dev-local-setup-vram-speeds/): Run Ideogram 4.6 Dev locally: the right ComfyUI template, SwarmUI steps, what fits 8, 16 and 24 GB GPUs, and RTX 5090 timings with exact settings.
- [Qwen Image Edit 2511 in ComfyUI: Setup, FP8 vs Int8, Speed](https://furkangozukara.com/guides/qwen-image-edit-comfyui/): Qwen Image Edit 2511 in ComfyUI: setup per install type, fp8mixed vs int8 explained, repeatable seeds, RTX 5090 timings (turbo 6.3 s fp8, 4.3 s int8).
- [SwarmUI vs ComfyUI: Which to Use and How to Run Them Together](https://furkangozukara.com/guides/swarmui-vs-comfyui/): SwarmUI generates through ComfyUI: same images, a 2% speed gap in our RTX 5090 test. Decision table, setup per install, shared models, multi-GPU, LAN sharing.
- [Free GPU for ComfyUI on Kaggle (2026): Rules, Setup, Speeds](https://furkangozukara.com/guides/free-gpu-for-comfyui-kaggle/): Kaggle's free T4 x2 quota can run ComfyUI. Its December 2026 rules, notebook-only setup cells with no public link, our measured T4 speeds, and when to rent.

Topic pages: [Cloud GPU Guides: RunPod, Massed Compute, SimplePod, Kaggle](https://furkangozukara.com/topics/cloud-gpu/) · [PC Setup, CUDA and Troubleshooting](https://furkangozukara.com/topics/pc-setup/) · [LoRA and Fine-Tuning Training: Kohya, Musubi Tuner, OneTrainer, AI Toolkit](https://furkangozukara.com/topics/lora-training/)

---

## 5. Archived Technical Reports (Zenodo DOIs) & Slide Decks (Speaker Deck)

- **Zenodo Report #1 (Measured GPU Speeds):** [DOI `10.5281/zenodo.25260853`](https://doi.org/10.5281/zenodo.25260853)
- **Zenodo Report #2 (Hardware, VRAM & Cloud GPU Matrix):** [DOI `10.5281/zenodo.25266010`](https://doi.org/10.5281/zenodo.25266010)
- **Speaker Deck Series (`@furkangozukara`):**
  1. [Local AI GPU VRAM Tiers & Measured RTX 5090 Speeds (2026)](https://speakerdeck.com/furkangozukara/secourses-local-ai-gpu-vram-benchmarks-2026-slides)
  2. [Local AI Media Production 2026: 4K Video Upscaling & Offline Voice Cloning](https://speakerdeck.com/furkangozukara/secourses-local-video-upscaling-and-voice-cloning-2026-slides)
  3. [ComfyUI & SwarmUI 1-Click Local AI Setup 2026](https://speakerdeck.com/furkangozukara/secourses-comfyui-swarmui-1click-local-ai-setup-2026-slides)
  4. [Wan 2.2 Local AI Video Generation & Low-VRAM LoRA Training](https://speakerdeck.com/furkangozukara/secourses-wan22-video-and-low-vram-lora-training-2026-slides)
  5. [Cloud GPUs for AI 2026: RunPod vs Massed Compute vs SimplePod](https://speakerdeck.com/furkangozukara/secourses-cloud-gpu-comparison-runpod-massedcompute-simplepod-2026-slides)
  6. [Windows & Ubuntu AI Setup 2026: Python, CUDA 13, cuDNN & C++ Fixes](https://speakerdeck.com/furkangozukara/secourses-windows-ubuntu-cuda13-ai-environment-setup-2026-slides)

---

## Official Channels & Profiles

- **Official Hub & All Links:** [furkangozukara.com/links/](https://furkangozukara.com/links/)
- **YouTube (530+ full tutorials):** [youtube.com/@SECourses](https://www.youtube.com/@SECourses)
- **Patreon (1-Click Installers & Presets):** [patreon.com/SECourses](https://www.patreon.com/cw/SECourses)
- **Hugging Face:** [huggingface.co/MonsterMMORPG](https://huggingface.co/MonsterMMORPG)
- **Technical Blogs:** [secourses.hashnode.dev](https://secourses.hashnode.dev) · [dev.to/furkangozukara](https://dev.to/furkangozukara) · [medium.com/@furkangozukara](https://medium.com/@furkangozukara)
- **Product Launches:** [Product Hunt (`@furkangozukara`)](https://www.producthunt.com/@furkangozukara) · [Peerlist (`@furkangozukara`)](https://peerlist.io/furkangozukara)
