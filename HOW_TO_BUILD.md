# How to Build SonaNote — Complete Prompt, Architecture & Pseudocode

This document provides the **complete engineering prompt**, **database schema**, **step-by-step pseudocode**, and **packaging workflow** to build a 100% local-first AI meeting notes desktop application for Windows like **SonaNote** — with **zero cloud servers, zero external databases, and zero API keys**.

---

## 1. Visual Preview of What You Are Building

<table>
  <tr>
    <td align="center"><img src="media/v3_qa2_meetings.png" width="240" alt="Meetings & Agenda"/><br/><sub><b>1. Meetings &amp; Daily Agenda</b></sub></td>
    <td align="center"><img src="media/v3_qa3_capture.png" width="240" alt="Live Capture & Summary"/><br/><sub><b>2. Live Capture &amp; Summary</b></sub></td>
    <td align="center"><img src="media/v3_qa4_ask.png" width="240" alt="Ask SonaNote & Export"/><br/><sub><b>3. Ask SonaNote &amp; Export</b></sub></td>
  </tr>
</table>

---

## 2. Full Master Prompt (Copy & Paste)

```text
Build a 100% local-first, privacy-focused AI meeting notes desktop application for Windows named "SonaNote" using Electron, TypeScript, React, Tailwind CSS, and SQLite.

1. Zero Cloud, Zero External Database, Zero API Keys:
   - Store all meetings, transcripts, notes, folders, and vector embeddings in a local SQLite database (`sonanote.db`) inside the user's Windows AppData directory.
   - Never require user sign-in, OAuth account linking, or `.env` API keys.

2. Frameless Liquid Glass Window & Navigation:
   - Use Electron `titleBarStyle: "hidden"` with `titleBarOverlay` (`height: 52`).
   - Reserve right-side clearance in CSS via `env(titlebar-area-width)` (with `138px` fallback) so the top-right `Share`, `...`, and `Record` buttons never overlap Windows Minimize/Maximize/Close caption controls.
   - Sidebar: Search (`Ctrl+K`), Meetings, Ask, Trash, and custom Folders.
   - Right panel: collapsible Daily Agenda calendar strip.

3. Dual-Track Audio Capture & On-Device Transcription:
   - Capture both Microphone PCM and Windows System Audio (WASAPI loopback) in parallel.
   - Stream chunks to an on-device speech engine (`whisper.cpp` / `sherpa-onnx`), labeling `You` vs remote speakers with timestamps.

4. On-Device AI Summaries & Cross-Meeting Ask (`Ctrl+J`):
   - When recording stops, queue a local GGUF LLM (`node-llama-cpp`) job to generate a structured Markdown Executive Summary and Action Items.
   - Generate local embeddings for each finished meeting so users can press `Ctrl+J` to query across all past notes with clickable timestamp citations.

5. Note Workspace & Quick-Actions Bar:
   - Metadata row: Date, Attendees, Folder chip.
   - Quick-Actions Bar: live word count, estimated reading time, 1-click Copy as Markdown, 1-click `.md` download, and direct Delete (move to Trash with Undo toast).
   - Tabs: Summary, My notes (rich editor), and Transcript.
   - Settings: Local AI model manager + local CSV file import (no OAuth).

6. Packaging:
   - Bundle with `electron-vite` and `electron-builder` into a standalone Windows x64 NSIS installer (`SonaNote-windows-x64.exe`).
```

---

## 3. Local SQLite Schema (`sonanote.db`)

```sql
CREATE TABLE meetings (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  started_at INTEGER NOT NULL,
  ended_at INTEGER,
  state TEXT NOT NULL,           -- 'prepared' | 'recording' | 'stopped' | 'done'
  trashed_at INTEGER             -- NULL if active; timestamp if in Trash
);

CREATE TABLE segments (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  meeting_id TEXT NOT NULL,
  track TEXT NOT NULL,           -- 'me' | 'them'
  speaker TEXT,
  start_ms INTEGER NOT NULL,
  end_ms INTEGER NOT NULL,
  text TEXT NOT NULL
);

CREATE TABLE notes (
  meeting_id TEXT PRIMARY KEY,
  mine TEXT DEFAULT '',          -- User's manual Markdown notes
  enhanced TEXT DEFAULT '',      -- AI-generated summary
  edited INTEGER DEFAULT 0
);

CREATE TABLE folders (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  color TEXT NOT NULL,
  icon TEXT NOT NULL
);

CREATE TABLE meeting_folders (
  meeting_id TEXT NOT NULL,
  folder_id TEXT NOT NULL,
  PRIMARY KEY (meeting_id, folder_id)
);

CREATE TABLE embeddings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  meeting_id TEXT NOT NULL,
  chunk_text TEXT NOT NULL,
  vector BLOB NOT NULL           -- Float32Array local embedding
);
```

---

## 4. Detailed System Pseudocode

### A. Electron Main Process & Security (`main.ts`)

```text
FUNCTION onAppReady():
  app.setName("SonaNote")
  app.setAppUserModelId("so.sonanote.app")

  db = openSQLite(path.join(app.getPath("userData"), "sonanote.db"))
  migrateSchema(db)

  win = new BrowserWindow({
    title: "SonaNote",
    width: 1100, height: 760,
    titleBarStyle: "hidden",
    titleBarOverlay: { color: "#00000000", height: 52, symbolColor: isDark ? "#E8ECF4" : "#26282D" },
    webPreferences: { contextIsolation: true, nodeIntegration: false, preload: "preload.cjs" }
  })

  // Security: block arbitrary in-app navigation and allow only https/http external links
  win.webContents.setWindowOpenHandler(({ url }) => {
    IF isHttpsUrl(url): shell.openExternal(url)
    RETURN { action: "deny" }
  })

  // IPC Handlers
  ipcMain.handle("recording:start", startDualAudioCapture)
  ipcMain.handle("recording:stop", stopCaptureAndQueueSummary)
  ipcMain.handle("meetings:trash", (id) => moveToTrash(db, id))
  ipcMain.handle("meetings:restore", (id) => restoreFromTrash(db, id))
  ipcMain.handle("meetings:delete", (id) => settleWriters(id) -> rmAudioDir(id) -> deleteFromDB(db, id))
  ipcMain.handle("ask:query", (query) => runLocalRAG(db, query))
```

### B. Dual-Stream Audio & Local Whisper Pipeline (`capturePipeline.ts`)

```text
FUNCTION startDualAudioCapture(meetingId):
  dir = path.join(userData, "meetings", meetingId)
  mkdir(dir)

  micStream = nativeAudioHelper.openMic()
  sysStream = nativeAudioHelper.openWindowsLoopback()

  FOR EACH (track, pcmFloat32Chunk) IN mergeStreams(micStream, sysStream):
    appendToWavFile(path.join(dir, track + ".wav"), pcmFloat32Chunk)
    vadBuffer.push(track, pcmFloat32Chunk)

    IF vadBuffer.hasSpeechSegment(track):
      segmentAudio = vadBuffer.popSegment(track)
      text = localWhisperServer.transcribe(segmentAudio)
      IF text.trim().length > 0:
        row = db.insertSegment(meetingId, track, startMs, endMs, text)
        win.webContents.send("transcript:segment", row)
```

### C. Local LLM Summary & Cross-Note Ask (`aiEngine.ts`)

```text
FUNCTION stopCaptureAndQueueSummary(meetingId):
  stopAudioStreams()
  db.updateMeetingState(meetingId, "done")

  jobQueue.enqueue(async () => {
    transcript = db.getSegments(meetingId).map(s => `[${s.speaker}] ${s.text}`).join("\n")
    prompt = "Summarize this meeting into Executive Summary + Action Items:\n" + transcript

    summaryMd = await localLlamaCpp.generate(prompt)
    db.saveEnhancedNotes(meetingId, summaryMd)
    win.webContents.send("notes:changed", { meetingId, summaryMd })

    // Index chunks locally for Ctrl+J Ask SonaNote
    chunks = splitIntoChunks(summaryMd + "\n" + transcript, maxTokens: 350)
    FOR chunk IN chunks:
      vec = await localEmbedder.embed(chunk)
      db.insertEmbedding(meetingId, chunk, vec)
  })

FUNCTION runLocalRAG(db, userQuestion):
  qVec = await localEmbedder.embed(userQuestion)
  topChunks = cosineSimilaritySearch(db.getAllEmbeddings(), qVec, topK: 5)
  context = formatCitations(topChunks)
  RETURN localLlamaCpp.streamAnswer(userQuestion, context)
```

### D. React Workspace, Quick-Actions & Safe Trash (`NoteScreen.tsx`)

```text
COMPONENT NoteScreen({ meetingId }):
  meeting = useMeeting(meetingId)
  activeText = (tab === "summary") ? meeting.enhanced : meeting.mine
  wordCount = countWords(activeText)
  readMinutes = Math.max(1, Math.ceil(wordCount / 200))

  FUNCTION copyMarkdown():
    navigator.clipboard.writeText(`# ${meeting.title}\n\n${activeText}`)
    toast.success("Copied as Markdown")

  FUNCTION exportMarkdownFile():
    blob = new Blob([`# ${meeting.title}\n\n${activeText}`], { type: "text/markdown" })
    triggerDownload(blob, sanitizeFilename(meeting.title) + ".md")

  FUNCTION moveToTrashSafe():
    IF meeting.isRecording: RETURN
    await savePendingEdits().catch(() => toast.error("Save failed"))
    await ipc.invoke("meetings:trash", meetingId)
    toast.success("Moved to Trash", { action: "Undo", onClick: () => ipc.invoke("meetings:restore", meetingId) })
    navigate("/")

  RENDER:
    <TopToolbar className="pr-[var(--controls-end,138px)]">
      <ShareButton /> <MoreMenu /> <RecordButton />
    </TopToolbar>
    <NoteHeader title={meeting.title} date={meeting.startedAt} />
    <QuickActionsBar>
      <Stat>{wordCount} words · ~{readMinutes} min</Stat>
      <Button onClick={copyMarkdown}>Copy</Button>
      <Button onClick={exportMarkdownFile}>.md</Button>
      <Button variant="danger" onClick={moveToTrashSafe}>Delete</Button>
    </QuickActionsBar>
    <Tabs items={["Summary", "My notes", "Transcript"]} />
```

---

## 5. Build & Package for Windows

```bash
# 1. Install dependencies
pnpm install

# 2. Compile TypeScript + Vite (main, preload, renderer)
pnpm build

# 3. Package standalone Windows x64 installer (.exe)
npx electron-builder --win --x64 --publish never
# Output: dist/SonaNote-windows-x64.exe
```
