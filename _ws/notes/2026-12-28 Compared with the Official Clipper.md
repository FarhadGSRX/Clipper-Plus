---
Type: info
Date Created: 2026-12-28
Last Updated: 2026-12-28
---
# Compared with the Official Clipper

Clipper Plus 0.1.4 (`8270288`) against [obsidianmd/obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper), up to its 1.8.6 (`048e5ba`, 2026-11-29). Read from the code. Nothing was run. A separate checker went through the claims.

**In short:** Clipper Plus is the official clipper as it stood on 2026-09-22, cut down to Chrome and Edge, with a large video feature added. It's missing two official fixes that matter on Chrome and Edge: page content that can be saved twice, and a settings page that can be slow to open. Bringing in official releases is moderate work each time, and most of the difficulty is in one patched library.

## Where it started

**Official commit `6d56d61`, as `VIDEOMIND_UPSTREAM.md` says.** That commit is 14 commits after the 1.7.1 release, though its version number still reads 1.7.1. Comparing with the 1.7.1 release itself therefore gives a poor match.

| Official version | Identical files, first Clipper Plus commit (284 files) | Identical files, 0.1.4 (272 files) |
|---|---|---|
| 1.7.1 release | 168 | 69 |
| **`6d56d61`** | **208** | **97** |
| 1.8.0 | 204 | 97 |
| 1.8.2 | 204 | 97 |
| 1.8.6 | 200 | 96 |

The 0.1.4 column can't separate `6d56d61` from 1.8.0 to 1.8.2, because Clipper Plus has since edited or removed the files that tell them apart. The first commit can. Of the files that changed between `6d56d61` and 1.8.2, the four that Clipper Plus left alone all match `6d56d61`, and none match 1.8.2.

## What changed in `extension/`

Of the official files, 97 are identical, 129 are changed and 47 are gone. Clipper Plus added 46. The changes look bigger than they are: 36 of the 129 are translations, and 22 of the 85 changed code and style files only lost comments.

**Added**
- **Video to Markdown** (`src/videomind/`, about 3,000 lines plus tests): finds a video on the page and gets its subtitles. The Windows engine turns them into a note, or transcribes the audio. You get an editable result, with progress, cancel and reprocess. **If a video has no subtitles, opening the popup starts transcribing without asking.** If it has some, or they couldn't be read, it asks first.
- **History** in Settings: past video results, with search and delete.
- **Video settings:** Whisper model, speaker labels, batch size and CPU threads.
- **Settings import from the official clipper,** offered by the Windows setup, and a stricter backup that leaves out API keys.
- **A patch to Defuddle,** the library that extracts page content, so YouTube transcripts can be read in more ways (`patches/`).
- **Two browser permissions:** `nativeMessaging`, to reach the engine, and `downloads`.

**Changed**
- **The popup** (`src/core/popup.ts`) is the most rewritten file. Add to Obsidian, copy and save now share one path that reports whether it worked.
- **Quick Clip** uses your default save action, so it can copy or download. The official one always sends to Obsidian. It also waits for the note to be ready, and stops if you've changed tabs.
- **Template and settings storage** is locked while it's written and checked against the browser's size limits.
- **Error messages in the console** no longer include details, which protects privacy but makes bugs harder to trace.

**Removed**
- Firefox and Safari, with the Xcode project, the phone and tablet layouts and the Share button. Chrome and Edge never showed those last two.
- The version, changelog and help rows in Settings.

## What `setup/` adds

All of it is new, and it runs on Windows only. Ordinary web clipping doesn't need it.

- **The engine** (Python, about 4,400 lines): downloads the audio with yt-dlp, transcribes on the CPU with faster-whisper, can label speakers with pyannote, and keeps results in `runtime/`. It runs one video at a time and keeps going when the browser closes.
- **The link to the browser:** a small program that the browser starts to pass requests to the engine. Everything stays inside Windows, and no network port is opened.
- **An installer** that can fetch Python, FFmpeg, Deno, the Visual C++ runtime and the models, register the engine for one extension ID, and start it at sign-in if you say yes.
- **An uninstaller** that deletes the whole project folder.

## Official fixes it's missing

Official has 38 commits after `6d56d61`. Half are for Safari, Firefox, Android or the store release scripts, which don't apply here. Most of the rest are version numbers and Defuddle updates.

| Official change | In Clipper Plus? | Matters on Chrome and Edge? |
|---|---|---|
| Clean up after reading a page (`652c7c5`, 1.8.3). Without it, parts of some pages can appear twice if your template saves the full page HTML (`{{fullHtml}}`) | **No** | Yes |
| Settings opens without waiting for the AI provider list to download (`e5c6a3e`, 1.8.4) | **No** | Yes, on a slow network |
| Defuddle 0.19.13 | Yes, patched | Yes |
| Security updates to dependencies (`5e51801`) | Mostly: DOMPurify is newer than official's, and vitest, undici and serialize-javascript match. The build tool vite is slightly older (8.3.6, official has 8.3.8), and it isn't part of the extension | Yes |
| Open Obsidian from Android browsers, and the Android popup layout | No | No, Clipper Plus is for desktop |
| YouTube buffering in the Reader; right-click items and embedded mode | No | No, Firefox and Safari only |

The first is about 8 lines and would make a good first pull request to Clipper Plus. The second rewrites how the provider list loads (about 230 lines in 3 files), so it's worth taking only if Settings feels slow.

## How hard later official releases will be

**Moderate.** A trial merge of 1.8.6 onto 0.1.4, using `6d56d61` as the shared starting point, gave:

- **16 conflicts by hand, in 8 files:** `interpreter-settings.ts` (4), `background.ts` (3), `package.json` (3), `popup.scss` (2), and one each in `content.ts`, `settings.ts`, `reader.ts` and the manifest. Several are only a deleted comment next to a real change.
- **`package-lock.json`,** which gets regenerated, not merged.
- **4 files Clipper Plus deleted,** which stay deleted.

What makes it harder than the count suggests:

1. **Defuddle.** Official updated this library 7 times between `6d56d61` and 1.8.6. Clipper Plus is tied to one exact version with its own edits on top, so every update means redoing those edits.
2. **Git can't help by itself.** With no shared history, we have to give it the starting point each time and record the new one afterwards.
3. **The popup.** 1.8.6 barely touches it. A release that reworks it would be hard to merge.

**My pick:** don't merge whole official releases. Take the fixes we want one at a time, and leave larger updates to Clipper Plus's author, so our fork stays close to it. The commands are in [[Code/Clipper-Plus/_ws/dev/Build and Merge|Build and Merge]].

## Before a pull request

- GitHub lists no pull requests or issues on Clipper Plus, open or closed (2026-12-28), so we don't know how its author handles them. A small first one would show us.
- A pull request from this fork can only go to Clipper Plus. A feature that belongs in the official clipper needs a separate fork of that repo.
