# RicksClips Documentary Engine v3.0.1

A local Remotion and Three.js production workflow for original animated documentaries. The reusable engine source, setup scripts, current project rules, and the RicksClips skill are preserved here. This repository does not contain finished productions, generated media, runtime dependencies, browser binaries, or speech models.

## Production baseline

`AGENTS.md` and `skills/ricksclips-engine/SKILL.md` are retained from the source project. Follow `AGENTS.md` first: it explicitly supersedes conflicting earlier defaults. Current approved targets are regular YouTube documentaries at **1920×1080, 16:9, 30 FPS** and Shorts/Reels at **1080×1920, 9:16, 30 FPS**. Narration baseline is local Kokoro `af_heart`; caption alignment uses Whisper `small.en`; render sequentially with one worker on low-memory systems. No paid APIs are part of the workflow.

The skill references still contain older portrait/2K and user-supplied-voice language. Those files are preserved unchanged as requested. The current AGENTS.md controls conflicts; see [the portability and licensing audit](docs/PORTABILITY_AND_LICENSING.md).

## Repository layout

- `AGENTS.md` — latest project-wide production policy.
- `skills/ricksclips-engine/` — current skill and all included references/templates.
- `engine/` — reusable Three.js scene systems, Remotion composition, and story template.
- `scripts/` — workspace initialization, rendering, project creation, audio, caption, sound, and QA utilities.
- `qa/thresholds.json` — existing automated QA thresholds.
- `requirements*.txt` — pinned Python dependencies for Whisper/audio and Kokoro runtime installation.
- `docs/` — portability/setup and licensing notes.

## Original videos and production folders

The original video samples and production folders are stored in Google Drive, separate from this engine repository. [Open the RicksClips video and project folder](https://drive.google.com/drive/folders/1MEyUSIvdAYRBhhfxzW1RCblX4SIXkoJE?usp=drive_link). Large media and completed projects are intentionally not copied into or tracked by GitHub.

## Prerequisites

On Windows, install or verify these yourself before running setup:

- Node.js 22+ with npm.
- Python 3.12+ and the Python launcher (`py`).
- FFmpeg and FFprobe 6+ available on `PATH`.
- Git.
- Internet access for the explicitly approved setup downloads (npm/PyPI, Google Fonts, Remotion's browser, and Whisper model hosting).
- Several GB of free disk space for local tools and speech models; additional space is required while rendering. Integrated graphics can render slowly; capability is machine-dependent.

Do not assume the settings from the original 8 GB laptop fit another machine. Inspect available RAM, free disk, GPU/browser compatibility and the output target. Keep one render worker and sequential parts for low-memory hardware. The current workspace initializer auto-selects Whisper turbo at 6 GB+; for the approved `small.en` baseline, set it explicitly before the `speech` setup step as shown below.

## Clone and initialize on Windows

Replace `<PRIVATE_REPO_URL>` with the private repository URL only after the owner has created it and approved pushing this prepared folder.

```powershell
git clone <PRIVATE_REPO_URL> C:\RicksClips-Documentary-Engine
Set-Location C:\RicksClips-Documentary-Engine
node --version
py -3.12 --version
ffmpeg -version
git --version
node .\scripts\check-tools.mjs
```

Review the dependency report first. The initializer downloads software and models, so run it only after explicitly approving those downloads. It places machine-specific files under `%USERPROFILE%\RicksClips\.engine`, outside the repository.

```powershell
$env:RICKSCLIPS_WORK = Join-Path $env:USERPROFILE 'RicksClips'
node .\scripts\init-workspace.mjs folders
```

Set the agreed output quality and Whisper model before downloading the speech model. The current project baseline uses `small.en`; on another machine, reassess memory before proceeding.

```powershell
$settingsPath = Join-Path $env:RICKSCLIPS_WORK 'settings.json'
$env:RC_SETTINGS_PATH = $settingsPath
py -3.12 -c "import json,os; p=os.environ['RC_SETTINGS_PATH']; d=json.load(open(p,encoding='utf-8')); d['quality']='1080p'; d['whisper_model']='small.en'; open(p,'w',encoding='utf-8').write(json.dumps(d,indent=2)+'\n')"
Remove-Item Env:RC_SETTINGS_PATH

node .\scripts\init-workspace.mjs npm
node .\scripts\init-workspace.mjs venv --python 'py -3.12'
node .\scripts\init-workspace.mjs fonts
node .\scripts\init-workspace.mjs browser
node .\scripts\init-workspace.mjs speech
node .\scripts\check-tools.mjs --gpu
```

The setup guide under the skill has platform-specific guidance. Review it together with AGENTS.md before installation. Remotion's license is not a conventional open-source license; check current eligibility and terms for the person or organization using it (see audit).

## Kokoro narration

The reusable engine repository does not currently include a generic narration-generation command. The source workspace used `kokoro-onnx==0.6.1`, CPU inference, Kokoro model `kokoro-v1.0.int8.onnx`, voice pack `voices-v1.0.bin`, `af_heart`, speed `1.0`, and two inference threads. The package and model binaries are intentionally excluded. See [Kokoro setup](docs/KOKORO_SETUP.md) for an optional separate virtual environment, official upstream download URLs, and checksums. Voice assets have separate terms; do not redistribute them without checking their applicable license. A cloned repository therefore does not yet provide turnkey script-to-audio synthesis.

## Whisper captions

`small.en` is selected in `%RICKSCLIPS_WORK%\settings.json`; `scripts/init-workspace.mjs speech` downloads the configured model and performs a local self-test. `scripts/transcribe.mjs` and `scripts/whisper_words.py` use that local Faster-Whisper environment for word timing. Model files stay outside Git. The setup step uses internet access to download weights; caption inference runs locally.

## Create a documentary

1. Open this folder in Codex so it can read `AGENTS.md` and the skill.
2. Confirm the destination format, topic and factual sources. Follow the script approval and visual-event manifest rules in AGENTS.md.
3. Measure approved Kokoro narration before final scene timing. **The generic engine currently lacks a production-neutral Kokoro synthesizer**, so a user-provided/local synthesis script is still needed for this step.
4. Create a project folder outside the engine source, then use existing scripts and `engine/remotion/src/story.template.js` to build scenes. Preserve the existing engine core and keep each production in its own output folder.
5. For 9:16, the existing `1080p` and `2k` project presets are portrait-oriented. For regular 16:9, set composition `W=1920`, `H=1080`, recompose the camera, subject, background and captions, and verify that later commands do not reset those dimensions. The 720p fallback requires user approval per AGENTS.md.
6. Build the shot plan and event manifest with actual narration intervals and implementation status. Generate one preview/contact sheet and review it before full rendering.
7. Render parts sequentially with one worker, assemble with FFmpeg, and run the available QA. Inspect final video, audio sync, captions, black/missing frames and narrative continuity.

The commands and APIs are documented under `skills/ricksclips-engine/references/`. Avoid invoking a command until its target paths and dimensions are verified. Do not render into this repository root.

## Output formats

- Regular YouTube: 1920×1080, 16:9, 30 FPS.
- YouTube Shorts / Facebook Reels: 1080×1920, 9:16, 30 FPS.

**Known limit:** `scripts/project.mjs` and `scripts/render.mjs` expose portrait-only quality presets, and `scripts/qa.py` / `qa/thresholds.json` assert portrait dimensions and caption positions. Landscape is possible through custom composition dimensions per AGENTS.md, but the existing generic QA is not currently landscape-ready. Use a landscape-aware review and do not describe portrait QA as validation for landscape output.

## Final verification

The existing checker can be run against a completed output only after checking its arguments and format assumptions:

```powershell
node .\scripts\check-tools.mjs --gpu
py -3.12 .\scripts\qa.py --help
```

The engine also has story/project checks in `engine/core/checks.js`. The Python QA is portrait-specific. For landscape exports, verify dimensions, audio/video decoding and sync with the available local media tools and manually inspect captions/composition at the actual dimensions.

## Common issues

- **`node`/`ffmpeg` not found:** install the supported system tool with user approval and open a fresh terminal so PATH updates apply.
- **Speech setup selects turbo unexpectedly:** set `whisper_model` to `small.en` in the work-folder `settings.json` before running the `speech` step.
- **Browser or GPU check fails:** inspect the JSON diagnostics; use the existing browser/software-render fallback where supported and expect slower renders. Do not add browser binaries to Git.
- **Landscape render remains portrait:** check `project/src/project.json` `W` and `H` after every create/quality command; preset labels alone do not prove output dimensions.
- **Landscape QA rejects output:** the checked-in generic QA is portrait-specific; this is a known limitation, not evidence of a bad landscape file.
- **Kokoro import/model error:** use the separate Python environment and exact model/voice paths described in `docs/KOKORO_SETUP.md`; the core setup script does not install Kokoro.
- **Memory pressure:** use one worker, sequential shorter parts, close other heavy workloads and retain successful segments. Do not silently change resolution.

## Project status

This is a curated private-repository preparation, not a verified clean-machine installation. No repository was created, no files were staged or committed, and nothing was pushed. See `GITHUB_PREPARATION_REPORT.md` for audited inclusions, exclusions, limitations, file count and size.
