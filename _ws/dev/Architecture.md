---
Type: info
Date Created: 2026-12-28
Last Updated: 2026-12-28
---
# Architecture

How upstream's 0.1.4 is put together: a first read, not a full audit. What differs from the official clipper is in [[Code/Clipper-Plus/_ws/notes/2026-12-28 Compared with the Official Clipper|Compared with the Official Clipper]].

## The extension (`extension/`)

| Path | What it does |
|---|---|
| `src/content-loader.ts` | The only script on every page. It's small, and `background.ts` injects `content.ts` when it's needed |
| `src/content.ts` | Reads the page: Defuddle extracts the content, and the video modules get subtitles |
| `src/background.ts` | The service worker: messages, menus, shortcuts, script injection, and the bridge to the engine |
| `src/core/popup.ts` | The clipping window: fills the template, then sends to Obsidian, copies or saves |
| `src/core/settings.ts` + `src/managers/` | The settings page, one manager per section, and template storage |
| `src/core/highlights.ts`, `src/utils/highlighter*.ts` | Highlights |
| `src/core/reader-view.ts`, `src/utils/reader*.ts` | Reader mode |
| `src/utils/template-compiler.ts`, `resolver.ts`, `variables/` | Templates. The language and most filters come from the `knap` package |
| `src/utils/obsidian-note-creator.ts` | Builds the `obsidian://` link that creates the note |
| `src/utils/settings-storage.ts`, `settings-backup.ts`, `settings-migration.ts` | **Clipper Plus:** locking, backup and import of settings |
| `src/videomind/` | **Clipper Plus:** everything for video, listed below |
| `src/api.ts`, `src/cli.ts` | The inherited clipping library and command line tool. Built separately |
| `src/_locales/` | Translations. English, Chinese and Japanese also have the video text in `src/videomind/i18n.ts` |
| `patches/` | The Defuddle patch, applied by `npm ci` |

**In `src/videomind/`:** `video-input.ts` recognises video pages, `subtitle-acquisition.ts` and `source-captions.ts` get the subtitles, `popup.ts` runs the video side of the popup, `background.ts` is the bridge to the engine, `protocol.ts` lists the messages, `obsidian.ts` writes the finished note, and `history-settings.ts` and `video-processing-settings.ts` are the settings sections.

## The engine (`setup/`)

| Path | What it does |
|---|---|
| `start_engine.bat` → `bootstrap.ps1` → `main.py` | The installer. **Ask fg before running it** |
| `engine/videomind/native_host.py` | Started by the browser for each request. Passes it on and exits |
| `engine/videomind/ipc.py`, `server.py`, `api.py` | The named pipe, the engine process, and its commands |
| `engine/videomind/jobs.py`, `workflow.py` | One task at a time: download, transcribe, label speakers, write the result |
| `engine/videomind/downloader.py`, `transcription.py`, `speaker_diarize.py`, `get_result.py` | Those steps: yt-dlp, faster-whisper, pyannote, and putting the text together |
| `engine/videomind/completed_store.py` | Saved results and history |
| `uninstall*.ps1`, `uninstall.bat` | **Never run here.** They delete the project folder |

## How a clip flows

1. **Web page:** the popup asks `content.ts` for the page, fills the template, and hands the note to Obsidian.
2. **Video:** `content.ts` looks for subtitles as well. Every video result then goes through the engine: popup → `background.ts` → native host → pipe → engine, either to format the subtitles you kept or to transcribe. With no subtitles, transcription starts as soon as the popup opens. The popup asks for progress until the Markdown is ready.

## Good to know before changing it

- **The extension and the engine share a protocol** (`protocol.ts` and `contracts.py`, version 2). Change both together.
- **New text needs translations,** and upstream wants the English and Chinese docs updated together.
- **Put new code in new files.** `popup.ts` and `content.ts` are where merges from upstream will hurt.
- **The extension ID matters.** The engine accepts one ID, so a second copy of the extension, loaded from another folder, can't reach it without running Setup again.
