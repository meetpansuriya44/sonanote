<div align="center">
  <img src="media/sonanote-icon.png" alt="SonaNote Logo" width="96" height="96" />
  <h1>SonaNote</h1>
  <p><strong>Free, private AI meeting notes for Windows.</strong></p>
  <p>100% local-first · Zero external databases · Zero account walls · Zero API keys required</p>

  <p>
    <a href="https://github.com/meetpansuriya44/sonanote/releases/latest"><strong>⬇ Download for Windows (x64 .exe)</strong></a>
    &nbsp;·&nbsp;
    <a href="#how-to-use">How to Use</a>
    &nbsp;·&nbsp;
    <a href="#how-to-make-prompt--pseudocode">How to Make (Prompt &amp; Pseudocode)</a>
  </p>
</div>

---

## Demo Video & Screenshots

> Watch or download the SonaNote workflow showcase: [`SonaNote-Launch-Editorial-1080x1920.mp4`](media/SonaNote-Launch-Editorial-1080x1920.mp4)

<p align="center">
  <a href="https://github.com/meetpansuriya44/sonanote/raw/main/media/SonaNote-Launch-Editorial-1080x1920.mp4">
    <strong>▶ Watch SonaNote Launch Demo Video (1080×1920 MP4)</strong>
  </a>
</p>

<table>
  <tr>
    <td align="center"><img src="media/v3_qa1_intro.png" width="220" alt="SonaNote Intro"/><br/><sub><b>Private Meeting Notes</b></sub></td>
    <td align="center"><img src="media/v3_qa2_meetings.png" width="220" alt="Meetings & Agenda"/><br/><sub><b>Meetings &amp; Daily Agenda</b></sub></td>
    <td align="center"><img src="media/v3_qa3_capture.png" width="220" alt="Live Capture & Summary"/><br/><sub><b>Live Capture &amp; Summary</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/v3_qa4_ask.png" width="220" alt="Ask SonaNote & Export"/><br/><sub><b>Ask SonaNote (Ctrl+J) &amp; Export</b></sub></td>
    <td align="center"><img src="media/v3_qa5_local.png" width="220" alt="Local AI & CSV Import"/><br/><sub><b>Local AI Models &amp; CSV</b></sub></td>
    <td align="center"><img src="media/v3_qa6_github.png" width="220" alt="Windows Download"/><br/><sub><b>Windows Release</b></sub></td>
  </tr>
</table>

---

## Download (Windows)

| Platform | Architecture | Installer |
| :--- | :--- | :--- |
| **Windows 10 / 11** | x64 (`64-bit`) | [⬇ Download `SonaNote-windows-x64.exe`](https://github.com/meetpansuriya44/sonanote/releases/latest) |

---

## Key Features

- **One-Click Recording & Live Transcripts:** Captures microphone + Windows system audio locally and transcribes speakers in real time using on-device speech models.
- **Instant AI Summaries & Action Items:** Generates structured meeting notes automatically using local on-device LLMs—nothing leaves your computer.
- **Ask SonaNote (`Ctrl+J`):** Search and ask questions across all your past meetings with inline citations.
- **Quick-Actions Bar:** Live word count, estimated read time, **1-click Copy as Markdown**, **1-click `.md` export**, and safe Trash/Restore.
- **Meetings, Folders & Daily Agenda:** Organize notes into folders, filter with `Ctrl+K`, and view upcoming calendar events.
- **100% Private & Offline-Ready:** No external database, no OAuth account linking, and no `.env` API keys required.

---

## How to Use

1. **Install & Launch:** Download and run [`SonaNote-windows-x64.exe`](https://github.com/meetpansuriya44/sonanote/releases/latest).
2. **Automatic Local Setup:** On first launch, SonaNote prepares the local speech & summary models on your PC—no sign-in or API key setup needed.
3. **Record a Meeting:** Click **Record** in the top-right toolbar. Live transcript lines stream in as you speak.
4. **Review, Export & Ask:**
   - Switch between **Summary**, **My notes**, and **Transcript**.
   - Use the **Quick-Actions Bar** to **Copy**, export **`.md`**, or **Delete** to Trash.
   - Press **`Ctrl+J`** to ask SonaNote anything across your meeting history.
5. **Import Notes (Optional):** Open **Settings → Import** to import existing notes from a local **CSV file**.

---

## How to Make (Prompt & Pseudocode)

Want to build an app like **SonaNote** from scratch? Read the full step-by-step **Master Prompt, SQLite Schema, Audio/AI Pseudocode, and Windows Packaging Guide** in [**`HOW_TO_BUILD.md`**](HOW_TO_BUILD.md).

```text
+-------------------------------------------------------------------+
|  Electron Main Process (Node.js)                                  |
|  - Window & Tray Manager (Frameless titleBarOverlay)              |
|  - Audio Capture Engine (Mic + WASAPI Loopback -> PCM)            |
|  - Local Speech Pipeline (Whisper / Parakeet -> Transcript)       |
|  - Local LLM Queue (node-llama-cpp -> Summary & Cross-Note Ask)   |
|  - Local SQLite Store (sonanote.db: meetings, segments, folders)  |
+-------------------------------------------------------------------+
                                ^  IPC Bridge (contextIsolation)
                                v
+-------------------------------------------------------------------+
|  React + TypeScript Renderer (Liquid Glass UI)                    |
|  - Sidebar (Search Ctrl+K, Meetings, Ask, Trash, Folders)         |
|  - Note Workspace (Quick-Actions Bar, Summary, Notes, Transcript) |
|  - Agenda Calendar Panel & Settings (Models, CSV Import)          |
+-------------------------------------------------------------------+
```

---

## License

MIT License — see [LICENSE](LICENSE) for details.
