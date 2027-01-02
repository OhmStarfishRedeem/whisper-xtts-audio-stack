# Whisper Xtts Audio Stack

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-OhmStarfishRedeem%2Fwhisper-xtts-audio-stack-0A66C2?logo=github)](https://skills.sh/OhmStarfishRedeem/whisper-xtts-audio-stack)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/OhmStarfishRedeem/whisper-xtts-audio-stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/OhmStarfishRedeem/whisper-xtts-audio-stack)

Production-ready AI coding agent skills for **Whisper Xtts Audio Stack** (`whisper-auto-captions`, `xtts-v2-tts`, `audio`, `udio-audio-generation`, `ai-music-suno-prompts`, `remotion`, `animation`, `video`, `youtube-shorts-crop`, `comfyui-video-workflow`, `cogvideox-inference`, `wan-2-1-video-gen`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install

Install any individual skill with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@whisper-auto-captions
```

Or install the complete repository pack:

```bash
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill whisper-auto-captions --skill xtts-v2-tts
```

## Included Skills (12)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`whisper-auto-captions`](./skills/whisper-auto-captions/SKILL.md)** | Audio Speech And Music AI | [`check-whisper-auto-captions.mjs`](./skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@whisper-auto-captions` | Production automatic speech captioning using Faster-Whisper Silero VAD, word-level timestamp alignment, mobile-safe... |
| 2 | **[`xtts-v2-tts`](./skills/xtts-v2-tts/SKILL.md)** | Audio Speech And Music AI | [`check-xtts-v2-tts.mjs`](./skills/xtts-v2-tts/scripts/check-xtts-v2-tts.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@xtts-v2-tts` | Production Coqui XTTS-v2 neural text-to-speech engineering covering clean 6-12s speaker reference validation, cache... |
| 3 | **[`audio`](./skills/audio/SKILL.md)** | Audio Speech & Music AI | [`check-audio.mjs`](./skills/audio/scripts/check-audio.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@audio` | Production streaming audio and speech DSP patterns covering fixed-frame PCM chunking, DC-offset filtering, bounded ... |
| 4 | **[`udio-audio-generation`](./skills/udio-audio-generation/SKILL.md)** | Audio Speech And Music AI | [`check-udio-audio-generation.mjs`](./skills/udio-audio-generation/scripts/check-udio-audio-generation.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@udio-audio-generation` | Production Udio AI music post-production engineering covering equal-power raised-cosine crossfading across 32-secon... |
| 5 | **[`ai-music-suno-prompts`](./skills/ai-music-suno-prompts/SKILL.md)** | Audio Speech And Music AI | [`check-ai-music-suno-prompts.mjs`](./skills/ai-music-suno-prompts/scripts/check-ai-music-suno-prompts.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@ai-music-suno-prompts` | Production Suno AI music prompt engineering covering strict 200-character style-prompt budgeting, canonical `[Intro... |
| 6 | **[`remotion`](./skills/remotion/SKILL.md)** | Programmatic Video Rendering | [`check-remotion.mjs`](./skills/remotion/scripts/check-remotion.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@remotion` | Production Remotion programmatic video engineering covering deterministic frame-driven motion, clamped spring inter... |
| 7 | **[`animation`](./skills/animation/SKILL.md)** | Motion And Animation | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@animation` | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, ... |
| 8 | **[`video`](./skills/video/SKILL.md)** | Video Generation And Editing | [`check-video.mjs`](./skills/video/scripts/check-video.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@video` | Production FFmpeg video transcoding and streaming packaging covering GOP-aligned ABR ladders, explicit BT.709 color... |
| 9 | **[`youtube-shorts-crop`](./skills/youtube-shorts-crop/SKILL.md)** | Short Form Video Pipelines | [`check-youtube-shorts-crop.mjs`](./skills/youtube-shorts-crop/scripts/check-youtube-shorts-crop.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@youtube-shorts-crop` | Production 16:9-to-9:16 vertical video reframing for YouTube Shorts, Reels, and TikTok covering hysteresis-smoothed... |
| 10 | **[`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md)** | Diffusion Video Models | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@comfyui-video-workflow` | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampl... |
| 11 | **[`cogvideox-inference`](./skills/cogvideox-inference/SKILL.md)** | Diffusion Video Models | [`check-cogvideox-inference.mjs`](./skills/cogvideox-inference/scripts/check-cogvideox-inference.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@cogvideox-inference` | Production CogVideoX text-to-video and image-to-video inference engineering covering `4k + 1` frame-count invariant... |
| 12 | **[`wan-2-1-video-gen`](./skills/wan-2-1-video-gen/SKILL.md)** | Diffusion Video Models | [`check-wan-2-1-video-gen.mjs`](./skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack@wan-2-1-video-gen` | Production Wan2.1 (1.3B and 14B) flow-matching video generation engineering covering resolution-matched `flow_shift... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs --json
node skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
