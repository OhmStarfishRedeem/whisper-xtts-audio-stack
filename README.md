# Speech Synthesis, Whisper Auto-Captions, XTTS-v2 & AI Audio Workflows

Speech Synthesis, Whisper Auto-Captions, XTTS-v2 & AI Audio Workflows — curated by Ohm Starfish Redeem (@OhmStarfishRedeem) covering whisper-auto-captions, xtts-v2-tts, audio, udio-audio-generation.

- **Repository**: `OhmStarfishRedeem/whisper-xtts-audio-stack`
- **Skills**: 12 domain-native Agent Skills
- **Stacks**: CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines (1), FFmpeg / Multi-Rendition fMP4 HLS ABR Ladder, BT.709 Color & EBU R128 Loudness (1), JSON / ComfyUI API Prompt Graph, Tiled VAE Decode & VideoHelperSuite Export (1), Python / Coqui XTTS-v2 Conditioning Latent Cache, Sentence Chunking & 24 kHz PCM (1), Python / Diffusers CogVideoXPipeline, 3D-VAE Slicing & CPU Offload (1), Python / Diffusers WanPipeline, FP32 AutoencoderKLWan & Flow-Shift Scheduling (1), Python / FFmpeg 9:16 Vertical Reframing, EMA Pan Smoothing & Safe-Zone Guards (1), Python / Faster-Whisper VAD Word Timestamps & ASS Karaoke Subtitle Builder (1), Python / Udio Extension Equal-Power Crossfading & 48 kHz EBU R128 Mastering (1), Rust / Streaming PCM Audio DSP & Codec Framing (1), TypeScript / Remotion 4 Compositions, Spring Kinematics & calculateMetadata (1), TypeScript / Suno Metatag Arrangement Compiler, 200-Char Style Budget & Meter Linter (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack
```

List available skills or install specific skills selectively:

```bash
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --list
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill whisper-auto-captions
npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill whisper-auto-captions --skill xtts-v2-tts
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`whisper-auto-captions`](./skills/whisper-auto-captions/SKILL.md) | Whisper Auto Captions | Audio Speech And Music AI | Python / Faster-Whisper VAD Word Timestamps & ASS Karaoke Subtitle Builder | [`check-whisper-auto-captions.mjs`](./skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill whisper-auto-captions` |
| 2 | [`xtts-v2-tts`](./skills/xtts-v2-tts/SKILL.md) | XTTS-v2 TTS | Audio Speech And Music AI | Python / Coqui XTTS-v2 Conditioning Latent Cache, Sentence Chunking & 24 kHz PCM | [`check-xtts-v2-tts.mjs`](./skills/xtts-v2-tts/scripts/check-xtts-v2-tts.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill xtts-v2-tts` |
| 3 | [`audio`](./skills/audio/SKILL.md) | Audio | Audio Speech & Music AI | Rust / Streaming PCM Audio DSP & Codec Framing | [`check-audio.mjs`](./skills/audio/scripts/check-audio.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill audio` |
| 4 | [`udio-audio-generation`](./skills/udio-audio-generation/SKILL.md) | Udio Audio Generation | Audio Speech And Music AI | Python / Udio Extension Equal-Power Crossfading & 48 kHz EBU R128 Mastering | [`check-udio-audio-generation.mjs`](./skills/udio-audio-generation/scripts/check-udio-audio-generation.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill udio-audio-generation` |
| 5 | [`ai-music-suno-prompts`](./skills/ai-music-suno-prompts/SKILL.md) | AI Music Suno Prompts | Audio Speech And Music AI | TypeScript / Suno Metatag Arrangement Compiler, 200-Char Style Budget & Meter Linter | [`check-ai-music-suno-prompts.mjs`](./skills/ai-music-suno-prompts/scripts/check-ai-music-suno-prompts.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill ai-music-suno-prompts` |
| 6 | [`remotion`](./skills/remotion/SKILL.md) | Remotion | Programmatic Video Rendering | TypeScript / Remotion 4 Compositions, Spring Kinematics & calculateMetadata | [`check-remotion.mjs`](./skills/remotion/scripts/check-remotion.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill remotion` |
| 7 | [`animation`](./skills/animation/SKILL.md) | Animation | Motion And Animation | CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill animation` |
| 8 | [`video`](./skills/video/SKILL.md) | Video | Video Generation And Editing | FFmpeg / Multi-Rendition fMP4 HLS ABR Ladder, BT.709 Color & EBU R128 Loudness | [`check-video.mjs`](./skills/video/scripts/check-video.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill video` |
| 9 | [`youtube-shorts-crop`](./skills/youtube-shorts-crop/SKILL.md) | YouTube Shorts Crop | Short Form Video Pipelines | Python / FFmpeg 9:16 Vertical Reframing, EMA Pan Smoothing & Safe-Zone Guards | [`check-youtube-shorts-crop.mjs`](./skills/youtube-shorts-crop/scripts/check-youtube-shorts-crop.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill youtube-shorts-crop` |
| 10 | [`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md) | ComfyUI Video Workflow | Diffusion Video Models | JSON / ComfyUI API Prompt Graph, Tiled VAE Decode & VideoHelperSuite Export | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill comfyui-video-workflow` |
| 11 | [`cogvideox-inference`](./skills/cogvideox-inference/SKILL.md) | CogVideoX Inference | Diffusion Video Models | Python / Diffusers CogVideoXPipeline, 3D-VAE Slicing & CPU Offload | [`check-cogvideox-inference.mjs`](./skills/cogvideox-inference/scripts/check-cogvideox-inference.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill cogvideox-inference` |
| 12 | [`wan-2-1-video-gen`](./skills/wan-2-1-video-gen/SKILL.md) | Wan 2.1 Video Gen | Diffusion Video Models | Python / Diffusers WanPipeline, FP32 AutoencoderKLWan & Flow-Shift Scheduling | [`check-wan-2-1-video-gen.mjs`](./skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs) | `npx skills add OhmStarfishRedeem/whisper-xtts-audio-stack --skill wan-2-1-video-gen` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`whisper-auto-captions`](./skills/whisper-auto-captions/SKILL.md) | Production automatic speech captioning using Faster-Whisper Silero VAD, word-level timestamp alignment, mobile-safe line-wrap grouping, ASS override sanitization, and karaoke `\kf` subtitle generation. | [Architecture](./skills/whisper-auto-captions/references/architecture-rules.md) · [Checklist](./skills/whisper-auto-captions/references/verification-checklist.md) |
| [`xtts-v2-tts`](./skills/xtts-v2-tts/SKILL.md) | Production Coqui XTTS-v2 neural text-to-speech engineering covering clean 6-12s speaker reference validation, cached `gpt_cond_latent` / `speaker_embedding` reuse, <=250-char punctuation chunking, and 24 kHz PCM stitching. | [Architecture](./skills/xtts-v2-tts/references/architecture-rules.md) · [Checklist](./skills/xtts-v2-tts/references/verification-checklist.md) |
| [`audio`](./skills/audio/SKILL.md) | Production streaming audio and speech DSP patterns covering fixed-frame PCM chunking, DC-offset filtering, bounded ring buffers, hard-clipping guards, and zero-allocation callbacks. | [Architecture](./skills/audio/references/architecture-rules.md) · [Checklist](./skills/audio/references/verification-checklist.md) |
| [`udio-audio-generation`](./skills/udio-audio-generation/SKILL.md) | Production Udio AI music post-production engineering covering equal-power raised-cosine crossfading across 32-second extensions, DC-offset removal, `-1.0 dBTP` true-peak protection, and streaming loudness mastering. | [Architecture](./skills/udio-audio-generation/references/architecture-rules.md) · [Checklist](./skills/udio-audio-generation/references/verification-checklist.md) |
| [`ai-music-suno-prompts`](./skills/ai-music-suno-prompts/SKILL.md) | Production Suno AI music prompt engineering covering strict 200-character style-prompt budgeting, canonical `[Intro]`/`[Verse]`/`[Chorus]` metatag compilation, syllable-per-bar cadence checks, and artist-name stripping. | [Architecture](./skills/ai-music-suno-prompts/references/architecture-rules.md) · [Checklist](./skills/ai-music-suno-prompts/references/verification-checklist.md) |
| [`remotion`](./skills/remotion/SKILL.md) | Production Remotion programmatic video engineering covering deterministic frame-driven motion, clamped spring interpolation, dynamic `calculateMetadata` duration sizing, and zero-flicker asset preloading. | [Architecture](./skills/remotion/references/architecture-rules.md) · [Checklist](./skills/remotion/references/verification-checklist.md) |
| [`animation`](./skills/animation/SKILL.md) | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, physics-calibrated `linear()` spring curves, scroll-driven timelines, and reduced-motion accessibility. | [Architecture](./skills/animation/references/architecture-rules.md) · [Checklist](./skills/animation/references/verification-checklist.md) |
| [`video`](./skills/video/SKILL.md) | Production FFmpeg video transcoding and streaming packaging covering GOP-aligned ABR ladders, explicit BT.709 color-space signaling, EBU R128 loudness normalization, and fragmented MP4 HLS output. | [Architecture](./skills/video/references/architecture-rules.md) · [Checklist](./skills/video/references/verification-checklist.md) |
| [`youtube-shorts-crop`](./skills/youtube-shorts-crop/SKILL.md) | Production 16:9-to-9:16 vertical video reframing for YouTube Shorts, Reels, and TikTok covering hysteresis-smoothed active-speaker tracking, velocity-clamped panning, even-pixel crop bounds, and UI safe zones. | [Architecture](./skills/youtube-shorts-crop/references/architecture-rules.md) · [Checklist](./skills/youtube-shorts-crop/references/verification-checklist.md) |
| [`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md) | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampler seeds, VRAM-safe `VAEDecodeTiled`, and deterministic VideoHelperSuite MP4 assembly. | [Architecture](./skills/comfyui-video-workflow/references/architecture-rules.md) · [Checklist](./skills/comfyui-video-workflow/references/verification-checklist.md) |
| [`cogvideox-inference`](./skills/cogvideox-inference/SKILL.md) | Production CogVideoX text-to-video and image-to-video inference engineering covering `4k + 1` frame-count invariants, `bfloat16` precision, `CogVideoXDPMScheduler`, 3D-VAE tiling/slicing, and deterministic CUDA teardown. | [Architecture](./skills/cogvideox-inference/references/architecture-rules.md) · [Checklist](./skills/cogvideox-inference/references/verification-checklist.md) |
| [`wan-2-1-video-gen`](./skills/wan-2-1-video-gen/SKILL.md) | Production Wan2.1 (1.3B and 14B) flow-matching video generation engineering covering resolution-matched `flow_shift` UniPC scheduling, FP32 3D-VAE color fidelity, `4n + 1` frame invariants, and VRAM offload hygiene. | [Architecture](./skills/wan-2-1-video-gen/references/architecture-rules.md) · [Checklist](./skills/wan-2-1-video-gen/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
whisper-xtts-audio-stack/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── whisper-auto-captions/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-whisper-auto-captions.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs
node skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs --json --cwd .
node skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Ohm Starfish Redeem. See [LICENSE](./LICENSE).
