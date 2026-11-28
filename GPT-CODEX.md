# GPT / Codex integration

This fork adds an Agent Skill without removing or replacing any files from [the original project](https://github.com/JohnHeibel/ClaudeAnimationBase). All original code, docs, examples and assets remain under their original MIT license.

## Use in Codex

Clone this fork and open its root as the workspace:

```sh
git clone https://github.com/michaelwork123job-collab/ClaudeAnimationBase.git
cd ClaudeAnimationBase
```

Open the directory in Codex and invoke `$gpt-animation`. The project skill is in `.agents/skills/gpt-animation/SKILL.md`. For global access, keep the full clone and link the skill directory into your user-level `~/.agents/skills/` (use a directory junction on Windows if desired). The skill resolves its real path to locate the full original engine. Do not copy only SKILL.md: the original engine is required.

In a regular ChatGPT conversation, explicitly request use of the connected repository and read the skill. A GitHub fork does not permanently install a native ChatGPT tool, and rendering requires an execution environment with the original dependencies. See the original [guide](ANIMATION_GUIDE.md) for details.

## Verification

Run `npm ci` then `node render.mjs --clip --out=out/video.mp4` with Chrome/Chromium and FFmpeg available.

Inspect the output visually before claiming a successful render.
