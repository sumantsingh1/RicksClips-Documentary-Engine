# Portability and licensing notes

Audit date: 2026-12-13. This is an engineering inventory, not legal advice.

## Current policy files and conflicts

`AGENTS.md` and the full `skills/ricksclips-engine/` tree were copied byte-for-byte from the supplied project. AGENTS.md explicitly says it supersedes earlier conflicting defaults. Several unmodified skill references and the original root README nevertheless describe a legacy portrait-first 2K short, user-supplied narration workflow. The prepared README reflects AGENTS.md and records this discrepancy; the production skill was not edited.

## Portability

- Node scripts choose `%USERPROFILE%\RicksClips` by default, with `RICKSCLIPS_WORK` or `--work` overrides. This is not hard-coded to the original user path.
- System requirements documented in setup are Node 22+, Python 3.12+, FFmpeg/FFprobe 6+. The initializer downloads pinned Remotion/React/Three/postprocessing versions, Python requirements, fonts, browser and Whisper assets into a per-user work folder.
- `scripts/init-workspace.mjs` chooses Whisper turbo at RAM >=6 GB. That does not match the production baseline `small.en` on the current 8 GB laptop; set `settings.json` before the speech step. Do not assume another machine has the same RAM or GPU.
- Kokoro package/model/voice files are not managed by the shared setup script. Only `requirements-kokoro.txt` and download notes are provided. No generic, production-neutral Kokoro narration script exists in the reusable engine directory.
- Project and renderer presets are portrait dimensions. Landscape needs manual `W=1920,H=1080` project configuration and scene recomposition. Generic `scripts/qa.py` and `qa/thresholds.json` are portrait-specific; this workflow does not currently have a generic automated landscape QA path.
- There is no root `package.json` or `package-lock.json`: the initializer creates an ephemeral `.engine/package.json` and installs pinned direct npm dependencies with a date cutoff. There is no committed npm lockfile. Python direct requirements are version-pinned, but no complete transitive lockfile exists. Fresh install repeatability is therefore not exact.
- No clean-machine setup or full video render was run. The current workspace's installed environment was not copied.

## Third-party dependencies and licenses

No third-party dependency source, model, browser, font binary, production media or generated asset is redistributed in this repository. Setup downloads dependencies separately. Preserve upstream notices if any component is later vendored or redistributed.

- **Remotion 4.0.538** is governed by Remotion's own license, not a standard OSI open-source license. Current official terms describe a free license for individuals, qualifying organizations of up to three employees, nonprofits and evaluation; other organizations may require a paid company license. Check current terms before commercial/organizational use. This is a material compliance and possible cost issue, though an individual creator may qualify for free use: https://www.remotion.dev/docs/license/pricing and https://github.com/remotion-dev/remotion/blob/main/LICENSE.md
- **Three.js 0.186.1** uses MIT: https://threejs.org/license/.
- **Kokoro ONNX wrapper 0.6.1** upstream declares MIT: https://github.com/thewh1teagle/kokoro-onnx/blob/main/LICENSE.
- **Kokoro base model** model card declares Apache-2.0: https://huggingface.co/hexgrad/Kokoro-82M. The model and voice-pack artifacts are not included; check the exact release/model-card and voice asset terms before redistribution.
- **Whisper model** and Faster-Whisper are separately downloaded; Faster-Whisper is MIT (https://github.com/SYSTRAN/faster-whisper). Verify the exact model repository's license when selecting a different model.
- Setup downloads Montserrat and Nunito from a pinned Google Fonts commit and records the SIL Open Font License 1.1 in `scripts/lib/pins.mjs`; the setup writes the OFL text alongside the fonts in the external runtime directory.
- Python and JavaScript dependency lists are pinned in `scripts/requirements*.txt` and `scripts/lib/pins.mjs`. Transitive packages are downloaded, not vendored. A full transitive license notice bundle has not been generated for the exact resolved dependency tree.

## Project ownership and redistribution

No `LICENSE` file or copyright/redistribution grant for this RicksClips project was found. Keeping the repository private is appropriate for this preparation. Before making it public or accepting outside redistribution, the owner should decide a project license and confirm ownership/permission for all source code. Do not describe this repository as open source until that decision is made. Remotion's own source/license terms remain separate.
