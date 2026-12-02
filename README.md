# TexTurEng 0.6.0

**AI dictation and Turkish ⇄ English translation for Windows.**

Hold a hotkey in any app, speak naturally, and polished text is pasted where your
cursor is. TexTurEng removes filler words ("um", "uh", "şey", "yani"), applies your
self-corrections ("Tuesday, no wait, Wednesday" → "Wednesday"), fixes grammar and
punctuation, and formats the text for the app you are in. Hold one extra key and it
translates as well: speak Turkish and get English, or speak English and get Turkish.

Everything can run on your own PC (private, free, works offline), or in the cloud for
computers without a strong graphics card.

Built and constructed by **Bulent Baslar & Claude Code** · MIT License

## Features

- **Works in any app:** Outlook, Gmail, WhatsApp, Slack, Teams, Word, VS Code, Notepad…
- **Turkish and English**, detected automatically for each dictation.
- **Translation:** Turkish → English or English → Turkish, with the same cleanup and formatting.
- **Translate selected text:** select text anywhere, press `Ctrl+C` twice, and the
  translation appears in a popup next to it. Turkish text becomes English, anything
  else becomes Turkish.
- **Read aloud:** press 🔊 in the popup to hear the translation in a natural English
  or Turkish voice. Works offline; each voice downloads once (about 65 MB).
- **Read any selected text aloud:** select text in any app and a small 🔊 button
  appears next to it; click it to hear the text in English or Turkish.
- **App-aware styles:** emails get a greeting and paragraphs, chat messages stay short
  and casual, code editors keep file names and identifiers exact, documents get lists.
  All styles are editable.
- **Personal dictionary** for names and technical terms that must be spelled exactly.
- **Local or cloud, chosen separately** for speech recognition and for the AI cleanup.
- **Safe fallbacks:** if the AI is unavailable, your words are pasted unpolished with a
  warning; dictation never silently fails. The AI never answers or obeys what you say,
  it only writes it down.
- **History** of past dictations (optional, stored only on your PC).

## How it works

**Dictation** (speak and the text is typed for you):

```
hold hotkey → record → speech-to-text → detect app → AI cleanup / translation → paste
```

**Translating selected text** (no speaking needed):

```
select text → press Ctrl+C twice → detect language → AI translation → popup
```

1. Select any text: a sentence on a web page, an email, a PDF, a chat message.
2. Press `Ctrl+C` twice quickly (within half a second).
3. A popup appears next to your mouse with the translation. Turkish text becomes
   English; any other text becomes Turkish.
4. Click **🔊** to hear the translation read aloud, **Copy** to put it on the
   clipboard, or **Replace selection** to paste it over the selected text (where the
   text can be edited). Click outside the popup or press `Esc` to close it.
   The first 🔊 for each language downloads its voice once (about 65 MB).

**Reading selected text aloud** (no translation):

```
select text → 🔊 button appears → click it → the text is read aloud
```

Drag across text or double-click a word in any app and a small 🔊 button appears
next to the mouse for a few seconds. Click it to hear the text (a Turkish voice for
Turkish text, an English voice otherwise); click ■ to stop. Your clipboard is left
as it was. Turn the button off in Settings → Voice.

The translation features use the AI chosen in Settings → Cleanup (Ollama or cloud), so translation also works offline with Ollama.

| Step | Local option | Cloud option |
| --- | --- | --- |
| Speech-to-text | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) (Whisper `large-v3-turbo` on a CUDA-compatible graphics card, `small` on CPU) | Any OpenAI-compatible transcription API ([Groq](https://console.groq.com) by default) |
| Cleanup and translation | [Ollama](https://ollama.com) with a Gemma model | Any OpenAI-compatible chat API (Groq by default) |

## Requirements

- **Windows 10 or 11** (64-bit) and a microphone.
- **Python 3.10–3.13.** Python 3.11 is tested. Install it with:
  `winget install Python.Python.3.11`
- **Git**, to download the code: `winget install Git.Git`
- **For local AI cleanup and translation:** [Ollama](https://ollama.com).
- **Optional:** a CUDA-compatible graphics card for fast local speech recognition
  (other graphics cards are not used; speech recognition then runs on the processor), or a free
  [Groq API key](https://console.groq.com/keys) for the cloud options (see
  [Using the cloud option](#using-the-cloud-option-groq) below).

### Which setup suits your PC

| Your PC | Speech recognition | Cleanup / translation | Rough speed per dictation |
| --- | --- | --- | --- |
| CUDA-compatible GPU, 16 GB+ video memory | Local `large-v3-turbo` | Ollama `gemma3:12b` | about 1 s |
| CUDA-compatible GPU, 8–12 GB | Local `large-v3-turbo` | Ollama `gemma3:4b` | 1–2 s |
| No CUDA-compatible GPU, 16 GB+ RAM | Local `small` (CPU) or Cloud | Ollama `gemma3:4b`, or Cloud | 2–10 s local, about 1 s cloud |
| Any PC with internet | Cloud | Cloud | about 1 s |

`gemma3:12b` gives the best Turkish; smaller models are faster but less careful with
Turkish grammar and translation.

## Installation

### 1. Download TexTurEng

Open PowerShell and run:

```powershell
git clone https://github.com/bulentbaslar/TexTurEng.git C:\Textureng
cd C:\Textureng
```

**Without Git:** on the GitHub page click the green **Code** button > **Download ZIP**.
The ZIP contains one folder, `TexTurEng-main`. Extract it to `C:\`, then rename
`C:\TexTurEng-main` to `C:\Textureng`, so that `setup.ps1` is directly inside
`C:\Textureng` (not in `C:\Textureng\TexTurEng-main`). Then open PowerShell and run
`cd C:\Textureng`.

To update a ZIP install later, download a new ZIP and copy its files over
`C:\Textureng`, replacing the old ones (keep the `.venv` folder), then run the setup
script again.

### 2. Run the setup script

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File setup.ps1
```

It creates a private Python environment in the folder, installs the packages (with
GPU support only when a CUDA-compatible graphics card is found), runs the self-tests and puts a
**TexTurEng** shortcut on your desktop. It ends with `SETUP OK`.

### 3. Install Ollama and a model (for local cleanup and translation)

```powershell
winget install Ollama.Ollama
ollama pull gemma3:12b
```

Use `gemma3:4b` instead on a PC without a strong CUDA-compatible GPU. Ollama starts with
Windows and runs in the background. Skip this step if you will use the cloud options.

### 4. Start TexTurEng

Double-click the **TexTurEng** shortcut on your desktop. Or start it by typing, in the
`C:\Textureng` folder, exactly as shown and then pressing Enter:

- in the **Command Prompt** (with the quotes; without them Windows reads "start" as its
  own command): `"Start Textureng.bat"`
- in **PowerShell**: `& ".\Start Textureng.bat"`

A microphone icon appears in the system tray (bottom right of the screen).

- **First start on a PC without a CUDA-compatible graphics card:** a setup window asks whether speech
  recognition and cleanup should run in the cloud or on the PC, and for an API key if
  you choose cloud.
- **First start with a CUDA-compatible graphics card:** everything runs locally. The Whisper speech model
  (about 1.6 GB) downloads once on first start.

### Using the cloud option (Groq)

The cloud option is the fastest choice on a PC without a CUDA-compatible graphics card:
a dictation takes about 1 second instead of several. It needs a free
[Groq](https://groq.com) account and an API key (a password-like code that lets
TexTurEng use Groq).

**1. Get a Groq API key**

1. Go to [console.groq.com](https://console.groq.com) and sign in (a Google account works).
2. Open **API Keys** ([console.groq.com/keys](https://console.groq.com/keys)) and click
   **Create API Key**. Give it any name, for example `TexTurEng`.
3. Copy the key. It starts with `gsk_` and is shown **only once**; if you lose it,
   delete it and create a new one.

Keep the key private: don't post it anywhere or send it in a chat. The free plan has
usage limits that are generous for personal dictation; see the Groq console for details.

**2. Enter the key in TexTurEng**

- **First start:** the setup window has a **Cloud API key** box. Choose **Cloud (fast)**
  for speech recognition and/or cleanup, paste the key and click **Start**.
- **Later:** right-click the tray icon > **Settings**:
  - **Speech** tab: set **Engine** to **Cloud API** and paste the key into
    **Cloud API key**. Leave **Cloud base URL** as `https://api.groq.com/openai/v1`
    and **Cloud model** as `whisper-large-v3-turbo`.
  - **Cleanup** tab: set **Run cleanup on** to **Cloud API**. **Cloud model** should be
    `qwen/qwen3.8-27b`.
  - Click **Save**.

The key is stored in Windows Credential Manager, not in a file, and is used for both
cloud speech recognition and cloud cleanup. Once saved, the **Cloud API key** box stays
empty; leave it empty to keep the saved key, or paste a new one to replace it.

You can mix and match: for example, cloud speech recognition with local Ollama cleanup.
To check it works, dictate something and look at the last line of
`%APPDATA%\Textureng\textureng.log`: `stt` and `cleanup` should each be under a second.

**Other providers:** any OpenAI-compatible service works. Change **Cloud base URL**, both
**Cloud model** boxes and the key to match it (for OpenAI: `https://api.openai.com/v1`).

### Installing with Claude Code

The repository includes a `CLAUDE.md` with step-by-step instructions for
[Claude Code](https://claude.com/claude-code). Open the folder in Claude Code and ask:
*"Install TexTurEng on this PC and check the settings."*

## Using TexTurEng

| Action | Keys |
| --- | --- |
| Dictate | Hold `Ctrl+Win`, speak, release. A red listening box appears in the middle of the screen; its waves follow your voice |
| Dictate and translate | Hold `Ctrl+Win+Alt`, or press `Alt` while holding `Ctrl+Win`. The listening box turns orange |
| Translate selected text | Select text in any app and press `Ctrl+C` twice quickly. A popup shows the translation, with **Copy** and **Replace selection** |
| Hands-free | `Ctrl+Win+Space` to start, the same keys to stop |
| Cancel | `Esc` while recording |

Right-click the tray icon for:

- **Speech engine:** local or cloud.
- **Cleanup:** local (Ollama), cloud or off.
- **Translate mode:** translate every dictation without holding `Alt`.
- **Transcribe audio files…:** turn recordings into text and subtitles (see below).
- **Text to audio file…:** turn text into a spoken MP3, M4A or WAV file (see below).
- **Pause, History, Settings, About.**

**Settings** (all changeable at any time):

- **General:** hotkeys, microphone, language (auto / English / Turkish), translation
  direction (the other language, always English, or always Turkish), start with Windows.
- **Speech:** engine, local model, cloud address, model and API key.
- **Cleanup:** on/off, local or cloud, Ollama model, cloud model.
- **Voice:** natural or Windows voice, the English and Turkish voice, speed,
  reading every translation aloud automatically, and the 🔊 button for selected text.
- **App styles:** which programs count as email, chat, code or document, and how each
  style should write.
- **Dictionary:** names and terms to spell exactly.

Spoken commands: "new line" / "yeni satır" and "new paragraph" / "yeni paragraf".

### Transcribing audio files

Turn existing recordings (voice memos, meetings, interviews, videos) into text:

1. Tray icon → **Transcribe audio files…**
2. Click **Add files…** or drag files onto the window. Most audio and video formats
   work: `.m4a`, `.mp3`, `.wav`, `.aac`, `.ogg`, `.opus`, `.flac`, `.wma`, `.amr`, `.mp4`,
   `.mov`, `.mkv`, `.webm` and more. No extra converter is needed.
3. Choose the language and click **Start**:
   - **Auto** (recommended) handles Turkish, English, or both mixed in one recording:
     each part of the recording gets its own language.
   - **Turkish only** or **English only** if the whole recording is in one language.
     Don't use "English only" for a Turkish recording; the result is nonsense.

Next to each recording you get:

- `name.txt`: exactly what was said, with a new paragraph after each longer pause.
- `name.srt`: subtitles with timings (untick **Also create .srt subtitles** to skip it),
  usable in VLC, YouTube, video editors and similar.

Existing files are never overwritten (`name (2).txt` is used instead), and nothing is
written if a file fails or you click **Cancel**. Files are done one after another; you
can close the window and keep dictating while it works, and the tray menu brings the
window back.

**Speed:** with a CUDA-compatible graphics card, about 25 seconds per 10 minutes of audio.
On the processor it is much slower (roughly the length of the recording or more). The
cloud option is fast too, but it detects one language per 10 minutes, so recordings that
switch between Turkish and English are more precise with local speech recognition.

### Text to audio file

The reverse direction: turn text into speech saved as an audio file.

1. Tray icon → **Text to audio file…**
2. Either type or paste text in the **Type or paste** tab, add `.txt` files in the
   **Text files** tab, or add `.srt` subtitles in the **Subtitles (.srt)** tab (buttons or
   drag and drop). Each text file becomes an audio file with
   the same name next to it; for pasted text you choose where to save.
3. Choose the format: **MP3** (plays everywhere), **M4A** (smaller) or **WAV**
   (uncompressed), and the speed. Click **🔊 Listen** to hear the first sentences first.
4. Click **Create audio file**.

Turkish and English sentences are each read in their own voice, so mixed texts work.
Short pauses go between sentences and longer ones between paragraphs. The voices are the
ones chosen in Settings → Voice: the natural offline voices when installed from source
(a page of text takes a few seconds), otherwise the voices built into Windows.
Existing files are never overwritten, and nothing is written when you cancel.

**Voice-over from subtitles (.srt):** in the **Subtitles (.srt)** tab, add `.srt`
files (for example the ones made by *Transcribe audio files*). Each subtitle line is
spoken at its own time, giving an audio track as long as the subtitles, saved next to
them as `name voice-over.mp3`. Add it to the video in a video editor (Clipchamp,
CapCut, DaVinci Resolve…), starting at 0:00. A line that is too long for its time is
read up to 30 % faster; if it still does not fit, the next lines start a little later
instead of overlapping, and the result lists which lines were late, so you can shorten
them in the .srt and create it again.

**Licences of the voices:** if you publish or sell the audio, use voices whose
recordings allow it. The English voice LJ (public domain) and the Turkish voice Fettah
(CC0) can be used for anything; DFKI is non-commercial only, and Fahrettin's licence is
not published. The window shows a reminder when such a voice is selected.

## Privacy

- **Local mode:** your voice and text never leave your PC.
- **Cloud mode:** audio (speech recognition) and text (cleanup) are sent to the service
  you configure.
- **Your data:** API keys are stored in Windows Credential Manager, never in files.
  Settings, history and the log are in `%APPDATA%\Textureng`.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Text is pasted with "um"s and a tray warning about Ollama | Start Ollama from the Start menu, and check the model in Settings > Cleanup is one that `ollama list` shows |
| Tray warning "The cloud API key was rejected" | The key is wrong, deleted or expired. Create a new one at [console.groq.com/keys](https://console.groq.com/keys) and paste it in Settings > Speech > Cloud API key |
| Tray warning "Cloud cleanup model … is not available" | The provider retired that model. In Settings > Cleanup > Cloud model, enter a current chat model from the Groq console's model list (`qwen/qwen3.8-27b` at the time of writing) |
| Cloud base URL box in Settings is empty | Type `https://api.groq.com/openai/v1` back in before clicking Save, or click Cancel |
| Nothing is transcribed | Pick the right microphone in Settings > General |
| Dictation is slow | Check the timing in `%APPDATA%\Textureng\textureng.log` (`stt` = speech, `cleanup` = AI), then use a smaller model or the cloud option for the slow step |
| Text doesn't appear in one program | That program probably runs as administrator; Windows doesn't allow pasting into it from a normal app |
| `ctrl+win` clashes with another tool | Change the hotkeys in Settings > General |

## Uninstalling

### Installed from source (Git or ZIP)

Open PowerShell in the TexTurEng folder (for example `cd C:\Textureng`) and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File uninstall.ps1
```

It first lists everything it will remove and asks you to type `YES`. It removes:

- the program folder (including its `.venv`) and the **TexTurEng** desktop shortcut;
- the "Start with Windows" entry, and closes TexTurEng if it is running;
- settings, history, the log and the read-aloud voices (`%APPDATA%\Textureng`);
- the saved cloud API key in Windows Credential Manager;
- the downloaded Whisper speech model (about 1.6 GB).

Options: add `-WhatIf` to only see the list without removing anything, `-KeepSettings`
to keep your settings and history (useful before a fresh reinstall), or
`-KeepSpeechModel` to keep the speech model. The script refuses to run from a folder
that is not TexTurEng. It ends with `UNINSTALL OK`.

### Installed with the installer

Windows Settings → Apps → Installed apps → **TexTurEng** → **Uninstall**. This removes
the program, its shortcuts and its "Start with Windows" entry. To remove everything
else as well, delete the folder `%APPDATA%\Textureng` (paste it into File Explorer's
address bar), the **Textureng** entry in Control Panel → Credential Manager → Windows
Credentials, and the `models--…faster-whisper…` folder in
`%USERPROFILE%\.cache\huggingface\hub`.

### Not removed

Ollama, its models and Python are separate programs that other software may use.
Remove them yourself if you no longer need them: Ollama and Python under Windows
Settings → Apps (Ollama's models are in `%USERPROFILE%\.ollama`), or remove just one
model with `ollama rm gemma3:12b`.

## For developers

```powershell
.venv\Scripts\python.exe -m pytest tests -q
.venv\Scripts\python.exe -m textureng --wav tests\assets\english.wav --profile email
.venv\Scripts\python.exe -m textureng --wav tests\assets\english.wav --translate auto
```

`installer\build.ps1` builds a standalone installer with PyInstaller and Inno Setup.
Prebuilt installers are not code-signed, so Windows SmartScreen or Smart App Control may
block them; installing from source as above avoids that.

## Credits

Built with [faster-whisper](https://github.com/SYSTRAN/faster-whisper),
[Ollama](https://ollama.com), Google's Gemma models,
[PySide6](https://doc.qt.io/qtforpython-6/), [pynput](https://github.com/moses-palmer/pynput)
and [sounddevice](https://python-sounddevice.readthedocs.io/). TexTurEng is an
independent project and is not affiliated with any of them.

**Read-aloud voices.** Installing from source uses [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)
(Apache-2.0), which includes [espeak-ng](https://github.com/espeak-ng/espeak-ng) (GPL-3.0),
to run [Piper](https://github.com/rhasspy/piper) voices. The voices are downloaded on
first use and keep their own licences: the default English voice (LJ) is trained on
public-domain recordings; for the default Turkish voice (Fahrettin) no licence for its
recordings is published, so treat it as suitable for personal use. For commercial use
choose the Turkish voice Fettah (CC0 recordings) in Settings → Voice; hover over a voice
to see its licence. The prebuilt installer leaves sherpa-onnx out and reads aloud with
the voices built into Windows (for Turkish, add a Turkish voice in Windows Settings →
Time & language → Speech).

## License

[MIT](LICENSE) © 2026 Bulent Baslar
