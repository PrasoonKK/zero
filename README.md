# Zero

**Free, local-first AI desktop assistant**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue.svg)](https://www.microsoft.com/windows)
[![Built with Electron](https://img.shields.io/badge/Built%20with-Electron-47848F.svg)](https://www.electronjs.org/)

Zero is a desktop AI assistant that runs its language model on your own machine with [Ollama](https://ollama.com). Typed chats go to that local model by default, and you don't need a cloud account.

### What goes online

| Feature | What is sent | When |
|---|---|---|
| Spoken replies | The text of each reply, to Microsoft's online voices, or to ElevenLabs if you add a key | Off until you turn on **Speak responses** |
| Voice input | Your recording, to Groq | Only when you add a Groq key and record |
| Auto-listen | Your microphone audio, to Chromium's online speech recognition | Only in **AUTO** listen mode |
| OpenRouter fallback | Your conversation and saved memories | Only when you add a key and Ollama is unreachable or fails |
| Weather | A request to wttr.in, which estimates your location from your IP address | When you ask for the weather |
| Plugins | Whatever the plugin sends | When you install and trigger one |
| Fonts and updates | Ordinary web requests to Google Fonts, and to GitHub for updates in installed builds | At startup |

---

## Features

- **Chat with memory** — Zero follows the current conversation, and keeps facts you ask it to remember between sessions. Conversations themselves are not saved
- **Agent mode** — Let Zero autonomously plan and execute multi-step tasks
- **Voice input** — Speak your prompts via Groq Whisper (free API)
- **Plugin system** — Extend Zero with custom JavaScript plugins
- **OpenRouter fallback** — Optionally route to cloud models when Ollama is offline
- **Light / dark themes** — Switch themes from the Settings panel
- **Accent color picker** — Personalize the UI color scheme
- **System commands** — Built-in commands for time, weather, file search, volume, git, and more — handled without the language model, except commit messages

---

## Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| [Node.js](https://nodejs.org) | 18 or higher | LTS recommended |
| [Ollama](https://ollama.com) | Latest | Must be running before starting Zero |
| [Git](https://git-scm.com) | Any | For cloning the repo |

---

## Quick Start

```bash
git clone https://github.com/PrasoonKK/zero.git
cd zero
npm install
npm run dev
```

Zero opens automatically. Make sure Ollama is running in the background first.

---

## Ollama Setup

Pull the recommended models before launching Zero:

```bash
# General chat
ollama pull mistral

# Code assistance
ollama pull codellama
```

You can use any model available on [ollama.com/library](https://ollama.com/library). Set your preferred models in Settings after launch.

---

## Configuration

Open **Settings** from the gear icon to configure Zero:

| Setting | Description |
|---|---|
| **Chat Model** | Ollama model used for general conversation (e.g. `mistral`) |
| **Coder Model** | Ollama model used in agent/code mode (e.g. `codellama`) |
| **OpenRouter API Key** | Optional fallback when Ollama is offline |
| **OpenRouter Model** | Model slug to use via OpenRouter (e.g. `mistralai/mistral-7b-instruct:free`) |
| **Groq API Key** | Required for voice input (free at [console.groq.com/keys](https://console.groq.com/keys)) |
| **Global Hotkey** | Keyboard shortcut to show/hide Zero (default: `Ctrl+Shift+A`). Restart Zero after changing it |
| **Speak responses** | Reads replies aloud using an online voice service (default: off) |
| **Theme** | `light` or `dark` |
| **Accent Color** | Hex color code for UI highlights |

Settings are stored at `%APPDATA%\zero-ai-assistant\zero-cache.json`.

---

## System Commands

These commands skip the language model, except `commit message`, which uses it to write the message:

| Command | Example | Description |
|---|---|---|
| `time` | `what's the time` | Current local time |
| `date` | `what's today's date` | Current date |
| `weather` | `weather` | Local weather (requires internet) |
| `open [app]` | `open notepad` | Launch an application |
| `find [file]` | `find report.pdf` | Search for a file |
| `volume up` | `volume up` | Increase system volume |
| `volume down` | `volume down` | Decrease system volume |
| `git status` | `git status` | Run git status. Add `in <folder>` to choose the folder |
| `git log` | `git log` | Recent git commits |
| `commit message` | `write commit message` | Generate a commit message from your changes |

---

## Voice Input

1. Get a free API key at [console.groq.com/keys](https://console.groq.com/keys)
2. Open Settings → paste the key in the **VOICE_INPUT** / Groq API Key field
3. Click the microphone icon to start recording
4. Click it again to transcribe and send

Voice transcription uses Groq's Whisper endpoint and is billed to your free Groq quota.

---

## Plugin Development

Plugins are JavaScript files placed in `%APPDATA%\zero-ai\plugins\`. Each plugin exports a trigger pattern and a handler:

```js
// %APPDATA%\zero-ai\plugins\hello.js
module.exports = {
  name: 'hello',
  triggers: ['hello', 'hi there'],
  async handler(input, api) {
    return `Hello! You said: ${input}`;
  }
};
```

Available API methods inside `handler`:

| Method | Description |
|---|---|
| `api.readFile(path)` | Read a file from disk |
| `api.listFiles(dir)` | List files in a directory |
| `api.http(url)` | Make a GET request and return the response as text |

See [docs/PLUGIN_DEVELOPMENT.md](docs/PLUGIN_DEVELOPMENT.md) for full documentation.

---

## Build for Production

```bash
npm run build:win
```

The installer is output to `dist/`. Requires Windows build tools.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Shift+A` | Show or hide Zero from anywhere. You can change this in Settings |
| `Enter` | Send the message |
| `Shift+Enter` | New line |
| `Escape` | Close Settings |

---

## Author

Built by [Prasoon Kumar Kashyap](https://github.com/PrasoonKK). The first commits show a different name because I made them on a family member's laptop.

---

## License

MIT — see [LICENSE](LICENSE) for details.
