<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Awesome][awesome-shield]][awesome-url]
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![CC0-1.0 License][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/aswin402/awesome-code-video">
    <img src="images/logo.svg" alt="Logo" width="88" height="88">
  </a>

  <h3 align="center">Awesome Code Video</h3>

  <p align="center">
    A curated list of programmatic video frameworks, AI motion/video coding skills, generative video & image studios, speech synthesis, and real-time AI avatars.
    <br />
    <strong>51 curated resources across 7 categories</strong>
    <br />
    <a href="https://github.com/aswin402/awesome-code-video/blob/main/docs/ARCHITECTURE.md"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="#resources">Browse Resources</a>
    &middot;
    <a href="https://github.com/aswin402/awesome-code-video/issues/new?labels=enhancement&template=submit-resource.md">Submit Resource</a>
    &middot;
    <a href="https://github.com/aswin402/awesome-code-video/issues/new?labels=bug&template=dead-link.md">Report Dead Link</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#why-this-collection">Why This Collection</a></li>
        <li><a href="#related-collections">Related Collections</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li><a href="#legend">Legend</a></li>
    <li>
      <a href="#resources">Resources</a>
      <ul>
        <li><a href="#programmatic-video">🎬 Programmatic Video Frameworks (8)</a></li>
        <li><a href="#motion-math-engines">🎞️ Motion Graphics, Math & 3D Video Engines (7)</a></li>
        <li><a href="#video-motion-skills">🧩 Video & Motion Agent Skills (10)</a></li>
        <li><a href="#ai-video-studios">🎥 AI Video & Avatar Studios (9)</a></li>
        <li><a href="#ai-image-gen">🎨 AI Image Generation (5)</a></li>
        <li><a href="#speech-audio-synthesis">🗣️ Speech Synthesis (TTS), STT & Audio (7)</a></li>
        <li><a href="#realtime-ai-avatars">🧑 Real-Time Conversational Avatars & SDKs (5)</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#architecture">Architecture</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

**Awesome Code Video** curates the emerging intersection of **code-driven filmmaking, AI coding agent video skills, programmatic motion graphics, generative video/audio models, and real-time conversational avatars**.

Entries are maintained as clean JSON in [`data/resources.json`](data/resources.json) and compiled into this `README.md` with `scripts/generate_readme.py`.

### Why This Collection

- **Data-first & machine-readable:** Every resource is stored in [`data/resources.json`](data/resources.json) — ready for scripts, web directories, or MCP servers.
- **Clean, deduplicated links:** Zero tracking query parameters (`utm_*`, `ref=`), zero duplicate URLs, and consistent inline stack badges.
- **CI-verified maintenance:** Automated schema/README sync validation on every PR plus scheduled weekly link checks via `lychee`.

### Related Collections

- [**awesome-ui**](https://github.com/aswin402/awesome-ui) — Modern React, Tailwind, shadcn/ui, AI-native UI, animation, 3D, Flutter, and design resources.
- [**awesome-agent-stack**](https://github.com/aswin402/awesome-agent-stack) — AI coding agents, MCP servers, skills, memory, code graphs, and local LLM infra.

### Built With

* [![JSON][json-shield]][json-url]
* [![Python][python-shield]][python-url]
* [![GitHub Actions][gha-shield]][gha-url]
* [![Markdown][md-shield]][md-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LEGEND -->
## Legend

Inline badges communicate stack, capabilities, and scope at a glance:

| Badge | Tag Key | Meaning |
| :---: | :--- | :--- |
| 🎬 | `video` | Video engine / generator |
| 🎞️ | `motion` | Motion graphics & animation |
| 🗣️ | `voice` | Speech / TTS / STT / Audio |
| 🧑 | `avatar` | Real-time AI avatar |
| 🎨 | `image` | AI image generation |
| 🧩 | `skill` | AI coding agent skill |
| 🔌 | `mcp` | MCP server support |
| 🏠 | `local` | Local / offline / self-hosted |
| 📦 | `oss` | Open source repository |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- RESOURCES -->
## Resources

<a id="programmatic-video"></a>
### 🎬 Programmatic Video Frameworks

_Code-first React/HTML-to-MP4 video frameworks, agentic video studios, and FFmpeg._

- [**calesthio/OpenMontage**](https://github.com/calesthio/OpenMontage) 🎬 📦 — World's first open-source, agentic video production system. 12 pipelines, 52 tools, 500+ agent skills. Turn your AI coding assistant into a full video production studio.
- [**FFmpeg/FFmpeg**](https://github.com/FFmpeg/FFmpeg) 🎬 🏠 📦 — Mirror of https://git.ffmpeg.org/ffmpeg.git.
- [**heygen-com/hyperframes**](https://github.com/heygen-com/hyperframes) 🎬 📦 — AI video you can actually edit. HyperFrames is a free, open-source AI video editor. Describe any video and get a real project you can change down to the frame.
- [**nexu-io/html-video**](https://github.com/nexu-io/html-video) 🎬 🏠 📦 — Programmatic video for coding agents — HTML to video on your laptop. Turn HTML, CSS & data into real MP4s with pluggable render engines, 21 templates, AI soundtrack. Apache-2.0, no per-render fees. An official project by the Open Design team.
- [**nexu-io/openmotion**](https://github.com/nexu-io/openmotion) 🎬 🎞️ 🔌 🏠 📦 — Open-source full-stack agentic motion graphics and HTML-to-MP4 video studio with MCP support and 300+ Motion.md guides.
- [**Remocn/remocn**](https://github.com/Remocn/remocn) 🎬 🎞️ 📦 — Production-ready animations, transitions, backgrounds, and scenes for Remotion.
- [**remotion-dev/remotion**](https://github.com/remotion-dev/remotion) 🎬 🎞️ 📦 — Make videos programmatically with React.
- [**sarpstar/cinecode**](https://github.com/sarpstar/cinecode) 🎬 📦 — Films made with code. Short films, long YouTube videos, ads, explainers and music videos: an AI coding agent writes the script, builds every frame in code, designs the sound and hands you an MP4.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="motion-math-engines"></a>
### 🎞️ Motion Graphics, Math & 3D Video Engines

_Mathematical animation, timeline editors, compositors, interactive video formats, and Blender AI._

- [**ManimCommunity/manim**](https://github.com/ManimCommunity/manim) 🎬 🎞️ 📦 — A community-maintained Python framework for creating mathematical animations.
- [**motion-canvas/motion-canvas**](https://github.com/motion-canvas/motion-canvas) 🎬 🎞️ 📦 — Visualize Your Ideas With Code.
- [**pixel-point/aval**](https://github.com/pixel-point/aval) 🎬 📦 — A new open-source format for interactive video on the web, with a built-in state machine, frame-accurate transitions, and packed-alpha transparency.
- [**rive-app/rive-wasm**](https://github.com/rive-app/rive-wasm) 🎬 🎞️ 📦 — Web runtime (JS/WASM) for Rive, the agent-native 2D and 3D engine for games, apps, and interactive UI.
- [**scenario-labs/blender-plugin**](https://github.com/scenario-labs/blender-plugin) 🎬 🔌 🏠 📦 — Scenario for Blender: AI images, video, 3D and PBR materials in the viewport, plus a local MCP server for agents. Blender 5.0+ extension, GPL-3.0-or-later.
- [**storytold/effectcraft**](https://github.com/storytold/effectcraft) 🎬 🎞️ 🏠 📦 — EffectCraft: An open-source motion graphics and compositing tool written from scratch in pure Rust.
- [**theatre-js/theatre**](https://github.com/theatre-js/theatre) 🎬 🎞️ 📦 — Motion design editor for the web.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="video-motion-skills"></a>
### 🧩 Video & Motion Agent Skills

_Installable agent skills for Remotion, GSAP, FFmpeg, Lottie motion choreography, and animated promos._

- [**greensock/gsap-skills**](https://github.com/greensock/gsap-skills) 🎞️ 🧩 📦 — Official AI skills for GSAP. These skills teach AI coding agents how to correctly use GSAP (GreenSock Animation Platform), including best practices, common animation patterns, and plugin usage.
- [**iart-ai/motion-skills**](https://github.com/iart-ai/motion-skills) 🎞️ 🧩 📦 — 50 open-source skills that teach your AI coding agent to make motion graphics, animation & video — kinetic typography, data-viz, explainers, TikTok/Reels, WebGL, Manim. 14 installable packs. By iart.ai, the AI motion agent.
- [**kajisho5/ffmpeg-skill**](https://github.com/kajisho5/ffmpeg-skill) 🧩 🔌 🏠 📦 — Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.
- [**lemomo-ai/lemo-opuscar**](https://github.com/lemomo-ai/lemo-opuscar) 🧩 📦 — A toolbox of film styles made in code for Claude Code: 99 ready to use, and your own. Each style is a style prompt plus a demo film made entirely in code by Claude Opus 5.5, with no video model. By Lemomo. · 一套用代码做片的风格工具箱：99 种现成风格，也能做出你自己的.
- [**LottieFiles/motion-design-skill**](https://github.com/LottieFiles/motion-design-skill) 🎞️ 🧩 📦 — Universal motion design principles for AI agents — timing, easing, choreography, and Disney animation principles adapted for UI.
- [**mileson/chaojifeng-video-content-creator**](https://github.com/mileson/chaojifeng-video-content-creator) 🎞️ 🧩 📦 — Agent Skill for Chinese-language video production: script, storyboard, spoken-audio cleanup, 148 HTML/GSAP effects, subtitles and publish package. 中文视频内容创作 Skill。.
- [**mromidev/claude-animated-shorts**](https://github.com/mromidev/claude-animated-shorts) 🎞️ 🧩 📦 — Free Claude skill: viral animated story shorts (2D characters in a 3D world) with three.js + Remotion.
- [**Remotion Best Practices (MCPServers)**](https://mcpservers.org/agent-skills/remotion/remotion-best-practices) 🎞️ 🧩 🔌 — Agent skill teaching coding agents idiomatic Remotion video patterns.
- [**remotion-dev/skills**](https://github.com/remotion-dev/skills) 🎞️ 🧩 📦 — Agent Skills.
- [**Vincentwei1021/video-shotcraft**](https://github.com/Vincentwei1021/video-shotcraft) 🎞️ 🧩 📦 — AI video skill for Claude Code & Codex — cinematic, editable product promos with Remotion: 124 shot recipe cards, 150 motion previews, beat sync, sound design, Motion Workbench & JianYing (CapCut CN) export.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="ai-video-studios"></a>
### 🎥 AI Video & Avatar Studios

_Open-source and cloud AI video generators, presenter studios, and code-made film showcases._

- [**D-ID**](https://www.d-id.com/) 🎬 — AI talking avatar and video generation API and studio.
- [**deepbeepmeep/Wan2GP**](https://github.com/deepbeepmeep/Wan2GP) 🎨 🏠 📦 — A fast AI Video Generator for the GPU Poor. Supports Wan 2.1/2.2, LTX-2, Qwen Image, Hunyuan Video, LTX Video and Flux.
- [**FlexClip**](https://www.flexclip.com/create/app-promo-video.html) 🎬 — Online video maker with templates for app promos and product demos.
- [**Flova AI**](https://www.flova.ai/en/) 🎬 🎞️ — AI animation and video generation platform for creators and filmmakers.
- [**HeyGen Video Agent**](https://app.heygen.com/video-agent) 🎬 — AI avatar and video generation platform for scripts and product demos.
- [**Maestro MCP**](https://github.com/AceDataCloud/MaestroMCP) 🎬 🔌 📦 — Open-source video MCP service integration for producing narrated drafts from a brief and revising earlier results by task ID through the metered Ace Data Cloud API.
- [**Synthesia**](https://www.synthesia.io/pricing) 🎬 — Enterprise AI video creation platform with realistic virtual presenters.
- [**VEED AI Avatars**](https://www.veed.io/ai/avatars) 🎬 — Create branded AI avatar presenter videos in the browser.
- [**yihui-dev/awesome-opus5-5-videos**](https://github.com/yihui-dev/awesome-opus5-5-videos) 🎬 📦 — A growing collection of viral videos made with Claude Opus 5.5 and the prompts behind them. Watch each original next to a live remake on Skillry. Updated regularly.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="ai-image-gen"></a>
### 🎨 AI Image Generation

_Diffusion web studios, ControlNet sketch tools, and prompt galleries for image creation._

- [**DreamStudio**](https://dreamstudio.stability.ai/creations) 🎨 — Official Stability AI web studio for Stable Diffusion image generation.
- [**Lexica**](https://lexica.art/) 🎨 — Stable Diffusion image search engine and prompt inspiration gallery.
- [**Mage.space**](https://www.mage.space/explore) 🎨 — Community platform for generating and exploring AI images and videos.
- [**Perchance AI Image Generator**](https://perchance.org/ai-text-to-image-generator) 🎨 — Free, unlimited browser text-to-image generator with no sign-up.
- [**Scribble Diffusion**](https://scribblediffusion.com/) 🎨 — Turn rough sketches into refined AI-generated images using ControlNet.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="speech-audio-synthesis"></a>
### 🗣️ Speech Synthesis (TTS), STT & Audio

_Open-source TTS, offline voice dictation, Whisper transcription, music generation, and voice agents._

- [**cjpais/Handy**](https://github.com/cjpais/Handy) 🗣️ 🏠 📦 — A free, open source, and extensible speech-to-text application that works completely offline.
- [**facebookresearch/audiocraft**](https://github.com/facebookresearch/audiocraft) 🗣️ 📦 — Audiocraft is a library for audio processing and generation with deep learning. It features the state-of-the-art EnCodec audio compressor / tokenizer, along with MusicGen, a simple and controllable music generation LM with textual and melodic conditioning.
- [**fishaudio/fish-speech**](https://github.com/fishaudio/fish-speech) 🗣️ 📦 — SOTA Open Source TTS.
- [**librosa/librosa**](https://github.com/librosa/librosa) 🗣️ 📦 — Python library for audio and music analysis.
- [**m-bain/whisperX**](https://github.com/m-bain/whisperX) 🗣️ 📦 — WhisperX: Automatic Speech Recognition with Word-level Timestamps (& Diarization).
- [**tornikegomareli/Talkify**](https://github.com/tornikegomareli/Talkify) 🗣️ 🏠 📦 — Lightning-fast, free, local first voice dictation for macOS with on-device transcription.
- [**ZenVoice AI**](https://voice.zenxai.io/) 🗣️ — Autonomous AI voice agents for customer calls and business workflows.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="realtime-ai-avatars"></a>
### 🧑 Real-Time Conversational Avatars & SDKs

_Streaming digital human APIs, bot avatar specs, and real-time audio/video calling SDKs._

- [**DominikScholz/open-bot-avatar**](https://github.com/DominikScholz/open-bot-avatar) 🧑 📦 — A JSON spec and renderer for interactive agent avatars.
- [**Duix**](https://www.duix.com/) 🧑 — Conversational AI platform with real-time synchronized face and voice.
- [**LiveAvatar**](https://www.liveavatar.com/) 🧑 — Lifelike real-time streaming avatar API for conversational AI agents.
- [**Tavus**](https://www.tavus.io/) 🧑 — Conversational real-time AI video and digital human replica platform.
- [**ZEGOCLOUD Video Call SDK**](https://www.zegocloud.com/product/video-call) 🧑 — Real-time audio/video calling SDK and API for web, mobile, and AI agents.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

Follow these steps to work with the collection locally, validate edits, or build downstream tools from `data/resources.json`.

### Prerequisites

- **Python 3.9+** (standard library only — zero third-party packages required)
- **Git** (optional: `jq` for ad-hoc CLI filtering)

### Installation

1. Clone the repository:
   ```sh
   git clone https://github.com/aswin402/awesome-code-video.git
   cd awesome-code-video
   ```
2. Verify the dataset and generated documentation:
   ```sh
   python3 scripts/generate_readme.py --check
   ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

### Regenerating Documentation

After adding or updating entries in `data/resources.json`, run:

```sh
python3 scripts/generate_readme.py
```

This validates every URL, category, and tag, sorts entries alphabetically, and updates `README.md`, `docs/SCHEMA.md`, and `docs/ARCHITECTURE.md`.

### Querying `data/resources.json`

```sh
# Filter entries in the 'programmatic-video' category with jq
jq '.items[] | select(.category == "programmatic-video") | {name, url}' data/resources.json

# Find all entries tagged 'video'
jq '.items[] | select(.tags | index("video")) | .name' data/resources.json
```

_For the complete schema specification and programmatic integration examples, see [docs/SCHEMA.md](docs/SCHEMA.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)._

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ARCHITECTURE -->
## Architecture

```text
awesome-code-video/
├── data/resources.json            # Single source of truth (metadata, legend, categories, items)
├── scripts/generate_readme.py     # Zero-dependency validator + README/docs generator
├── docs/
│   ├── ARCHITECTURE.md            # System design, CI pipeline, programmatic consumption & troubleshooting
│   └── SCHEMA.md                  # Full JSON schema, category IDs, tag reference & validation rules
├── images/logo.svg                # Repository hero emblem
├── .github/
│   ├── ISSUE_TEMPLATE/            # Submit Resource & Dead Link issue templates
│   ├── PULL_REQUEST_TEMPLATE.md   # Contributor PR checklist
│   └── workflows/                 # PR validation (validate.yml) & weekly link checks (links.yml)
├── CONTRIBUTING.md                # Contribution guidelines
├── LICENSE                        # CC0 1.0 Universal
└── README.md                      # Auto-generated curated directory
```

```text
data/resources.json ──▶ scripts/generate_readme.py ──▶ README.md + docs/*.md ──▶ GitHub Actions CI
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Structured JSON dataset (`data/resources.json`) with automated generator
- [x] Automated PR schema/sync validation & weekly `lychee` dead-link checking
- [x] Complete `docs/SCHEMA.md` and `docs/ARCHITECTURE.md` documentation
- [ ] Searchable static web directory powered directly by `data/resources.json`
- [ ] Lightweight MCP server exposing curated search to AI coding agents

See the [open issues](https://github.com/aswin402/awesome-code-video/issues) for proposed additions and dead-link reports.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are what keep curated collections fresh and valuable. Any high-signal additions or dead-link fixes are **greatly appreciated** — please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b add/resource-name`)
3. Add your entry to `data/resources.json` and run `python3 scripts/generate_readme.py`
4. Verify everything passes (`python3 scripts/generate_readme.py --check`)
5. Commit your Changes (`git commit -m 'Add resource-name'`)
6. Push to the Branch (`git push origin add/resource-name`)
7. Open a Pull Request

### Top contributors:

<a href="https://github.com/aswin402/awesome-code-video/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=aswin402/awesome-code-video" alt="contrib.rocks image" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the **CC0 1.0 Universal** license. See [`LICENSE`](LICENSE) for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Maintained by **[@aswin402](https://github.com/aswin402)**

Project Link: [https://github.com/aswin402/awesome-code-video](https://github.com/aswin402/awesome-code-video)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* Inspired by the visual legend & curation format of [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
* README layout powered by [othneildrew/Best-README-Template](https://github.com/othneildrew/Best-README-Template)
* Link health checking powered by [lycheeverse/lychee](https://github.com/lycheeverse/lychee)
* Badges provided by [Shields.io](https://shields.io) and [Awesome](https://awesome.re)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[awesome-shield]: https://awesome.re/badge-flat2.svg
[awesome-url]: https://awesome.re
[contributors-shield]: https://img.shields.io/github/contributors/aswin402/awesome-code-video.svg?style=for-the-badge
[contributors-url]: https://github.com/aswin402/awesome-code-video/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/aswin402/awesome-code-video.svg?style=for-the-badge
[forks-url]: https://github.com/aswin402/awesome-code-video/network/members
[stars-shield]: https://img.shields.io/github/stars/aswin402/awesome-code-video.svg?style=for-the-badge
[stars-url]: https://github.com/aswin402/awesome-code-video/stargazers
[issues-shield]: https://img.shields.io/github/issues/aswin402/awesome-code-video.svg?style=for-the-badge
[issues-url]: https://github.com/aswin402/awesome-code-video/issues
[license-shield]: https://img.shields.io/github/license/aswin402/awesome-code-video.svg?style=for-the-badge
[license-url]: https://github.com/aswin402/awesome-code-video/blob/main/LICENSE
[json-shield]: https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white
[json-url]: https://www.json.org/
[python-shield]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[python-url]: https://www.python.org/
[gha-shield]: https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white
[gha-url]: https://github.com/features/actions
[md-shield]: https://img.shields.io/badge/Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white
[md-url]: https://www.markdownguide.org/
