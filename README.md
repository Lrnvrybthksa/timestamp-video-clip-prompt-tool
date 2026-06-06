# Video Clip Tool ✦

A free, lightweight browser-based tool for clipping YouTube videos by timestamp — no subscriptions, no credits, no limits.

Paste a YouTube URL, add your timestamps manually or as a list, and generate ready-to-run commands for Windows, Mac, or Linux. Download a single script file and run all your clips automatically in one go.

---

## Features

- Manual timestamp entry or paste a full list at once
- Auto-detects your operating system (Windows / Mac / Linux)
- Downloads clips at full quality
- Auto-deletes the full video after cutting — no wasted storage
- One-click script download (`.bat` for Windows, `.sh` for Mac/Linux)
- No internet required to use the tool itself
- 100% free and open source

---

## Requirements

Install these two free tools before running your clips:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — downloads YouTube videos
- [ffmpeg](https://ffmpeg.org/download.html) — cuts the video to your timestamps

**Windows (Command Prompt):**
```
winget install yt-dlp.yt-dlp
winget install Gyan.FFmpeg
```

**Mac (Terminal):**
```
brew install yt-dlp
brew install ffmpeg
```

**Linux (Terminal):**
```
sudo apt install yt-dlp ffmpeg
```

---

## How to Use

1. Download `video-clip-tool.html` and open it in any browser
2. Select your operating system (Windows / Mac / Linux)
3. Paste your YouTube URL
4. Add your timestamps manually or paste a full list
5. Hit **Generate Commands**
6. Hit **Download Script** and double-click the file to run all clips automatically

Your clips will be saved in the same folder as the script file.

---

## Timestamp Paste Format

You can paste a list of timestamps in any of these formats — one clip per line:

```
1:23 - 4:56 Intro
4:57 - 8:12 Verse 1
8:13 - 11:45 Chorus
11:46 - 14:00 Bridge
```

The tool will auto-detect the times and clip names and generate all commands at once.

---

## License

MIT — free to use, modify, and share.
