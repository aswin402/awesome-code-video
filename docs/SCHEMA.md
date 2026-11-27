# Awesome Code Video — Data Schema

This document specifies the structure and validation rules enforced on [`data/resources.json`](../data/resources.json) by [`scripts/generate_readme.py`](../scripts/generate_readme.py).

## Top-Level Structure

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `title` | `string` | Yes | Human-readable collection title rendered in the hero block. |
| `repo_name` | `string` | Yes | GitHub repository slug. |
| `github_user` | `string` | Yes | GitHub owner username used for shields and links. |
| `tagline` | `string` | Yes | One-sentence summary of the collection. |
| `about` | `string` | Yes | Markdown overview rendered under **About The Project**. |
| `legend` | `LegendEntry[]` | Yes | Ordered list of inline tag definitions (`key`, `emoji`, `label`). |
| `categories` | `Category[]` | Yes | Ordered list of category definitions (`id`, `title`, `emoji`, `description`). |
| `items` | `ResourceItem[]` | Yes | All curated resources in this collection. |
| `sister_repos` | `[string, string][]` | No | Related repositories shown under **Related Collections**. |

## Resource Item Fields

| Field | Type | Required | Rules |
| :--- | :--- | :---: | :--- |
| `name` | `string` | Yes | Concise display name (or `owner/repo` for GitHub repositories). |
| `url` | `string` | Yes | Valid `http://` or `https://` URL, unique across the collection, no tracking params (`utm_*`, `srsltid`, etc.). |
| `description` | `string` | Yes | Single-sentence factual description without promotional hype or invite links. |
| `category` | `string` | Yes | Must match one of the `Category ID` values listed below. |
| `tags` | `string[]` | No | Zero or more keys from the **Allowed Tags** table below. |

### Example Entry

```json
{
  "name": "calesthio/OpenMontage",
  "url": "https://github.com/calesthio/OpenMontage",
  "description": "World's first open-source, agentic video production system. 12 pipelines, 52 tools, 500+ agent skills. Turn your AI coding assistant into a full video production studio.",
  "category": "programmatic-video",
  "tags": [
    "oss",
    "video"
  ]
}
```

## Allowed Categories

| Category ID | Emoji | Title | Current Count |
| :--- | :---: | :--- | ---: |
| `programmatic-video` | 🎬 | Programmatic Video Frameworks | 8 |
| `motion-math-engines` | 🎞️ | Motion Graphics, Math & 3D Video Engines | 7 |
| `video-motion-skills` | 🧩 | Video & Motion Agent Skills | 10 |
| `ai-video-studios` | 🎥 | AI Video & Avatar Studios | 8 |
| `ai-image-gen` | 🎨 | AI Image Generation | 5 |
| `speech-audio-synthesis` | 🗣️ | Speech Synthesis (TTS), STT & Audio | 7 |
| `realtime-ai-avatars` | 🧑 | Real-Time Conversational Avatars & SDKs | 5 |

## Allowed Tags (`legend`)

| Key | Badge | Meaning |
| :--- | :---: | :--- |
| `video` | 🎬 | Video engine / generator |
| `motion` | 🎞️ | Motion graphics & animation |
| `voice` | 🗣️ | Speech / TTS / STT / Audio |
| `avatar` | 🧑 | Real-time AI avatar |
| `image` | 🎨 | AI image generation |
| `skill` | 🧩 | AI coding agent skill |
| `mcp` | 🔌 | MCP server support |
| `local` | 🏠 | Local / offline / self-hosted |
| `oss` | 📦 | Open source repository |

## Automated Validation Rules

Running `python3 scripts/generate_readme.py --check` verifies:

1. All required top-level and per-item fields are present and non-empty.
2. Every `url` uses `http`/`https` with a valid host and zero forbidden tracking query parameters (`utm_*`, `srsltid`, `login-source`, etc.).
3. No duplicate URLs exist (normalized by lowercase host, trimmed trailing slash, and query string).
4. Every `category` exists in `categories` and every tag in `tags` exists in `legend`.
5. `README.md`, `docs/SCHEMA.md`, and `docs/ARCHITECTURE.md` match the exact output generated from `data/resources.json`.
