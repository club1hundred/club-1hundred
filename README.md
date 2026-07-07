# Flow — personal voice dictation

A personal, browser-based clone of Wispr Flow: talk, get clean formatted text,
paste it anywhere. No accounts, no API keys, no build step — one HTML file.

## Run it

The microphone requires a secure context, so serve the folder on localhost:

```bash
# any of these, from the repo folder:
python3 -m http.server 8000
# or
npx serve .
```

Then open **http://localhost:8000** in Chrome or Edge (best support).

## How to use

- **Hold `Space`** to talk, release to stop (push-to-talk), or click the mic
  button to toggle. `Esc` cancels.
- When you stop, the text is **auto-copied to your clipboard** — switch to any
  app and paste. That's the whole workflow.
- Edit the transcript directly in the box; the Copy button grabs the current text.

## Features

- **Two engines**
  - **Instant** — real-time streaming transcription via the browser's speech
    service (Chrome/Edge). Zero setup, live interim results.
  - **Whisper (local)** — runs OpenAI's Whisper model *in your browser* via
    transformers.js (WebGPU when available). One-time ~80 MB model download,
    then cached and fully private/offline. Transcribes when you stop talking.
- **Smart formatting** — auto-capitalization, and spoken punctuation:
  "period", "comma", "question mark", "new line", "new paragraph",
  "open/close quote", "dash", "all caps … end caps", "delete that", and more
  (full list in the app).
- **Edit by voice** — pause, then say a command by itself and it edits the
  transcript instead of typing the words:
  - `replace X with Y` / `change X to Y`
  - `delete the last sentence` (or `word` / `paragraph`), `delete that`
  - `capitalize X` / `uppercase X` / `lowercase X`
  - `make that a question`
  - `undo` / `redo` (also buttons in the transcript bar)

  The same commands work typed into the edit box under the transcript.
- **AI edits (optional)** — paste a Claude API key
  ([console.anthropic.com](https://console.anthropic.com)) into Settings and
  commands like *"make it more formal"*, *"fix the grammar"*, *"shorten it"*,
  *"translate to French"*, or *"turn it into bullet points"* are applied by
  Claude (`claude-opus-4-8`) and the revised text replaces the transcript —
  say "undo" to revert. The key is stored only in your browser's localStorage
  and calls go directly from your browser to the Claude API. Anything typed
  into the edit box that isn't a built-in command is sent to Claude too, so
  you can give free-form instructions.
- **Filler-word removal** — strips "um", "uh", "erm" automatically.
- **Personal dictionary** — teach it your names, jargon, and acronyms
  ("jason" → "JSON") and it rewrites them on the fly.
- **History** — your last 50 dictations, with one-click copy. Stored only in
  your browser's localStorage.
- **12 languages**, waveform visualizer, word count + live WPM, start/stop chimes.

## Privacy notes

- **Whisper (local)** engine: audio never leaves your machine.
- **Instant** engine: uses the browser's built-in speech recognition, which in
  Chrome sends audio to Google's speech service. Switch to Whisper if you want
  everything on-device.
- History and dictionary live in localStorage only.

## Limitations vs. the real Wispr Flow

A browser tab can't register system-wide hotkeys or type into other apps, so
instead of "dictate into any text field", the flow here is: hold Space in the
tab → speak → release → paste. Everything else — formatting, dictionary,
history — works the same.
