# Slovy 🎬

**Simple Local Video Player**: a local video player that runs in your browser. It's a single HTML file that works offline.

Slovy is one HTML file. Open it in a browser and play video from your computer. There's nothing to install and no server to run. Files are never uploaded anywhere; everything stays on your machine.

## ✨ Features

- Plays local video files: MP4, WebM, OGV, MOV, M4V, and MKV (depending on your browser's codec support)
- Drag and drop files, or open several at once with the playlist
- Show or hide the playlist (hidden by default)
- Seekbar with time display and keyboard shortcuts for skipping
- Drag playlist items to reorder them, and captions can be managed from the CC settings window
- Playback speed from 0.5x to 2.5x
- Remembers where you stopped in each file and resumes from that point
- Loads **SRT**, **VTT**, and **ASS/SSA** subtitles (ASS shows text only, without styling)
- Drag a subtitle file into the window to load it automatically
- Subtitle size scales with the video height, so it looks consistent across browsers
- Load several caption files at once and switch between them; captions are matched to videos with the same file name
- Picture-in-Picture and fullscreen modes
- Thai, English, and Portuguese (Brazil) UI, switched with the flag button at the top right (Thai by default)
- 125% UI scale, and the font follows your browser's sans-serif setting

## 🚀 Getting Started

1. Download `Slovy.html`
2. Double-click it to open it in your browser (Chrome, Edge, Firefox, or Safari)
3. Drag a video file into the window, or click **📂 Open**

### ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Skip back / forward 5 seconds (hold Shift for 30 seconds) |
| `↑` / `↓` | Volume up / down |
| `M` | Mute |
| `F` | Fullscreen |
| `P` | Picture-in-Picture |
| `N` / `B` | Next / previous file |
| `[` / `]` | Decrease / increase playback speed |
| `S` | Save a screenshot of the current frame (PNG, without captions) |
| `L` | Show / hide playlist |
| `C` | Show / hide subtitles |
| `0` - `9` | Jump to 0% - 90% of the video |

## 💬 Loading Subtitles

Click **💬 Subtitles** and select a `.srt`, `.vtt`, `.ass`, or `.ssa` file.

> **Note:** Subtitle files should be UTF-8. If you have Thai subtitles encoded as TIS-620, convert them to UTF-8 first.

## ⚠️ Limitations

- Supported video formats depend on your browser. Most MKV files won't play in Chrome or Edge. Try Firefox, or convert the file to MP4 (H.264 + AAC) with HandBrake or ffmpeg.
- ASS subtitles show text only. Colors, positioning, and animations from the original file are not applied.
- Resume positions are stored in your browser's localStorage. They are lost if you clear your browsing data or localStorage.

## 🛠️ Built With

- Plain HTML5, CSS3, and JavaScript with no external dependencies
- HTML5 `<track>` and `VTTCue` for subtitle rendering
- `URL.createObjectURL` for playing local files directly

## 👥 Credits

- **StarLord4K**
- **Kavee**

## 📄 License

Released under the [MIT License](LICENSE).
