---
name: yt-dlp-clip
description: >
  AUTO MODE: run /yt-dlp-clip auto to download all rows queued in Notion (https://www.notion.so/d0dd2a8b41264632803aa41d5870a57b).
  Extract short video clips from long YouTube videos (or any yt-dlp-supported URL) using
  yt-dlp and FFmpeg. Usage: /yt-dlp-clip <URL> <start>-<end> <EnemyName> <clip_name>.
  Example: /yt-dlp-clip https://youtu.be/abc 01:14:20-01:14:32 Gestral slash_attack.
  Saves to C:\Organized Files\Working\Agent\Animation Reference Agent\<EnemyName>\<clip_name>.
  Timestamp formats: HH:MM:SS, MM:SS, or raw seconds. Multiple time ranges supported.
  Use this skill whenever the user wants to download only a fraction or segment of a video,
  grab animation references, rip a specific scene, extract tutorial timestamps, save a clip
  by start/end time, or avoid downloading a full-length video. Trigger on phrases like
  "download only part of", "grab a clip", "extract timestamps", "save animation reference",
  "just the section from X to Y", or any workflow involving yt-dlp + time ranges.
  Always use this skill when the user is downloading video segments.
---

# yt-dlp Clip Extractor

Surgical clip extraction from long videos. Runs the download automatically — no manual copy-paste.

## Argument Format

```
/yt-dlp-clip <URL> <start>-<end> <EnemyName> <clip_name>
```

| Arg | Example | Notes |
|---|---|---|
| URL | `https://youtu.be/abc123` | Any yt-dlp-supported URL |
| start-end | `01:14:20-01:14:32` | HH:MM:SS, MM:SS, or raw seconds |
| EnemyName | `Gestral` | Subfolder created automatically |
| clip_name | `slash_attack` | Output filename (no extension needed) |

---

## Validation (run before every download — manual or auto)

Before downloading any clip, calculate its duration: `end_seconds - start_seconds`.

- If duration **> 60 seconds** → **stop, do not download**. Report it as a likely human error:
  > "Clip `<clip_name>` is X min Y sec long — that looks like a typo in the timestamps. Please check and re-run."
  In auto mode, mark the Notion row as `Failed` and move on to the next row.
- If duration **≤ 60 seconds** → proceed normally.

---

## Execution Instructions (follow exactly)

When the skill is invoked, parse the arguments from the user's message **immediately**.

### If all four arguments are present — run without asking anything:

1. Construct the output path:
   ```
   C:\Organized Files\Working\Agent\Animation Reference Agent\<EnemyName>\<clip_name>.%(ext)s
   ```
2. Create the subfolder if it doesn't exist (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force "C:\Organized Files\Working\Agent\Animation Reference Agent\<EnemyName>"
   ```
3. Run yt-dlp via PowerShell (always include `--no-playlist` to avoid downloading entire playlists):
   ```powershell
   python -m yt_dlp "URL" `
     --no-playlist `
     --download-sections "*start-end" `
     -f "301/300/18/best" `
     --merge-output-format mp4 `
     --extractor-args "youtube:player_client=web_safari" `
     --remote-components ejs:github `
     --js-runtimes "node:C:\Program Files\nodejs" `
     -o "C:\Organized Files\Working\Agent\Animation Reference Agent\EnemyName\clip_name.%(ext)s"
   ```
4. Report the saved file path when done. No confirmation prompts.

### If arguments are missing from the initial call — ask **once** for all missing values together:

Collect URL, time range, enemy name, and clip name in a single question. Then run immediately after receiving the answer.

---

## Multiple Clips in One Call

If the user provides multiple time ranges (e.g. `01:14:20-01:14:32 01:22:05-01:22:18`), batch them:

```powershell
python -m yt_dlp "URL" `
  --no-playlist `
  --download-sections "*01:14:20-01:14:32" `
  --download-sections "*01:22:05-01:22:18" `
  -f "301/300/18/best" `
  --merge-output-format mp4 `
  --extractor-args "youtube:player_client=web_safari" `
  --remote-components ejs:github `
  --js-runtimes "node:C:\Program Files\nodejs" `
  -o "C:\Organized Files\Working\Agent\Animation Reference Agent\EnemyName\clip_%(section_number)s.%(ext)s"
```

---

## Auto Mode — Notion Queue

Triggered by `/yt-dlp-clip auto`. Downloads every row in the Notion database where Status = "Queue", then marks each one Done or Failed.

**Notion database:** https://www.notion.so/d0dd2a8b41264632803aa41d5870a57b
**Data source ID:** `collection://4c23b06b-db0b-4842-8508-d206b1c5d51e`

### Steps (follow exactly):

1. Fetch the database to get all rows:
   - Use `notion-fetch` on the database URL above
   - Find every row where `Status = "Queue"` (or Status is empty)

2. For each queued row, read these columns:
   - `Enemy` → subfolder name
   - `userDefined:URL` → video URL
   - `Start` → start timestamp
   - `End` → end timestamp
   - `Clip Name` → output filename

3. For each row — create subfolder, download clip:
   ```powershell
   New-Item -ItemType Directory -Force "C:\Organized Files\Working\Agent\Animation Reference Agent\<Enemy>"
   python -m yt_dlp "<URL>" --no-playlist --download-sections "*<Start>-<End>" -f "301/300/18/best" --merge-output-format mp4 --extractor-args "youtube:player_client=web_safari" --remote-components ejs:github --js-runtimes "node:C:\Program Files\nodejs" -o "C:\Organized Files\Working\Agent\Animation Reference Agent\<Enemy>\<Clip Name>.%(ext)s"
   ```

4. After each clip — update its Status in Notion immediately (don't wait for all clips to finish):
   - Success → set `Status` to `Done`
   - Failure → set `Status` to `Failed`
   - Use `notion-update-page` with `command: "update_properties"` and `{"Status": "Done"}` or `{"Status": "Failed"}`

5. Report a summary when all rows are processed.

---

## Troubleshooting (handle silently, do not ask the user)

| Problem | Auto-fix |
|---|---|
| Clip starts a few seconds late | Normal — keyframe seeking. Mention it in the done message. |
| `ERROR: Requested format not available` | Retry without `-f` flag automatically |
| yt-dlp outdated | Run `yt-dlp -U` first, then retry |
