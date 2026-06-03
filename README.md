# Qwen-semble - TTS Voice Studio

*Because manually recording audiobooks is like writing code in assembly – technically possible, but why would you?*

![Version](https://img.shields.io/badge/version-1.0.2-blue)
![Language](https://img.shields.io/badge/python-3.12+-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

![App Screenshot](screenshot.jpg)

A powerful desktop application for **voice cloning**, **voice design**, and **multi-voice narration** powered by Alibaba's Qwen3-TTS models. Clone any voice from a short audio sample, create custom voices from text descriptions, or generate professional narrations with multiple distinct voices — all running locally on your own machine.

**🔗 Repository**: https://github.com/AdamMoses-GitHub/Qwen-semble

---

## About

### The Problem
Recording narrations, audiobooks, or multi-voice content is time-consuming and expensive. You need voice actors, recording equipment, studios, and hours of post-production. Consistency across recording sessions is nearly impossible.

### The Solution
Qwen-semble lets you clone any voice from a 3-60 second sample, design custom voices from text descriptions, and generate professional multi-voice narrations – all on your local machine with state-of-the-art AI models.

---

## What It Does

### The Main Features

- 🎙️ **Voice Cloning** — Clone any voice from a 3–60 second audio sample (WAV, MP3, FLAC, OGG, M4A)
- 🎨 **Voice Design** — Create custom voices from natural language descriptions like "warm elderly woman, slightly gravelly"
- 📖 **Multi-Voice Narration** — Four parsing modes: Single, Paragraphs, Manual, and Annotated (tag-based) for full speaker control
- 🎭 **Style & Emotion Tags** — Override delivery per-segment with `[style:]`, `[emotion:]`, or `[instruct:]` tags in your script
- 💾 **Voice Library** — Save and reuse any cloned or designed voice across narration sessions
- ⚙️ **Flexible Configuration** — CPU or GPU mode, 0.6B or 1.7B model, temperature, top-p, and seed controls

### The Nerdy Stuff

- 🚀 **GPU Acceleration** — CUDA 12.1 support with optional FlashAttention 2 for 20–30% memory savings
- 🎯 **X-Vector Mode** — Voice cloning without a transcript; extracts speaker embedding directly from audio
- 🌍 **11 Languages** — Chinese, English, Japanese, Korean, German, French, Russian, Portuguese, Spanish, Italian, Auto-detect
- 💻 **100% Local** — All inference on your machine, nothing sent to the cloud
- 🏛️ **Workspace Management** — Configurable output directory for voices, narrations, and logs

---

## Quick Start

### TL;DR Installation

```bash
# Clone the repo
git clone https://github.com/AdamMoses-GitHub/Qwen-semble.git
cd Qwen-semble

# GPU users (Windows):
install-gpu.bat

# CPU users (Windows):
install-cpu.bat

# Run it
python src/main.py
```

**📖 Full Installation & Usage Guide**: See [INSTALL_AND_USAGE.md](INSTALL_AND_USAGE.md)

**First launch downloads ~7GB of AI models** (one-time, takes 10–30 min depending on internet speed)

---

## Tech Stack

| Component | Purpose | Why This One |
|-----------|---------|--------------|
| **Qwen3-TTS** | Voice synthesis engine | State-of-the-art quality, multilingual, fully local |
| **PyTorch** | Deep learning framework | Industry standard, CUDA support, model compatibility |
| **CustomTkinter** | GUI framework | Modern themed UI, cross-platform, pure Python |
| **Transformers** | Model loading & inference | HuggingFace ecosystem, handles all model variants |
| **SoundFile / SoundDevice** | Audio I/O | Format support, low-latency inline playback |
| **HuggingFace Hub** | Model downloading & caching | Automatic versioning, token auth for gated models |

---

## System Requirements

**Minimum (CPU Mode)**:
- Python 3.12+
- 8GB RAM
- 10GB disk space
- Any modern CPU

**Recommended (GPU Mode)**:
- Python 3.12+
- 16GB RAM
- NVIDIA GPU with 8GB+ VRAM
- CUDA 12.1+
- 15GB disk space

**Supported OS**: Windows (tested), Linux, macOS

---

## Usage

For complete installation, usage instructions, workflows, and best practices, see **[INSTALL_AND_USAGE.md](INSTALL_AND_USAGE.md)**.  
For script formatting syntax and style tag reference, see **[SCRIPT_GUIDE.md](SCRIPT_GUIDE.md)**.

### Quick Examples

**Clone a voice:**
1. Voice Creation tab → Set mode to **Clone** → Select reference audio (3–60 sec)
2. Enter transcript of what was said (or enable X-Vector mode to skip this)
3. Type new text → Generate

**Design a voice:**
1. Voice Creation tab → Set mode to **Design** → Describe the voice: "Young male, confident, slightly deep"
2. Enter test text → Generate Voice → Save to Library

**Multi-voice narration:**
1. Narration tab → Paste transcript with `[Speaker]` tags
2. Select **Annotated** mode → Parse → Generate Narration

---

## Documentation

- **[INSTALL_AND_USAGE.md](INSTALL_AND_USAGE.md)** - Full installation guide, workflows, and best practices
- **[SCRIPT_GUIDE.md](SCRIPT_GUIDE.md)** - Script formatting, narration modes, and style/emotion tag reference
- **[LICENSE](LICENSE)** - MIT License

---

## Contributing

Contributions welcome! Areas where you can help:

- 📄 Add DOCX/PDF transcript support
- 💾 Voice profile export/import
- 🎵 MP3 export support
- 🎤 Whisper integration for auto-transcription
- ⚡ Batch processing for multiple files
- 🔊 Real-time streaming generation
- 🐧 Linux/macOS testing and install scripts

---

## License

MIT License - See [LICENSE](LICENSE) for details.

Copyright © 2026 Adam Moses

---

## Acknowledgments

- **[Qwen Team](https://github.com/QwenLM/Qwen3-TTS)** at Alibaba Cloud for the incredible Qwen3-TTS models
- **[CustomTkinter](https://github.com/TomSchimansky/CustomTkinter)** for the modern GUI framework
- **[HuggingFace](https://huggingface.co/)** for model hosting and transformers library

---

## Support

**Need help?**
- 📖 Read [INSTALL_AND_USAGE.md](INSTALL_AND_USAGE.md) for tutorials
- 🐛 [Open an issue](https://github.com/AdamMoses-GitHub/Qwen-semble/issues)
- 💬 Check existing issues for solutions

---

<sub>Keywords: voice cloning, text-to-speech, TTS, voice synthesis, voice design, multi-voice narration, audiobook generation, Qwen3-TTS, speech generation, voice AI, local TTS, CUDA acceleration, Python TTS, voice library, speaker cloning, custom voice, narration generator, audio synthesis, deep learning voice, AI voice studio</sub>

