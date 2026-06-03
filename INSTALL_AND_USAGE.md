# Qwen-semble — Installation & Usage Guide

Complete reference from first clone to power-user narration workflows.

---

## Table of Contents

- [What You Can Do](#what-you-can-do)
- [Installation](#installation)
  - [Method A — Automated (Recommended)](#method-a--automated-recommended)
  - [Method B — Manual (venv or conda)](#method-b--manual-venv-or-conda)
- [Running the Application](#running-the-application)
- [First Launch & Setup](#first-launch--setup)
- [Workflows](#workflows)
  - [Voice Cloning](#voice-cloning)
  - [Voice Design](#voice-design)
  - [Multi-Voice Narration](#multi-voice-narration)
  - [Voice Library Management](#voice-library-management)
- [Configuration & Settings](#configuration--settings)
- [Output Files](#output-files)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Troubleshooting](#troubleshooting)

---

## What You Can Do

- **Clone any voice** from a 3–60 second audio sample in WAV, MP3, FLAC, OGG, or M4A format
- **Design custom voices** from a plain English description ("warm elderly woman, slightly gravelly, low tempo")
- **Generate multi-voice narrations** with four parsing modes: Single, Paragraphs, Manual, and Annotated
- **Control delivery per-segment** using `[style:]`, `[emotion:]`, or `[instruct:]` tags inline in your script
- **Save and reuse voices** in a persistent library that feeds directly into the narration tab
- **Run entirely offline** once models are downloaded — nothing leaves your machine

---

## Installation

### System Requirements

| | Minimum (CPU) | Recommended (GPU) |
|---|---|---|
| **Python** | 3.12+ | 3.12+ |
| **RAM** | 8 GB | 16 GB+ |
| **Disk** | 10 GB | 15 GB |
| **GPU** | — | NVIDIA with 8 GB+ VRAM |
| **CUDA** | — | 12.1+ |
| **OS** | Windows (tested), Linux, macOS | Windows (tested) |

---

### Method A — Automated (Recommended)

**Step 1:** Clone the repository

```bash
git clone https://github.com/AdamMoses-GitHub/Qwen-semble.git
cd Qwen-semble
```

**Step 2:** Run the appropriate installer

```bash
# NVIDIA GPU users:
install-gpu.bat

# CPU-only users:
install-cpu.bat
```

The GPU installer handles:
- PyTorch with CUDA 12.1 support
- All application dependencies
- Flash Attention (optional — may skip if MSVC compiler is absent, app still works)

**Step 3:** Verify the installation

```bash
.conda\python.exe -c "import torch, customtkinter, qwen_tts, transformers; print('All packages OK'); print(f'CUDA: {torch.cuda.is_available()}')"
```

---

### Method B — Manual (venv or conda)

**Step 1:** Clone and enter the repo

```bash
git clone https://github.com/AdamMoses-GitHub/Qwen-semble.git
cd Qwen-semble
```

**Step 2:** Create a virtual environment

```bash
# venv
python -m venv venv
venv\Scripts\activate         # Windows
source venv/bin/activate      # Linux / macOS

# OR conda
conda create -n qwen-tts python=3.12 -y
conda activate qwen-tts
```

**Step 3:** Install dependencies

For **GPU** users — install PyTorch with CUDA first:

```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
pip install -r requirements-gpu.txt

# Optional — Flash Attention (speeds up GPU inference ~20-30%):
pip install flash-attn --no-build-isolation
```

> ⚠️ Flash Attention compilation requires **Visual Studio Build Tools** with the "Desktop development with C++" workload. If compilation fails, the app still runs without it.

For **CPU** users:

```bash
pip install -r requirements-cpu.txt
```

---

## Running the Application

```bash
# Windows shortcut:
run.bat

# Or directly:
python src/main.py

# Force CPU mode (useful for debugging VRAM issues):
# Set environment variable CUDA_VISIBLE_DEVICES=-1 before launching
```

---

## First Launch & Setup

On first launch, a workspace setup dialog appears asking where to store output files (voices, narrations, logs). Pick any folder with enough disk space (~5 GB is comfortable).

After that:

1. **Models download automatically** (~7 GB for the 1.7B model) from HuggingFace  
   This takes 10–30 minutes and only happens once. Models are cached in `~/.cache/huggingface/hub/`.

2. **TTS Engine initializes** — loads the CustomVoice model into GPU or CPU memory (30–120 seconds)

3. **Main window opens** with all tabs active

> If models fail to download, go to the **Settings** tab and add a free HuggingFace token from https://huggingface.co/settings/tokens

---

## Workflows

### Voice Cloning

**Scenario:** You have a recording of a friend's voice and want to generate new speech in that voice.

**Workflow:**

1. Open the **Voice Creation** tab — mode selector defaults to **Clone**
2. Click **Browse...** and select a reference audio file (3–60 seconds, single speaker, minimal background noise)
3. In the **Reference Transcript** field, type exactly what is said in that audio  
   — OR — check **X-Vector Only Mode** to skip the transcript (lower quality, faster)
4. Type the text you want generated into the **Generation Text** field
5. Select a target **Language** (or leave on Auto)
6. Click **Generate Speech** and wait (5–90 seconds depending on device and model)
7. Click **▶ Play Result** to review
8. Click **Save to Voice Library** to reuse this voice in narrations

**Example use case:**  
You have a 20-second clip of a historical recording. You enter the transcript of that clip, then generate "Welcome to tonight's documentary" — the output sounds like that person said your custom text.

**Generation time reference:**

| Device | Model | ~50 words |
|--------|-------|-----------|
| GPU | 1.7B | 5–15 s |
| GPU | 0.6B | 2–8 s |
| CPU | 1.7B | 30–90 s |
| CPU | 0.6B | 15–45 s |

---

### Voice Design

**Scenario:** You need a voice for a fictional character — something that doesn't exist in any recording.

**Workflow:**

1. Open the **Voice Creation** tab → switch mode to **Design**
2. Write a description in the text box:
   ```
   Middle-aged male, authoritative news anchor tone, deep and confident, slightly fast-paced
   ```
3. Enter test text (50–200 words recommended)
4. Click **Generate Voice** and listen
5. Iterate: adjust the description and regenerate until satisfied  
   - Too monotone? Add "expressive" or "dynamic"  
   - Wrong pitch? Specify "alto", "tenor", or "bass"  
   - Too robotic? Add "warm" or "conversational"
6. Click **Save to Library** with a name (e.g., "NewsAnchor_Male") and optional tags

**Example use case:**  
You're producing an audiobook with a narrator character. You describe "warm, slightly weary female narrator, mid-40s, storytelling cadence" and iterate until it matches the book's tone, then save it for all narration chapters.

> **Tip:** Click **Load Example Prompt** for a randomly generated description to use as a starting point.

---

### Multi-Voice Narration

**Scenario:** You want to turn a full script into audio with different voices for different speakers.

The narration tab has four modes. Choose based on your script format:

| Mode | Best for | Script format |
|------|----------|---------------|
| **Single** | Audiobooks, articles, one narrator | Plain text |
| **Paragraphs** | Long monologues, re-generate per-paragraph | Blank-line separated paragraphs |
| **Manual** | Full sentence-level voice control | Plain text + UI assignment |
| **Annotated** | Dialogue, plays, interviews | `[Speaker]` tags in script |

#### Mode: Single Voice

1. Paste your text into the transcript area
2. Select **single** mode
3. Choose a voice from the dropdown (preset or `[Library]` voice)
4. Click **Parse Transcript** → then **Generate Narration**
5. Output saved to your workspace under `narrations/`

#### Mode: Paragraphs

Works like Single but splits on blank lines — each paragraph becomes an independently re-generatable segment.

```
It was a cold morning in November when the call finally came.

She had been waiting three years for this. Three years of silence.

She pressed the green button and brought the phone to her ear.
```

#### Mode: Manual

1. Paste plain text → select **manual** mode → **Parse Transcript**
2. The right panel shows each sentence as a separate card
3. Use the dropdown on each card to assign a voice
4. Click **Generate Narration**

Useful when annotating the script itself would be too cumbersome.

#### Mode: Annotated

Write speaker names directly in your script using any of these equivalent formats:

```
[Speaker: Alice] Good morning. Did you sleep well?
[Bob] Not really. I kept thinking about what you said.
(Alice) Well, you probably should have.
Bob: I know. I know.
```

Multi-line dialogue works too — continuation lines attach to the current speaker until the next annotation:

```
Alice: It started simply enough —
a missed call, an unanswered letter,
a door left ajar.

Bob: And yet here we are.
```

**Workflow:**

1. Paste annotated transcript → select **annotated** mode → **Parse Transcript**
2. The app auto-detects speakers and maps names to voices (preset names like `Ryan`, `Vivian` map automatically; library voice names must match exactly)
3. Use the **Speaker Assignment** panel to remap any unrecognised names
4. Click **Generate Narration**

**Built-in preset voices for direct name use in scripts:**

| Name | Voice character | Language |
|------|-----------------|----------|
| Ryan | Dynamic male, rhythmic | English |
| Aiden | Sunny American male | English |
| Vivian | Bright young female | Chinese |
| Serena | Warm gentle female | Chinese |
| Dylan | Youthful Beijing male | Chinese (Beijing) |
| Eric | Lively Sichuan male | Chinese (Sichuan) |
| Uncle_Fu | Seasoned older male | Chinese |
| Ono_Anna | Playful female, light | Japanese |
| Sohee | Warm female, emotional | Korean |

#### Style & Emotion Tags

Any narration segment (in any mode) can carry a delivery instruction by placing a tag at the very start of the paragraph or segment:

```
[style: cold and detached]
There were no survivors.

[emotion: laughing, barely holding it together]
I told him not to open the box. I told him!

[instruct: trembling, on the verge of tears]
I just wanted to say goodbye properly.
```

All three keywords (`style`, `emotion`, `instruct`) are equivalent. The tag is stripped before synthesis — the model never reads it aloud.

In **Annotated** mode, place the tag after the speaker annotation on the same line:

```
[Speaker: Alice] [style: warm and teasing] You're late. Again.
[Speaker: Bob] [emotion: sheepish] The bus was...
```

For the full syntax reference, see [SCRIPT_GUIDE.md](SCRIPT_GUIDE.md).

---

### Voice Library Management

Saved voices appear under **`[Library]`** in all voice dropdowns.

**Saving a voice:**
- After generation in Voice Creation tab → click **Save to Voice Library**
- Enter a name (e.g., `Alice_Narrator`) and optional tags
- The voice prompt, reference audio, and metadata are stored in your workspace

**Managing voices:**
- Go to the **Saved Voices** tab to browse, play samples, load back into Voice Creation, or delete
- Click **Refresh Library** after external file changes

**Voice files in your workspace:**

```
<workspace>/
├── cloned_voices/
│   ├── cloned_001.wav          # reference audio
│   └── cloned_001_prompt.pkl   # speaker embedding
├── designed_voices/
│   └── designed_001.wav        # sample audio
└── config/
    └── voice_library.json      # names, tags, paths
```

---

## Configuration & Settings

Access the **Settings** tab from the main window.

| Setting | Options | Notes |
|---------|---------|-------|
| **Device** | `cuda:0`, `cpu` | Reload models after changing |
| **Model Size** | `1.7B`, `0.6B` | 1.7B = best quality; 0.6B = 2× faster |
| **Flash Attention** | Enable / Disable | GPU only; saves 20–30% VRAM; requires prior install |
| **max_new_tokens** | 1024–4096 | Controls max output length; 2048 is fine for most text |
| **Temperature** | 0.1–1.5 | Lower = more consistent; Higher = more expressive |
| **Top P** | 0.5–1.0 | Nucleus sampling; 0.9 default |
| **Seed** | Integer or blank | Blank = random; set a seed for reproducible output |
| **HuggingFace Token** | Token string | Only needed for first download or gated models |

After changing Device or Model Size, click **Reload Models** for the change to take effect.

---

## Output Files

All outputs go to the workspace directory you configured on first launch.

```
<workspace>/
├── cloned_voices/          # Saved cloned voice files
├── designed_voices/        # Saved designed voice samples
├── narrations/
│   └── narration_YYYYMMDD_HHMMSS/
│       └── narration_full.wav
├── temp/                   # Auto-cleaned temporary files
└── logs/
    └── app.log
```

Application logs are written to `output/logs/app.log` in the project folder as well.

---

## Project Structure

```
Qwen-semble/
├── src/
│   ├── main.py                         # Entry point, workspace init
│   ├── core/
│   │   ├── tts_engine.py               # Qwen3-TTS model wrapper (load, generate)
│   │   ├── voice_library.py            # Save/load voice library (JSON + pickle)
│   │   ├── transcript_parser.py        # Parse scripts into segments (4 modes)
│   │   └── audio_utils.py              # Load, save, merge, playback audio
│   ├── gui/
│   │   ├── app.py                      # Main window, tab container
│   │   ├── tab_voice_creation.py       # Unified Clone + Design tab
│   │   ├── tab_narration.py            # Multi-voice narration tab
│   │   ├── tab_saved_voices.py         # Voice library browser tab
│   │   ├── tab_settings.py             # Settings tab
│   │   ├── components.py               # Shared widgets (AudioPlayer, FilePicker, etc.)
│   │   ├── voice_browser.py            # Voice selection widget
│   │   ├── speaker_assignment.py       # Annotated mode speaker → voice mapping
│   │   ├── model_selection_dialog.py   # Model picker dialog
│   │   └── workspace_setup_dialog.py   # First-run workspace configuration
│   └── utils/
│       ├── config.py                   # App config (JSON), defaults, persistence
│       ├── workspace_manager.py        # Workspace paths and validation
│       ├── error_handler.py            # Logging, exception types, UI dialogs
│       ├── threading_helpers.py        # Background workers, cancellable tasks
│       ├── hf_token_manager.py         # HuggingFace token storage
│       ├── theme.py                    # Color theme helpers
│       └── voice_description_generator.py  # Random voice description generator
├── install-gpu.bat                     # Automated GPU setup
├── install-cpu.bat                     # Automated CPU setup
├── run.bat                             # Launch shortcut
├── requirements-gpu.txt
├── requirements-cpu.txt
├── SCRIPT_GUIDE.md                     # Script syntax and tag reference
└── working_dir.conf                    # Workspace path (written on first launch)
```

---

## Requirements

### GPU Version

```
torch >= 2.0.0+cu121    (install via --index-url https://download.pytorch.org/whl/cu121)
customtkinter >= 5.2.0
pillow >= 10.0.0
qwen-tts >= 1.0.0
transformers >= 4.30.0
accelerate >= 0.20.0
soundfile >= 0.12.0
sounddevice >= 0.4.6
numpy >= 1.24.0, < 2.0.0
huggingface-hub >= 0.20.0
flash-attn                (optional — improves VRAM usage ~20-30%)
```

### CPU Version

Same as above but use the standard `torch >= 2.0.0` from PyPI (no CUDA index URL needed, no flash-attn).

---

## Troubleshooting

**App won't start / import error**  
Run the test task or: `.conda\python.exe -c "import torch, customtkinter, qwen_tts, transformers; print('OK')"`  
If an import fails, re-run the installer for your platform.

**Models fail to download**  
Add a HuggingFace token in the Settings tab. Free tokens at https://huggingface.co/settings/tokens

**CUDA Available: False**  
- Verify CUDA 12.1+ is installed: `nvidia-smi`
- Reinstall PyTorch: `pip install torch --index-url https://download.pytorch.org/whl/cu121`
- Check the GPU is not disabled in BIOS

**CUDA Out of Memory**  
- Switch to the **0.6B** model in Settings
- Disable **Flash Attention** if enabled
- Switch to **CPU** mode as a fallback

**Audio doesn't play**  
- Check your default audio output device in Windows Sound settings
- Try saving the file and playing it in a separate player

**Workspace validation failed on launch**  
- The workspace directory was moved or deleted
- Delete `working_dir.conf` in the project root and relaunch — it will prompt for a new workspace

**Flash Attention install fails**  
This is expected on machines without Visual Studio Build Tools. The app works fine without it.
