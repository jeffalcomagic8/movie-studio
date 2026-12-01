# movie-studio

A reading list of 15 open-source projects that act like a small film crew: direct, shoot, act, voice, score and edit. This repo is **links and notes only**. Nothing here is forked or installed.

Idea → storyboard → shots → actors → voices → music → final cut.

Maintained by [@jeffalcomagic8](https://github.com/jeffalcomagic8). Last checked: Dec 1, 2026. Licenses and hardware needs change, so confirm on each project's page before you rely on one.

## Read this first

- **Not all of these are free.** Projects 01 and 02 run through xAI's paid API (about $5 per film for 01, about $10 to $20 for 02).
- **Most of 03 to 14 are heavy local AI models.** Many want an NVIDIA graphics card on Windows or Linux. They will run slowly, or not at all, on a MacBook.
- **Check the license before you sell anything made with these.** Several have non-commercial parts (see the Flags column).
- 01 and 02 come from xAI's open-source cookbook, not from a separate "director" repo.

## The 15 projects

| # | Role | Project | Stars (checked) | License | Mac note | Flags |
|---|------|---------|-----------------|---------|----------|-------|
| 01 | Director | [storyboard-to-film](https://github.com/jeffalcomagic8/xai-cookbook/tree/main/examples/storyboard-to-film) (in my fork of [xai-org/xai-cookbook](https://github.com/xai-org/xai-cookbook)) | n/a | X.AI Beta Testing License | Runs on a Mac. Node 22.13+, ffmpeg optional. | Needs an xAI API key. About $5 per film. |
| 02 | Short-form video | [grok-shorts](https://github.com/jeffalcomagic8/xai-cookbook/tree/main/examples/grok-shorts) (same fork) | n/a | X.AI Beta Testing License | Runs on a Mac. ffmpeg and Chrome/Chromium required, yt-dlp optional. | Needs an xAI API key. About $10 to $20 per film. |
| 03 | Workflow hub | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 149,404 | GPL-3.0 | Has a macOS desktop app. | GPL-3.0 rules apply if you redistribute changes. |
| 04 | Video model | [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2) | 19,062 | Apache 2.0 | Needs a large NVIDIA GPU. Not practical on a MacBook. | |
| 05 | Video model | [Tencent-Hunyuan/HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | 12,851 | Tencent community license | NVIDIA and Linux, 45 to 80 GB of video memory. | Regional exclusions, and an extra license above 100M monthly users. |
| 06 | Video model | [Lightricks/LTX-Video](https://github.com/Lightricks/LTX-Video) | 11,552 | Apache 2.0 | CUDA first. macOS (MPS) works but is slow. | |
| 07 | Long video | [lllyasviel/FramePack](https://github.com/lllyasviel/FramePack) | 17,407 | Apache 2.0 | Not for Mac. NVIDIA RTX 30/40/50 with 6 GB+ video memory, Windows or Linux. | "Laptop GPU" only means an NVIDIA laptop. |
| 08 | Face animation | [KlingAIResearch/LivePortrait](https://github.com/KlingAIResearch/LivePortrait) (moved from KwaiVGI) | 19,638 | MIT code | Humans mode works on Apple Silicon, slowly. | The InsightFace models it uses are non-commercial. |
| 09 | Voice | [SWivid/F5-TTS](https://github.com/SWivid/F5-TTS) | 15,702 | MIT | Usable on a Mac. | Only clone a voice with the speaker's permission. |
| 10 | Music | [ACE-Music/ACE-Step](https://github.com/ACE-Music/ACE-Step) (moved from ace-step) | 5,135 | Apache 2.0 | NVIDIA GPU, 8 GB with offload. | |
| 11 | Audio / music | [facebookresearch/audiocraft](https://github.com/facebookresearch/audiocraft) | 23,986 | MIT code | GPU required. | The MusicGen model weights are CC-BY-NC 4.0 (non-commercial). |
| 12 | Subtitles | [m-bain/whisperX](https://github.com/m-bain/whisperX) | 26,312 | BSD-2-Clause | CPU and macOS are documented. Best on NVIDIA. | Speaker labels need a Hugging Face token. |
| 13 | Smooth motion | [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) | 1,057 | MIT | Typically NVIDIA. | |
| 14 | Upscaling | [xinntao/Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 37,812 | BSD-3-Clause | No Mac portable build. | |
| 15 | Editor | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | 76,883 | Remotion license | Runs on a Mac. | Free for individuals and teams of up to 3. Larger companies need a paid license. |

## Start with 01 tonight

From the [storyboard-to-film README](https://github.com/jeffalcomagic8/xai-cookbook/blob/main/examples/storyboard-to-film/README.md):

1. Install Node 22.13 or newer. ffmpeg is optional.
2. Get an API key from [console.x.ai](https://console.x.ai).
3. Put it in a `.env` file at the root of the cookbook repo as `XAI_API_KEY=...`. **Never commit that file or paste the key anywhere public.**
4. Run:

```bash
cd examples/storyboard-to-film/typescript
npm install
npm run web
```

Then open http://localhost:3000. Or skip the web page and run `npm start -- "A lighthouse keeper's cat on the night of the big storm"`.

## About forks

A fork is a copy of someone else's repo under your account that stays linked to the original. It does not install the software and it does not give you a graphics card, so this repo only links to the originals.
