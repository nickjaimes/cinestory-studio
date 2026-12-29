# cinestory-studio

# 🎬 CineStory Studio

A lightweight, single-file, browser-based **Cinematic Video Story Maker** inspired by commercial NLE editors. Upload your photos and video clips, auto-edit them with themed pacing and smooth transitions, customize animated titles, sync music with real-time beat visualization, and export directly from your browser.

![License](https://img.shields.io/badge/license-MIT-amber) ![Single File](https://img.shields.io/badge/architecture-single%20HTML%20file-blue) ![No Server Required](https://img.shields.io/badge/privacy-100%25%20client--side-emerald)

---

## ✨ Key Features

* **Smart Auto-Resize & Framing:** Keeps everyone visible during Ken Burns animations using **Smart Fit (Blur BG)**, **Fill / Cover**, or **Fit Inside (Black Bars)** plus manual Scale, Focus X, and Focus Y controls.
* **One-Click Theme Auto-Edit:** Instantly style your entire story for *Cinematic*, *Travel*, *Event*, *Birthday*, *Wedding*, or *Documentary*.
* **Commercial-Grade Transitions & Color Grading:**
  * Per-clip transitions: *Crossfade*, *Dip to Black*, *Slide Left*, *Zoom Dissolve*.
  * Per-clip color grading: *Brightness*, *Contrast*, *Saturation*, global presets (*Cinematic Warm*, *Moody Noir B&W*, *Teal & Orange*), and a **2.39:1 Cinema Letterbox Bars** toggle.
* **Animated Titles, Lyrics & Credits:**
  * Customize title/subtitle **position**, **color**, **size**, **shadow**, and **animation** (*Soft Fade*, *Rise Up*, *Zoom In*, *Typewriter*).
  * Global **Watermark / Photo Credit** overlay (e.g., `📸 Nick Santiago`) and one-click **Auto-Sync Lyrics/Captions** across clips.
* **Audio & Music Studio:**
  * Built-in procedural Web Audio soundtracks (*Cinematic Ambient*, *Uplifting Warm*, *Dramatic Minor*) + Transition Whoosh SFX.
  * Upload custom **MP3 / WAV / M4A** tracks.
  * Live **Audio Waveform Visualizer** & **Beat / Mood Sync** motion pulsing.
* **Timeline & Clip Management:**
  * **Drag-and-drop** storyboard reordering and direct file drops onto the preview stage.
  * Duplicate, reorder left/right, and trim/speed-control (`0.5x`–`2.0x`) for video clips.
  * **Save / Load Project** settings as `.json`.
* **Full-Screen Mode & Share Presets:**
  * One-click platform presets for **YouTube (16:9)**, **TikTok / Reels (9:16)**, **Instagram Feed (1:1)**, and **Social HD**.
  * Export directly in your browser to **MP4** (when natively supported), **WebM**, or **Audio Only**.

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / Pause |
| `←` / `→` | Scrub backward / forward (`0.5s`) |
| `F` | Toggle Full Screen Mode |
| `Delete` / `Backspace` | Remove selected clip |

---

## 🚀 Quick Start (Run Locally or on GitHub Pages)

No build tools, Node.js, or backend required!

1. Clone or download this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Safari, Firefox).
3. **Host live on GitHub Pages:**
   * Go to **Settings → Pages**
   * Under **Build and deployment → Branch**, select `main` and `/ (root)`
   * Click **Save**

---

## 🔒 Privacy

All video rendering, audio mixing, and file exports happen **100% locally in your browser** using HTML5 Canvas, Web Audio API, and `MediaRecorder`. No photos, videos, or audio files are ever uploaded to a server.
