# Start here — RicksClips Documentary Engine

1. Open this repository folder in Codex.
2. Ask Codex to read `AGENTS.md` and `skills/ricksclips-engine/SKILL.md`.
3. Before installing anything, inspect the target laptop's Node.js, Python, FFmpeg/FFprobe, memory, free disk, and browser/GPU capability. Show missing dependencies and wait for your approval before installation or model downloads.
4. Follow `README.md` and the skill setup references. Set `small.en` before the Whisper speech setup step when using the approved baseline.
5. For a new documentary, follow the current AGENTS.md approval, narration, shot-manifest, preview, sequential render and verification workflow. Do not assume a default aspect ratio beyond the approved regular-documentary/Shorts profiles.

Known portability gaps: the skill reference pages contain older portrait/2K and user-supplied-voice instructions; current AGENTS.md governs those conflicts. The generic engine does not include a reusable Kokoro narration generator, and its generic QA is portrait-only. Review `GITHUB_PREPARATION_REPORT.md` before treating this clone as a clean-machine production setup.
