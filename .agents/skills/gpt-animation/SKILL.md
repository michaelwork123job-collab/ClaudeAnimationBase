---
name: gpt-animation
description: Create real frame-by-frame procedural 2D animation, animated characters, cinematic motion graphics, watercolor cartoons, noir suspense films and MP4/GIF exports using the original p5.js and p5.brush ClaudeAnimationBase engine. Use when asked to animate characters or scenes, create a short film, or use this specific animation skill.
---

# GPT Animation — full upstream engine

Use the complete original MIT-licensed ClaudeAnimationBase project, not a substitute renderer. The original animation guide, character model, brush engine, timeline, camera, scene examples, reference sheets and renderer are authoritative.

## Locate and read the project
Resolve this SKILL.md's real filesystem path (follow symlinks). The repository root is three directories above its containing directory `.agents/skills/gpt-animation`. Check for `ANIMATION_GUIDE.md`, `studio.html`, `render.mjs`, `src/` and `package.json`. Locate the clone if missing; don't replace the engine.
- Read **all** of `ANIMATION_GUIDE.md` before authoring scenes. Inspect `docs/emotions.jpg`, `docs/views.jpg` and, when possible, `docs/emotions.webp`. Inspect `src/core.js`, `src/clawd.js`, `src/config.js`, `src/timeline.js`, `src/scenes/demo.js`, `src/sheets.js` and the renderer for exact APIs.
- Claude-specific instructions refer to equivalent GPT/Codex terminal, file editing and visual inspection tools. Explicit user direction overrides the guide's aesthetic defaults (including no captions, soft colors or Clawd as the lead).

## Production workflow
1. Parse the entire script into beats, locations, time of day, visible events and emotional turns. Create a shot-by-shot storyboard before implementation, with shot ID, location, cast, start/end time, framing, blocking, focal action, emotional keys, transition and optional captions. Ask for storyboard approval only when requested or genuinely necessary; otherwise continue.
2. Establish a visual bible: recurring character designs, proportions, costume, silhouette, color, key views and reference poses; reusable character rigs/drawing functions; environment-specific assets and lighting. Clawd is a starting example, not a mandatory protagonist. For human characters implement suitable articulated limbs, hands, face and body poses, not a mascot pasted onto a human story.
3. Use actual upstream `paint()`, `inkLine()`, `boilSeed()`, timing/easing, camera, glow, transitions, and character functions where applicable. Preserve all original engine functions. Keep each frame a deterministic function of time, with independently seeded textures and moving geometry. Build actual locomotion, weight shifts, gestures, eye/face acting, anticipation, follow-through, arcs, contact poses and secondary motion. No static generated image with pan/zoom/shake as a substitute for animation. Camera and texture movement alone do not count.
4. Build each location and each narrative event as real scene code. Reuse characters and props for continuity but change backgrounds when the story changes location. Use wide establishing shots, mediums, close-ups, inserts, reaction shots and appropriate camera motion; vary shot length based on what the viewer needs to understand. Maintain screen direction, eyelines, staging and prop continuity. Follow the original guide's transitions and timing rules.
5. For noir/suspense/terror, when requested: low-key lighting, high value contrast, deep cool shadows, restrained warm practical lights, fog or rain only where justified, negative space, and purposeful composition. Preserve requested scenes and story beats within applicable safety limits. Never simplify the requested visual narrative merely to save scenery or animation work.
6. Respect requested audio and text. If the user requests only captions, omit narration; make time-coded subtitles synchronized to their corresponding story beats, with readable safe margins. Export an SRT and/or burn in captions with FFmpeg as requested; don't add speech or unrelated text.
7. Render and inspect contact sheets for each shot's start/middle/end, strips for real motion and crops for faces/hands/foot contacts. Fix continuity, frozen poses, timing, cropping, motion, visual style and legibility before final encode. Verify duration, fps, resolution, frame count, nonempty output and audio/subtitle requirements with ffprobe when available. Report actual review/testing, not assumed success.

## Run the original renderer
From the repository root with Node.js, Chrome/Chromium and FFmpeg installed:
```sh
npm ci
node render.mjs --sheet=0.5,1,1.5,2 --out=out/check/sheet.jpg
node render.mjs --strip=2.0:2.5 --out=out/check/strip.jpg
node render.mjs --clip --out=out/video.mp4
```
Use `--chrome=<path>` or CHROME_PATH if needed. With no usable GPU, try `--soft-gl` and check performance. Use the original `--frames`, `--workers`, `--encode`, `--range`, `--stills`, `--crop`, `--crop-at` and `--loop` modes as documented. Choose times matching the actual project. Use an isolated working copy for scene edits; preserve the original demo and guide. Do not install or execute without required permissions. If dependencies, renderer or visual review are unavailable, say exactly what is blocked; never claim a finished film.

Deliver requested MP4/GIF/HTML, source files and any captions. Preserve original LICENSE and attribution. When combining with gpt-drawing, use its library for planned artwork or reusable elements while retaining genuine per-frame character and scene animation in this engine.
