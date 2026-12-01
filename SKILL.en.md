---
name: concat
description: "Free, open-source video editor that runs fully locally, with a built-in MCP server that lets an AI agent create projects, import media, cut, add titles and captions, keyframe, apply effects and export. Use it when the user asks to edit a video, cut clips, add captions, make a Short/Reel, or join clips together."
---

# Concat skill — video editing over MCP

> **Original author:** jub0t — original repository: https://github.com/jub0t/Concat
> **Licence:** GNU AGPL v3 (a copyleft licence — any derivative of this translation stays under AGPL v3 itself; the full text is in `LICENSE` and at https://www.gnu.org/licenses/agpl-3.0.html)
> **Note:** this is a community translation and rewording, not affiliated with or endorsed by the original author. The program itself is by jub0t and the Concat team.

## What this is

Concat is a free, open-source video editor for macOS, Windows, Linux and Android. It covers what most edits need: auto-captions, voice isolation, text-to-speech, background removal, animations and keyframes, effects and titles, multi-track cutting, and export up to 4K. With none of the catches: no watermark, no account, no subscription, no upload. Everything runs on your machine, and your footage never leaves your disk.

Inside the app ships an MCP server: any AI agent — Claude Code, Claude Desktop, or any other MCP client — starts it with the single command `concat --mcp` and can then create projects, import media, cut, add titles and captions, keyframe, apply effects, look at frames and export, with the same edit commands the window uses. Nothing extra to install.

**Good for:** TikTok, Reels and Shorts, YouTube videos, tutorials and screen recordings, podcast clips.

## Installation (verified steps — version 0.2.13, checked 1 December 2026)

The only two official routes:

1. **The website** https://concatapp.com/ hands you the right build for your machine. Start here.
2. **GitHub Releases** https://github.com/jub0t/Concat/releases has every build for every platform, with installers, packages and SHA-256 checksums in `SHA256SUMS`.

**Platforms:**

| Platform | Builds |
| --- | --- |
| Windows | x86_64: a setup file and an `.msi`. If SmartScreen stops an unsigned build: **More info** › **Run anyway** |
| macOS | Intel and Apple silicon `.dmg`. If macOS refuses to open an unsigned build: `xattr -dr com.apple.quarantine /Applications/Concat.app` |
| Linux | x86_64 and ARM: `.deb`, `.rpm`, AppImage and an Arch package. There is also a community Flatpak on Flatpark that wraps the `.deb` of each release |
| Android | Phones and tablets (`.apk`) |

**On Linux (tested):** the official 0.2.13 AppImage is `Concat-0.2.13-x86_64.AppImage`, downloaded from:

```
https://github.com/jub0t/Concat/releases/download/v0.2.13/Concat-0.2.13-x86_64.AppImage
```

Verify the checksum before running it (from the `SHA256SUMS` file on the same release page). The checksum verified on 1 December 2026:

```
30457e72486771a0498b440fdd2068ee8a6898c24c82edb3d787b38be46d39c9  Concat-0.2.13-x86_64.AppImage
```

```sh
sha256sum Concat-0.2.13-x86_64.AppImage   # compare the output with the checksum above
chmod +x Concat-0.2.13-x86_64.AppImage
./Concat-0.2.13-x86_64.AppImage --version  # prints: concat 0.2.13
```

If your machine has no FUSE, extract the AppImage contents and run the extracted binary:

```sh
./Concat-0.2.13-x86_64.AppImage --appimage-extract
./squashfs-root/usr/bin/concat --version
```

**System requirements and optional model sizes:** https://concatapp.com/guides/system-requirements.

**A note on the release:** Concat is in beta: it works, and it still has edges. If you find a fault, report it at https://github.com/jub0t/Concat/issues. When upgrading to 0.2.13, note that projects are converted the first time you open them, and the original file stays in the project folder as `concat.earlier.json`.

**Building from source (developers only):** needs Rust 1.93 or newer, the FFmpeg 7+ development libraries, cmake and a C++ compiler. Then:

```sh
cd src
cargo run -p concat          # the editor window
cargo build --profile app -p concat   # the shipping binary
```

## Setting up MCP

Point your client at the Concat binary with the one argument `--mcp`.

| System | Command |
| --- | --- |
| macOS | `/Applications/Concat.app/Contents/MacOS/concat` |
| Windows (installed for you) | `%LOCALAPPDATA%\Programs\Concat\concat.exe` |
| Windows (installed for everyone, or the .msi) | `C:\Program Files\Concat\concat.exe` |
| Linux (.deb, .rpm, Arch) | `/usr/bin/concat` |
| Linux (AppImage) | the `.AppImage` file itself |

**Claude Code:**

```sh
claude mcp add concat -- /Applications/Concat.app/Contents/MacOS/concat --mcp
```

**Claude Desktop** (Settings > Developer > Edit Config, `claude_desktop_config.json`), and most other clients, which take the same shape:

```json
{
  "mcpServers": {
    "concat": {
      "command": "/Applications/Concat.app/Contents/MacOS/concat",
      "args": ["--mcp"]
    }
  }
}
```

On Windows, write the path with doubled backslashes in JSON: `"C:\\Program Files\\Concat\\concat.exe"`.

## How it reaches Concat

`concat --mcp` works one of two ways, and the `concat_version` tool says which (`mcp.mode`):

- **Through the window** (`window`). When Concat is open with **Settings > Automation > Scripts and apps** on, the window writes where its server is, and its token, to `automation.json` in Concat's config folder (readable only by you). The MCP server finds it and goes through the window's server. This is the safer way while you are editing: the agent cannot open the project you have on screen and save over it, and exports take turns with yours.
- **On its own** (`headless`). Otherwise the MCP server runs Concat's engine itself, with no window. Nothing has to be open. Every Concat process locks the project folders it has open (`concat.lock`, let go on close or when the process dies), so a project open in the window is refused here with a note to turn on Automation and use `--mcp window`, and the window refuses a project an agent has open.

Choose explicitly with `--mcp window` (fail rather than run on its own) or `--mcp headless`; the default is `--mcp auto`. To reach a server elsewhere, set `CONCAT_API_ADDRESS` (e.g. `127.0.0.1:7420`) and `CONCAT_API_TOKEN` in the client's `env` for the server.

Either way the agent writes files — projects, exports, frames — only under your home folder. Set `CONCAT_MCP_ROOTS` (a path list, `:`-separated, `;` on Windows) to allow other folders in headless mode.

The agent edits projects of its own; it does not edit the project open in the window while you watch. That ("live mode") is planned in [#337](https://github.com/jub0t/Concat/issues/337).

## What the agent can do

Tools are named for what they do, and their argument schemas are generated from the Concat API's own types, so they carry the same limits and descriptions the engine does.

| Area | Tools |
| --- | --- |
| Projects | `project_list`, `project_create`, `project_open`, `project_save`, `project_close`, `project_set_video` |
| Reading | `timeline_read` (compact: lanes, clips in time order, media, ids), `project_get` (everything), `concat_version` |
| Media | `media_probe`, `media_import` |
| Editing | `clip_add`, `clips_add_sequence`, `clip_trim`, `clips_split`, `clips_move`, `clips_move_to_new_lane`, `clips_remove`, `clip_update`, `clip_transform`, `clip_speed`, `clip_frame`, `track_add`, `timeline_linkage` |
| Picture | `clip_masks`, `mask_key_set`, `clip_stabilize`, `timeline_background` |
| Titles and captions | `title_add`, `shapes_list` (the Stickers cards and the style each places), `title_style_words` (some words in another colour, weight, size...), `title_clear_word_styles`, `captions_add` (on a caption lane of their own; restyle them all with `edit_apply` and `setCaptionLook`) |
| Keyframes and effects | `keyframe_set`, `keyframe_clear`, `effects_list`, `effect_layer_add`, `effect_key_set` |
| Anything else | `edit_apply` (any edit command, or a batch of them as one undo step), `edit_undo`, `edit_redo` |
| Templates | `template_list`, `template_instantiate` |
| Export | `export_start`, `export_status`, `export_wait` (with progress), `export_cancel` |
| Looking | `preview_frame` (the composited frame as an image), `project_cover` (the project's cover as a PNG), `clips_bounds` (where each title and shape is drawn) |

Edits stay in memory until `project_save`, as in the window. Times are seconds; a keyframe's position is a fraction of its clip (0 to 1); sizes and offsets are fractions of the frame.

## Typical workflow (tested)

1. Check the version and mode first: call `concat_version` — its reply names the mode (`mcp.mode`: `window` or `headless`) and the capabilities.
2. Create a project: `project_create` with a location, a name and the video frame (e.g. 1280×720 at 30 fps). It returns the project folder path; pass that path (`path`) to every later tool.
3. Import media: `media_import` for each file. Take the media id from the `createdId` field of the reply specifically — do not collect ids from the whole document (timeline and track ids such as `tl1` and `t5` are not media ids and the server refuses them).
4. Sequence the clips: `clips_add_sequence` with the media ids in order, starting at second 0.
5. Add a title: `title_add` with the title text (Arabic works), its start and its duration.
6. Save: `project_save`.
7. Export: `export_start` with the output file path, then `export_wait` with the job name until it finishes (`state: done`).
8. Verify the exported file yourself (duration, dimensions, codec) before saying "done".

## Protocol

MCP over stdio, newline-delimited JSON-RPC 2.0. Both protocol eras are served: the `initialize` handshake (2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05) and the per-request `_meta` of 2026-07-28 with `server/discover`. `ping`, `tools/list`, `tools/call`, progress notifications for `export_wait`, and `notifications/cancelled` are supported. Standard output carries only protocol; the server logs to standard error.

For scripts that do not speak MCP, the same API is served as JSON-RPC lines on a socket from Settings > Automation; see [the developer docs](https://concatapp.com/docs).

## Tested limits you should know

- The built-in `--smoke-export <CLIP>` needs a window (it fails with no display: "neither WAYLAND_DISPLAY nor WAYLAND_SOCKET nor DISPLAY is set") — the headless test route is MCP in headless mode, not this command.
- Headless export needs a software renderer: on a machine with no graphics card, install the Mesa Vulkan drivers (the `mesa-vulkan-drivers` package on Ubuntu, which provides `lvp_icd.json`, i.e. lavapipe), or the export fails with "no GPU or software renderer is available to draw with".
- There is no `--help` flag; run `concat --version` for the version, and run `concat` with no arguments to see the usage line.
- Full test results (1 December 2026): see `README.md` in this repository.

## Safety rules

- Install and run only official builds from the website or the releases page, and verify the SHA-256 checksum first.
- The agent writes only under the home folder unless you explicitly set `CONCAT_MCP_ROOTS`.
- Never save over a project open in the window; use `window` mode with Automation on if you want to work near an open project.
- Review the exported file before publishing it; a successful export does not mean the content is right.
