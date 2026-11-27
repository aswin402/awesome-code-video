# Contributing to Awesome Code Video

Thanks for helping keep **Awesome Code Video** high-signal and up to date!

## Quality Guidelines

- **Focused scope:** Submit programmatic video engines, motion/video AI coding agent skills, generative video/image tools, audio/speech synthesis, or real-time AI avatar frameworks.
- **No duplicates:** Check `data/resources.json` before submitting.
- **Clean URLs:** Strip all `utm_*`, `ref`, or tracking query parameters.
- **Accurate tags:** Use only tags defined in the `legend` section of `data/resources.json` (`video`, `motion`, `voice`, `avatar`, `image`, `skill`, `mcp`, `local`, `oss`).

## How to Add a Resource

1. Edit `data/resources.json` and append your entry to the `items` array:
   ```json
   {
     "name": "owner/video-tool",
     "url": "https://github.com/owner/video-tool",
     "description": "Concise one-line summary of the video or audio tool.",
     "category": "programmatic-video",
     "tags": ["video", "motion", "local", "oss"]
   }
   ```
2. Regenerate `README.md` and `docs/` (validates schema against [`docs/SCHEMA.md`](docs/SCHEMA.md) and sorts entries alphabetically):
   ```sh
   python3 scripts/generate_readme.py
   ```
3. Verify CI parity across `README.md` and `docs/*.md`:
   ```sh
   python3 scripts/generate_readme.py --check
   ```
4. Open a Pull Request using the PR template!
