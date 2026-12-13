# GitHub preparation report

**Status:** prepared locally and uploaded only after the user explicitly approved staging, committing, and pushing. Codex did not create the GitHub repository.

## Final repository folder structure

```text
RicksClips-Documentary-Engine/
â”œâ”€â”€ .gitignore
â”œâ”€â”€ AGENTS.md
â”œâ”€â”€ GITHUB_PREPARATION_REPORT.md
â”œâ”€â”€ README.md
â”œâ”€â”€ START-HERE-CODEX.md
â”œâ”€â”€ requirements-kokoro.txt
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ KOKORO_SETUP.md
â”‚   â””â”€â”€ PORTABILITY_AND_LICENSING.md
â”œâ”€â”€ engine/
â”‚   â”œâ”€â”€ camera/ captions/ cast/ core/ probe/ remotion/ world/
â”œâ”€â”€ qa/
â”‚   â””â”€â”€ thresholds.json
â”œâ”€â”€ scripts/
â”‚   â”œâ”€â”€ lib/
â”‚   â”œâ”€â”€ sound/
â”‚   â”œâ”€â”€ check-tools.mjs
â”‚   â”œâ”€â”€ init-workspace.mjs
â”‚   â”œâ”€â”€ project.mjs
â”‚   â”œâ”€â”€ render.mjs
â”‚   â”œâ”€â”€ requirements.txt
â”‚   â”œâ”€â”€ requirements-speech.txt
â”‚   â””â”€â”€ audio, transcription and QA helpers
â””â”€â”€ skills/
    â””â”€â”€ ricksclips-engine/
        â”œâ”€â”€ SKILL.md
        â””â”€â”€ references/ (all source references and settings template)
```

## Important files included

- Current AGENTS.md and full `skills/ricksclips-engine/SKILL.md` with all reference documents. Their content was copied unchanged.
- Reusable `engine/` source, including Three.js world/cast/camera/captions, Remotion composition and story template.
- Reusable setup/render/audio/transcription/verification scripts, both pinned Python requirement files, `scripts/lib/pins.mjs`, and QA thresholds.
- Fresh-clone README, start-here notes, Kokoro setup notes, and dependency/licensing/portability notes.

Authoritative locations: `AGENTS.md`; `skills/ricksclips-engine/SKILL.md`; reusable engine source at `engine/`; setup/render scripts at `scripts/`.

## Exclusions

- All finished MP4s/MOVs, other rendered films, generated audio/captions, production art, stills/contact sheets, segments/parts, production-specific project folders, and smoke-test output.
- `UPLOAD_READY_PACKAGE` and the separate upload package.
- `.remotion` browser binaries, `.ricksclips-work` runtime/virtual environment, `.tts-kokoro` environment/models, Python caches, `node_modules`, logs, secrets, API credentials, and local settings.
- Existing production folders (including the rejected Hanoi proof of concept), project-local narration scripts/assets and experimental versions. These remain untouched in the original source tree and are not copied.
- Legacy `.claude-plugin` metadata and icon were excluded because their description advertises an older portrait/2K, user-provided-voice workflow that conflicts with the current Codex production policy. The plugin metadata was not needed by the Codex project.

`.gitignore` additionally blocks common video/audio/model files and render/cache folders if generated within a future clone. It does not delete or alter anything in the source workspace.

## Size and file count

Prepared files: **71** (includes this report; excludes Git metadata). Total size: **439167 bytes (0.42 MiB)**. Largest included file: **engine/cast/toon.js (28651 bytes)**. No included file exceeds 1 MiB. The original source tree was about 5.1 GB and included 77 MP4s; these and other generated/runtime data were excluded.

**Exact folder to push after your later approval:** `C:\Users\User\Documents\ChatGPT\RicksClips-Codex-ChatGPT542\RicksClips-Documentary-Engine`.

## Licensing and redistribution

- No project-level LICENSE or redistribution grant was present. The folder is prepared as a private repository. Decide the project license and verify code ownership before any public release; none was invented or added.
- Remotion is not standard OSI open-source software. Its current license allows qualifying individuals, organizations with up to three employees, nonprofits, and evaluation use for free; other organization types may need a paid company license. Check current terms for the actual user/entity before production. Official sources: [license/pricing](https://www.remotion.dev/docs/license/pricing), [license text](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md).
- Three.js uses MIT; `kokoro-onnx` upstream declares MIT; Kokoro base model card declares Apache-2.0. Voice-pack and exact model-asset notices are separate; verify upstream terms before redistribution. No models are included.
- The setup downloads Montserrat and Nunito under SIL OFL 1.1 and the setup script records associated license files alongside them outside the repo.
- The project does not vendor third-party source or binaries. Direct package versions are pinned in repository files; however, a complete resolved transitive lockfile/license report was not available. See `docs/PORTABILITY_AND_LICENSING.md`.

## Portability issues found

1. Several preserved SKILL references describe an earlier portrait-first, 2K flow and user-supplied voice. AGENTS.md says it supersedes conflicting defaults, but new users may still be confused. No skill content was changed; proposed cleanup should be reviewed separately.
2. The generic engine does not include a reusable Kokoro synthesis entry point. Installed package/model/voice evidence was found in the original machine, but that runtime and story-specific synthesis scripts were excluded. Fresh clones cannot synthesize narration end-to-end from repository scripts yet.
3. `small.en` is not the init script's automatic selection at 8 GB: it selects turbo for RAM >=6 GB. The setup instructions explicitly require changing the work-folder setting before the `speech` step.
4. Landscape output needs custom composition dimensions and scene recomposition. Existing project/render presets and `scripts/qa.py` are portrait oriented; generic QA does not validate 1920Ã—1080 landscape. A landscape-aware QA path remains a real gap.
5. No root npm manifest/lockfile exists. The init script creates a private runtime manifest and installs exact direct dependencies under the user work folder with a date filter; transitive dependency resolution is not fully locked. Python direct requirements are pinned, without a complete transitive lock.
6. `AGENTS.md` includes assumptions about the original 8 GB Intel laptop. The README instructs reassessment on another machine, but project-level policy should be generalized before treating all hardware as supported.
7. Kokoro setup artifacts and Remotion licensing require separate upstream/license review; no paid APIs are configured, but Remotion eligibility can affect whether a paid license applies to some organizations.

## Checks completed

- Confirmed source folder and inventoried 8,425 files totaling approximately 5.096 GB before curation.
- Confirmed source contains 77 MP4 files and no other common video extensions.
- Copied AGENTS.md and current SKILL.md/reference tree byte-for-byte and compared SHA-256: 2.
- Verified all reusable engine and script files are present in the curated tree; excluded pycache.
- Node syntax checks: 9/9 `.mjs` scripts passed `node --check`.
- Python parse checks: 12/12 `.py` scripts parsed via `compile()` without writing bytecode.
- Confirmed no media/model binary extensions, runtime folders, or secret-like files were copied.
- Initialized a local Git repository on `main` after approval; a read-only `git ls-remote` check succeeded and returned no remote HEAD, indicating the target repository was empty before upload.
- Checked manifest presence and script references; no root `package.json`/lockfile was found in the source.

## Checks requiring manual verification

- Full setup on a clean second Windows laptop, including Node/Python/FFmpeg version checks, npm/PyPI/model downloads, browser launch, Whisper self-test and disk/memory suitability.
- Kokoro speech generation in the target environment and licensing/terms for the voice pack.
- One full portrait render and one custom landscape render with audio/caption verification. No render was started for this packaging task.
- Landscape QA methodology; the checked-in QA is portrait-only.
- Remotion license eligibility for the actual person or organization, and selection of a project license if the repository is to become public or be shared outside the private owner-controlled account.

## Proposed follow-up changes (not applied)

1. Harmonize older skill references with AGENTS.md destination formats, `af_heart`, `small.en`, actual-duration timing, shot manifest, preview limits, and hardware-aware setup.
2. Add a generic approved Kokoro narration command/configuration and model/voice provenance checks.
3. Add a landscape-aware QA mode and document the custom-dimension path end to end.
4. Generalize laptop-specific AGENTS.md wording while retaining the one-worker and memory-aware safeguards.
5. Consider a complete dependency lock and dependency license/SBOM report.
