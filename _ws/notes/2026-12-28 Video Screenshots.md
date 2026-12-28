---
Type: info
Date Created: 2026-12-28
Last Updated: 2026-12-28
---
# Video Screenshots

`Feature · Size: medium · Rigor: normal, high if it becomes a pull request`. Nothing is built yet.

## What fg asked

> The single most valuable thing for me would be the ability while watching a website with video (youtube.com, vumedi.com mostly), is to have a screenshot button that captures the current image frame in high resolution and also places that adjacent to the transcription or where the cursor is. I would want this to work in both the "Reading view" and "Open in page" views (the latter puts the extensions window on the right side of the screen so I can continue to work on the page and read without losing the extension's window). The tricky part then is getting images to come along with the note to the vault and linking properly afterwards.

**Done means:** in both views, on YouTube and VuMedi, one button puts the current frame at the video's own resolution beside the matching transcript line or at the cursor, and the saved note shows it in Obsidian.

## What was tested (2026-12-28, Chrome)

| | YouTube page | VuMedi page |
|---|---|---|
| The page lets us read the frame | Yes, 2560×1440 | Yes |
| Copy protection | None on the video tried | None on the video tried |
| Quality | Up to 2160p offered | 768×432 playing, 1280×720 offered |
| Transcript | Clipper Plus reads it (from the code) | English captions exist, but only inside VuMedi's own player (Video.js). Clipper Plus looks at the browser's caption list, which is empty |

One 1440p frame of a cartoon was 170 KB as JPEG and 1,074 KB as PNG. Forcing VuMedi to 720p was tried once and hadn't switched after 5 seconds.

**Probes, in a throwaway Chrome 159 profile with a made-up vault:**

- **Chrome can remember the folder permission.** After "Allow on every visit", the extension's background worker still wrote files after a browser restart, with none of its pages open. A plain "Allow" ends when the last extension page closes. "Allow on every visit" wasn't offered at first: it came on the third visit in our test, after a visit that had ended with access granted.
- **Chrome refuses some folders,** `AppData` among them.
- **Reader view's YouTube player can be reached.** It's an embedded player in its own frame. After a click it played at 1280×720 and offered up to 2160p. Autoplay stalled, and it stalled in the same embed on a plain page too, so that isn't Reader view's fault.

**Not tested:** whether Reader view keeps VuMedi's video at all.

## What fg decided (2026-12-28)

1. **Where a screenshot lands:** a click puts it under the transcript line being spoken, and Shift+click puts it at the cursor. With no transcript, it always goes at the cursor.
2. **Vault access:** yes, the extension may have write access to the vault folder. We told him it will only add new image files, and never change or delete anything.

## What we added

- **Capture:** draw the video's current frame, not the screen, so controls and captions stay out of it. Show the size after each capture.
- **Images into the vault:** fg gives the extension access to the vault folder once, in Settings. On save it writes each image to `_img/` beside the note, which is where Obsidian's own setting (`./_img`) puts attachments. The `obsidian://` link that creates the note can't carry files.
- **Link:** `![[<title> <date> 00-12-34.jpg]]`. A unique name keeps working if the note moves.
- **Images are written when the note is saved,** so an abandoned clip leaves nothing behind.

| Other way in | Why not |
|---|---|
| Through the Downloads folder | Chrome can't save outside it, so every image needs moving |
| Through the Windows engine | Needs the installer on every machine, and doesn't run on the Mac |
| An Obsidian plugin that accepts files | One more plugin and key to keep up |
| Inside the note's text | Works with no setup, but makes notes huge. Possible fallback |

**Already exists:** the Media Extended plugin plays video inside Obsidian and takes timestamped screenshots. It's closed source, and it means watching in Obsidian instead of the browser.

## Order of work

1. ~~Probe the folder permission and Reader view's YouTube player.~~ Done.
2. YouTube in Open in page, from button to image in a test vault.
3. The same in Reader view.
4. VuMedi, with its captions read into the transcript.
