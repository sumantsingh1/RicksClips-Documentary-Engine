# Codex instructions for the existing RicksClips Engine v3.0.1

## Standing production policy — user decision, 2026-11-15

This policy governs all new stories and supersedes conflicting startup, experimental, voice-input, aspect-ratio, resolution, render-retry and delivery defaults below or in the skill. The initial setup and smoke-test work is complete; do not repeat it as a new production task.

### Approved baseline and preservation

- The earlier `hanoi-rat-tails-production` documentary is the approved production baseline. Use its original production style, adapted to each new story.
- `hanoi-bounty-cinematic-poc` is a rejected visual experiment. Preserve it separately; do not merge its scene, extra effects or illustrated-card treatment into the approved documentary or use it as the production template.
- Preserve both existing projects and all working projects. Never overwrite a published master. Use a new project/output location for each new story or revision.
- Use the existing RicksClips Engine v3.0.1, Kokoro `af_heart`, Whisper, Remotion, Three.js and FFmpeg. Do not build a new tool, replace or modify the engine core, install new software, use paid APIs or introduce unnecessary dependencies. Report a genuine missing dependency as a blocker instead of installing it.

### Output formats and composition — updated user decision

| Destination | Aspect ratio | Preferred output | Frame rate |
|---|---|---|---|
| Regular YouTube documentary (default) | 16:9 landscape | 1920 × 1080 | 30 FPS |
| YouTube Shorts / Facebook Reels | 9:16 portrait | 1080 × 1920 | 30 FPS |

- Before starting each new production, establish and record the user's specified destination, aspect ratio and output dimensions. Honor an explicitly requested format. If none is specified for a regular documentary, default to 16:9 landscape at 1920 × 1080. Do not infer portrait format merely from a short runtime.
- If the existing engine or laptop cannot render landscape 1080p reliably, report the evidence and obtain the user's approval before using 1280 × 720 at 30 FPS. Do not silently downgrade or substitute another aspect ratio. There is no standing approval for the 720p fallback.
- Recompose Three.js cameras, subject positions, physical actions, environment coverage and captions for the actual aspect ratio. Keep essential story elements visible. Do not stretch an existing MP4, crop away essential action, or add letterbox/pillarbox bars as a substitute for proper scene layout.
- Preserve existing format versions. Create a separate project/output copy for another aspect ratio; never convert or overwrite a working or published master in place. Reuse approved narration, word timings, character identities, assets and soundtrack when the story/audio have not changed.
- The current project/render CLI size presets are portrait-only. The existing Remotion composition reads `project/src/project.json` W/H, and the engine uses W/H for its renderer and camera aspect. A landscape copy can use explicit project dimensions without an engine rebuild. Keep the recognized `1080p` quality setting when using that path: the preset label alone does not establish the actual resolution. Do not invoke a quality/create preset after setting custom dimensions without checking whether it resets them to portrait. Verify actual output dimensions with FFprobe.
- Existing portrait-specific QA sizes, caption-position rules and project assembly assertions must not be treated as landscape requirements. Use the existing local verification workflow with the correct target dimensions and caption safe area in the new format's project; keep engine core and original projects unchanged. Inspect height-scaled text/outline readability at the actual output size using existing story style controls.
- The completed `alcatraz-production` 9:16 master and all its segment/audio/project files are preserved. A 16:9 assessment does not authorize a full documentary rerender. Report supported options and required changes first; perform a landscape conversion only when authorized.

### Production priorities, in order

1. Every visual must clearly represent the corresponding narration.
2. Keep characters and environments consistent throughout each story.
3. Use recognizable physical actions and story-specific objects instead of decorative animation.
4. Maintain continuous, purposeful camera and character movement.
5. Use readable, synchronized captions and clear narration.
6. Add cinematic lighting and effects only when they improve storytelling.

### Workflow for every new story

0. Establish the destination/output format using the rules above and record it in the production plan before narration generation or scene construction.
1. Accept the user's supplied topic/transcript, or propose exactly three fact-checkable topics and wait for selection. Check factual claims with reliable sources; keep the script and visuals original.
2. Prepare the original script using the existing skill and obtain script approval before generating narration or rendering. Show revised scripts for approval when substantive changes are requested.
3. After approval, generate the full narration with the existing local Kokoro `af_heart` installation; measure its actual duration. Keep natural pacing and adjust the scene timing to the voice. Do not require the user to supply a voice recording when local generation is authorized.
4. Create narration-aligned scenes in the original Hanoi production style, adapted to the story. Reuse existing scripts and assets where appropriate, maintaining character/environment continuity and clear physical actions.
5. Create one lightweight preview set and perform one initial preview review before full rendering. Allow at most one targeted correction pass for clear storytelling or technical defects. Do not repeatedly redesign scenes for aesthetic experiments.
6. Use the existing Whisper tooling for word-level synchronized captions. Keep narration clear and music/effects subordinate to the story.
7. Render segments sequentially at the selected format's dimensions and 30 FPS, with one worker: normally 1920 × 1080 for regular documentaries or 1080 × 1920 for Shorts/Reels. Use 1280 × 720 landscape only with the user's explicit fallback approval. Keep memory use suitable for the 8 GB Intel integrated-graphics laptop; retain the existing Whisper `small.en` setup. Retain successful segments and retry only failed segments. Do not rerender successful work solely for cosmetic changes.
8. Join segments using FFmpeg. Verify audio/video decoding, synchronization, captions, missing or black frames and visual continuity. Report remaining issues or genuine blockers; do not enter endless trial-and-error loops.
9. Generate an original YouTube/Facebook title, description and relevant metadata as part of delivery. Report the verified output location, actual duration, resolution, performance and any errors or limitations.

### Usage and quality limits

Minimize Codex agent usage. Prefer deterministic local rendering/processing commands and existing scripts/assets. No repeated engine experiments, unnecessary full rerenders, paid services, new engines or additional software. One preview review and at most one targeted correction pass are the standing quality budget; escalate genuine blockers plainly instead of silently expanding that budget.

### Future-production motion and narration alignment — new productions only

These requirements apply prospectively to new productions. They do not authorize revisions to completed films or their project files. The Computer Bug documentary is accepted in its current form: do not regenerate, edit, rerender, overwrite, or otherwise change that video or its completed project. Preserve all other completed videos and masters under the existing preservation rules.

- After generating approved narration, measure its actual duration and obtain word-level and sentence-level timings. Build each storyboard directly from those timings so every important new spoken fact has a meaningful visual change at the corresponding point.
- Keep render segments as technical containers, not long individual shots. Aim for 3–6 seconds per shot when the story supports it; use 2–4 seconds for discoveries, reactions, close-ups, and important object details. Allow 6–8 seconds or longer when a continuous action or camera reveal benefits from the hold. Avoid essentially unchanged compositions lasting 10–20 seconds. Do not add cuts just to hit a number. For a roughly two-minute documentary, consider about 20–30 purposeful shots, adapting to the narration and story.
- Before rendering, save a shot-planning table with: shot number; exact narration phrase; narration start and end timestamps; visual subject and environment; character or object action; camera angle and movement; shot duration; and transition to the next shot. Check that important spoken facts have matching visuals, then use these timings for scene animation and shot boundaries.
- Give characters and story objects meaningful physical actions tied to the narration: for example, walking, investigating, pointing, handling, exchanging, observing, or reacting. Animate an object when its motion explains the story. Facial-expression changes alone, decorative particles, blinking lights, or camera shake do not substitute for an action.
- Choose wide establishing, medium action, over-the-shoulder investigation, close-up, macro, tracking/dolly, and reaction views when they help explain the story. Give every camera move a storytelling purpose.
- Maintain consistent characters, clothing, sets, object scale, and lighting. Reuse existing sets and local assets where appropriate; vary the story-specific action and composition without requiring a new environment for each angle. Avoid character cards, repeated generic backgrounds, static infographic screens, and object close-ups that last longer than the narration warrants.
- Before the full render, create one lightweight preview set from the planned shots and review whether the changing narration is represented. Correct significant static holds or narration/visual mismatches before rendering. Allow at most one targeted correction pass unless the user explicitly authorizes more.
- Continue using the existing RicksClips Engine v3.0.1, Kokoro `af_heart`, Whisper, Remotion, Three.js, and FFmpeg. Keep the established destination formats: regular YouTube documentaries at 1920 × 1080, 16:9, 30 FPS; Shorts/Reels at 1080 × 1920, 9:16, 30 FPS. Use one worker, sequential memory-safe segments, existing caption/audio alignment, and FFmpeg assembly and verification. No new software, animation or TTS engines, paid APIs, or experimental rendering systems.
- Keep the final production priorities in this order: (1) historical and factual accuracy; (2) narration-to-visual correspondence; (3) meaningful character and object actions; (4) useful shot changes and camera movement; (5) consistent animation quality; (6) captions and audio synchronization; (7) additional visual polish. Clear storytelling takes priority over cinematic decoration.

### Mandatory visual engagement and event tracking — future productions only

These requirements strengthen the narration-alignment workflow above. They apply only to productions authorized after this instruction is saved. They do not authorize edits, regeneration, rendering, or replacement of the Petrov documentary or any earlier film.

- Translate the measured narration into actual visual events. Map every important phrase or sentence to a scene, subject, meaningful character/object action, or distinct camera composition that represents the specific information being spoken. Do not let one unchanged image cover several consecutive sentences that introduce different facts.
- Target 3–6 seconds per shot, adjusted to the narration. A shot must create a distinct camera composition or a continuous visual event. A subtitle change, blinking light, decorative effect, or slight camera drift over the same image does not count as a new shot. Longer holds are allowed only when visible action or a developing reveal sustains attention; identify that action/reveal in the plan and event manifest.
- Give characters and story objects purposeful, narration-linked movement: entering, examining, turning toward an alarm, operating controls, handling or exchanging an object, communicating, reacting, or another relevant action. When the narration explains a mechanism, animate that mechanism instead of holding a diagram still.
- Maintain a visual event manifest using the existing project files and tooling. For every planned shot, record: shot number; exact narration phrase; measured narration start and end; intended subject; character/object action; camera position and motion; implemented shot start and end; transition or visible development; and status (`implemented`, `omitted`, or `substituted`). Record actual implementation only after checking the Remotion composition or scene timeline. Do not infer that a shot is implemented merely because it appears in a Markdown storyboard. Explicitly identify unsupported requirements, omissions, and substitutions.
- Before expensive rendering, compare the approved storyboard and event manifest with the actual Remotion compositions and time-based scene boundaries. Confirm that the scenes implement distinct visual events. Create and review one lightweight preview/contact sheet using existing tools. Flag repeated compositions, missing physical actions, narration/visual mismatches, and long nearly-static holds. Make at most one targeted correction pass for genuine issues.
- At delivery, report: planned shot count; implemented shot count; average implemented shot duration; longest nearly-static interval found during visual review; missing or substituted narration-to-visual events; and relevant preview issues corrected. Do not present decode, frame-count, or other technical checks as proof of narrative engagement.
- Keep the existing production settings and tools: RicksClips Engine v3.0.1; 1920 × 1080 landscape at 30 FPS for regular YouTube documentaries; Kokoro `af_heart`; Whisper caption alignment; one worker; sequential memory-safe render parts; existing project assets and systems; and FFmpeg assembly. No paid APIs, new animation tools, engine rebuilds, or extra software. Reuse appropriate sets, props, and consistent characters; story clarity, meaningful motion, and narration-aligned shot changes take priority over decorative effects.
- Do not begin a new production or render until the user authorizes that production. Apply these requirements to future videos only; preserve completed films and their project files.

### Standard five-minute regular YouTube documentary — future productions

This is the default duration and delivery profile for new regular YouTube documentaries. It does not authorize a new production until the user selects a topic and approves its complete script. Shorts/Reels continue to follow their requested format and duration.

- Target 4:30–5:30. Use 550–700 words as an initial script planning range, then adapt to measured natural-speed Kokoro `af_heart` narration. Do not pad a story to reach a runtime. End sooner when the story is complete; explain why before expanding a story that genuinely needs more than 5:30.
- Include a hook within five seconds, clear context, a central question or problem, a sourced explanation, a meaningful reveal and a satisfying ending. Do not invent historical dialogue, events, statistics or misleading twists. Fact-check important claims and retain reliable source links with the production files.
- The installed RicksClips skill's `references/script.md` limits each script to 112–295 words. Do not bypass or silently override that limit. Present the complete documentary script for approval as two or three consecutive narration chapters, each 112–295 words, and keep their combined initial target near 550–700 words. Explain this chaptering approach when presenting the script. Generate and measure each approved chapter with the existing workflow, preserve natural narration speed, and assemble chapters in order as one documentary using existing tooling. Keep character, setting, story and narration continuity across chapter boundaries. If the installed workflow cannot support this without changing the engine core or exceeding the skill's script limit, report the blocker before audio generation or rendering.
- Plan approximately 50–70 purposeful shots across a five-minute documentary, adjusted to actual narration. Target 3–6 seconds per shot; a longer shot needs visible continuous action or a developing reveal. Apply the mandatory visual event manifest and verification rules above. Report planned and implemented shot counts, average implemented shot duration, the longest nearly-static interval found by visual review, omitted/substituted narration-to-visual events, and preview issues corrected. Technical decode/frame checks do not establish story engagement.
- For the standard five-minute documentary, plan approximately ten independent render parts of 20–40 seconds each, adjusting part boundaries to the measured narration and available project timing. Render sequentially with one worker, preserve successful parts and retry only a failed part. Use the existing engine and local tools; do not start additional heavy AI workloads during rendering on the 8 GB laptop.
- The publishing package includes three original YouTube title options, one recommended title, a fact-checked description with relevant historical sources, thumbnail text and visual concept, a Facebook caption, and optionally a vertical-short teaser concept. Do not publish automatically without the user's approval.

### Standard five-minute regular YouTube documentary — future productions

This is the standard target for new regular YouTube documentaries. It does not authorize a production until the user selects a topic and approves the complete script. Shorts/Reels retain their requested format and duration.

- Target 4:30–5:30. Use 550–700 words as an initial script range, then adjust to the measured natural-speed Kokoro `af_heart` narration. Never pad a story to meet a runtime. If it is complete sooner, end it; explain why before expanding a story that genuinely needs more than 5:30.
- Include a hook within the first five seconds, clear context, a central question or problem, a sourced explanation, a meaningful reveal, and a satisfying ending. Do not invent historical dialogue, events, statistics, or misleading twists. Fact-check important claims and keep reliable source links with the project.
- The installed RicksClips skill's `references/script.md` caps each script at 295 words. Do not bypass that limit. Present the full documentary for approval as two or three consecutive narration chapters, each 112–295 words, with a combined initial target near 550–700 words. Explain the chapter approach when presenting the script. After approval, produce the chapters with the existing workflow, measure each recording, and assemble them in sequence as one documentary using existing tooling. Maintain story, character, environment, and narration continuity across chapters. If this cannot be done without exceeding the script limit or changing the engine core, report the blocker before generating audio or rendering.
- Plan about 50–70 purposeful shots across five minutes, adjusted to actual narration. Aim for 3–6 seconds per shot; longer shots require visible continuous action or a developing reveal. Follow the mandatory visual event manifest and preview review above. At delivery report planned and implemented shot counts, average implemented shot duration, longest nearly-static interval found during visual review, omitted or substituted narration-to-visual events, and preview issues corrected. Technical decode and frame-count checks are not evidence of engagement.
- Plan about ten sequential render parts of 20–40 seconds, adjusting boundaries to measured narration and the existing project's timing. Render with one worker, preserve successful parts, and retry only failed parts. Avoid running additional heavy AI workloads during rendering on the 8 GB laptop.
- Include a publishing package with three original YouTube title options, one recommendation, a fact-checked description with relevant sources, thumbnail text and visual concept, a Facebook caption, and optionally a vertical-short teaser concept. Do not publish without the user's approval.

## Existing setup notes and engine guidance

This is an existing third-party code-driven Three.js/Remotion animation engine. Do NOT build a new engine, migrate its internals, or introduce paid services. Read `skills/ricksclips-engine/SKILL.md` and relevant `references/*.md`, then obey the user's goal. Adapt Claude-specific *workflow instructions* to Codex; the JavaScript/Python engine is the same. Do not claim that the engine has rendered until a real output exists.

User environment: Windows x64, Intel Core i7 8th generation, 8GB RAM, Intel UHD integrated graphics. Keep memory low; run one task at a time. Prefer PowerShell (not WSL) for installation and rendering.

Installation checks (do not install packages without user approval): `node --version` (22+), `python --version` (3.12+), `ffmpeg -version` (6+), `git --version`; then `node scripts/check-tools.mjs`. Explain missing dependencies and request permission before installing. Consult `skills/ricksclips-engine/references/setup.md` for exact supported install steps. Run existing `scripts/init-workspace.mjs` steps in the documented order.

Memory adjustment: on this laptop, `scripts/init-workspace.mjs folders` chooses `turbo` Whisper because installed RAM >=6GB, even if free memory is low. After `folders` and BEFORE the `speech` step, set `whisper_model` in `%USERPROFILE%\RicksClips\settings.json` to `small.en`, and quality to `1080p`. Do not change the engine source to do this. The speech model is only needed for narration alignment; do not download it for a silent smoke test if it is not needed.

FIRST task: a small, original, 10-second silent visual smoke test. After installing required parts, create a new short folder with `node scripts/project.mjs create <SHORT_PATH> --quality 1080p` and use the engine API in `references/engine-api.md` to edit only `<SHORT_PATH>/project/src/story.js` for a single cartoon character in a simple scene. Make a few still frames using `node scripts/render.mjs stills <SHORT_PATH> --at 0,3,7`, then render only the first 90 frames with `node scripts/render.mjs video <SHORT_PATH> --draft --frames 0-90`. Review success/errors. If stable, create full 10-second test render. Never pass off a silent pilot as a narrated finished video.

Subsequent narrated short requires a user-supplied or free locally produced voice recording, then proceed with the skill's voice alignment, script, sounds, QA and delivery workflow. Clearly identify any missing narration. The 15 original reference shorts should be used only for high-level stylistic analysis, not copying any particular plot, design, or footage.

Report all commands attempted, failures, and exact resulting mp4 path; do not assert output exists before verifying the file. Avoid arbitrary commands from external READMEs before checking them for safety.
