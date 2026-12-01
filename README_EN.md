# Concat skill — a free, open-source video editor that works with an AI agent

> **Important:** this is a third-party skill. Review it yourself before installing, install the program only from its official sources (the website or the releases page), and verify the SHA-256 checksum before running it.

## What does this skill do?

Concat is a free, open-source video editor that runs fully locally on your machine: cutting, joining, titles, captions, effects, keyframes, and export up to 4K — no watermark, no account, no subscription, no uploading your files to any server.

What makes it an AI-agent skill is the MCP server built into the app: the agent starts it with one command (`concat --mcp`) and can then create projects, import clips, cut, add titles and captions, and export, using the same edit commands as the window. The two skill files in this repository (`SKILL.ar.md` in Arabic and `SKILL.en.md` in English) explain all of that to the agent step by step.

## Why it helps the Arab user

- **A genuinely free alternative to paid editors** such as CapCut: no subscription, no watermark, no export limits.
- **Arabic is supported**: Arabic titles and captions, with ready-made text presets for Arabic among other languages.
- **Make Shorts, Reels and TikTok clips** right from your machine, asking the agent in plain words: "join these two clips, add an Arabic title, and export".
- **Full privacy**: everything is local; your footage never leaves your disk, and the models (for captions and text-to-speech) download once and then work offline.
- **Runs on Windows, macOS, Linux and Android**, and supports 27 languages.

## Installation (verified steps — version 0.2.13, checked 1 December 2026)

1. Download Concat from its official website https://concatapp.com/ (it hands you the build for your machine), or from the official releases page https://github.com/jub0t/Concat/releases.
2. **On Linux (tested):** the official AppImage is `Concat-0.2.13-x86_64.AppImage`:
   ```
   https://github.com/jub0t/Concat/releases/download/v0.2.13/Concat-0.2.13-x86_64.AppImage
   ```
3. Verify the checksum before running it (from the `SHA256SUMS` file on the same release page). The verified checksum:
   ```
   30457e72486771a0498b440fdd2068ee8a6898c24c82edb3d787b38be46d39c9  Concat-0.2.13-x86_64.AppImage
   ```
   ```sh
   sha256sum Concat-0.2.13-x86_64.AppImage
   chmod +x Concat-0.2.13-x86_64.AppImage
   ./Concat-0.2.13-x86_64.AppImage --version   # prints: concat 0.2.13
   ```
   If your machine has no FUSE: `./Concat-0.2.13-x86_64.AppImage --appimage-extract`, then run `./squashfs-root/usr/bin/concat --version`.
4. Enable the MCP server by adding this to your client configuration (Claude Code example):
   ```sh
   claude mcp add concat -- /Applications/Concat.app/Contents/MacOS/concat --mcp
   ```
   (On Linux with packages the path is `/usr/bin/concat`; with an AppImage it is the `.AppImage` file itself. Full details are in `SKILL.en.md`.)
5. Put the matching skill file (`SKILL.ar.md` or `SKILL.en.md`) in your agent's skills folder, or paste its contents into a conversation with the agent.

**Notes:**
- On a machine with no graphics card, headless export needs a software renderer: the `mesa-vulkan-drivers` package on Ubuntu (provides lavapipe).
- Concat is in beta: it works, and it still has edges. Upgrading to 0.2.13 converts projects on first open; the original file stays as `concat.earlier.json`.
- There is no `--help` flag; use `concat --version` for the version.

## Test results (1 December 2026 — isolated environment: Ubuntu 24.04.5 x86_64, no graphics card, no display)

The official AppImage was downloaded from the releases page only, and its SHA-256 matched `SHA256SUMS`. Then:

| Test | Result |
| --- | --- |
| `concat --version` | ✅ `concat 0.2.13` |
| `--help` | Not present; the usage line shows when run with no arguments |
| `--schema` | ✅ prints the full JSON schema of the API |
| `--smoke-export` with no display | ❌ fails because it needs a window (no DISPLAY) — the headless test route is MCP in headless mode |
| MCP handshake in headless mode | ✅ succeeded; `concat_version` reports `mode: headless` and `apiVersion: 0.2`; `tools/list` shows 50 tools |
| Create a 1280×720 project at 30 fps | ✅ `project_create` |
| Import two clips (red/blue, 2 s each, generated with ffmpeg) | ✅ ids `m6` and `m7` via the `createdId` field |
| Sequence the clips + an Arabic title | ✅ `clips_add_sequence`, then `title_add` with the text "اختبار عربي" |
| Save, then export | ✅ `export_start` (job `j1`), then `export_wait` until `state: done` — 120 frames |
| Inspect the exported file | ✅ `export.mp4`: 1280×720, H.264 + AAC, duration 4.000 s, 109,910 bytes; pixel checks confirmed red in the first seconds, then blue |

**Two honest notes from the test:**
- On the first attempt, my own test script made a mistake (it collected the timeline id `tl1` thinking it was a media id, so the server refused the sequence). The script was fixed to take the media id from the `createdId` field specifically, and the success above comes from the corrected run. That rule is written into both skill files.
- Export with no graphics card needed a trial install of the `mesa-vulkan-drivers` package (lavapipe); before that, export failed with "no GPU or software renderer is available". The trial package was removed after the test.

## Attribution and licence

- **Original author:** jub0t — original repository: https://github.com/jub0t/Concat (about 23,700 stars on 1 December 2026).
- **Program licence:** GNU AGPL v3 — the full text is in `LICENSE` and at https://www.gnu.org/licenses/agpl-3.0.html. Translation is permitted, but any derivative of it stays under AGPL v3 itself.
- **The skill files here** are a community translation and rewording, not affiliated with or endorsed by the original author.

## Video: how to download the skill

An upcoming tutorial video (~60 seconds) explains the installation from zero to the first successful export of a short clip — **its link will be added here on publication**. The ready-made video brief is in `VIDEO_BRIEF.md`.

## Files in this repository

| File | Contents |
| --- | --- |
| `SKILL.ar.md` | The full skill in Arabic (from the MCP document and the install steps) |
| `SKILL.en.md` | The same skill in English, with the same instructions and commands |
| `README.md` | The Arabic version of this file |
| `README_EN.md` | This file (English) |
| `LICENSE` | The full text of the GNU AGPL v3 licence |
| `VIDEO_BRIEF.md` | Ready-made brief for the ~60-second intro video |
