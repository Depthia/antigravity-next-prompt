<div align="center">
  <img src="./assets/logo.svg" alt="Antigravity Next-Prompt Suggester Logo" width="76" height="76" />
  <h1>Antigravity Next-Prompt Suggester</h1>
  <p><strong>MIT-Licensed · Zero Dependencies · Multi-Protocol Next-Prompt Prediction Plugin for Google Antigravity</strong></p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
    <a href="https://github.com/Depthia/antigravity-next-prompt/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/release-v1.0.0-6c82ff.svg" alt="Release v1.0.0" /></a>
    <img src="https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg" alt="Node.js >= 20" />
    <img src="https://img.shields.io/badge/dependencies-0-success.svg" alt="Zero Dependencies" />
  </p>

  <p>
    <a href="./README.md">简体中文</a> · <strong>English</strong>
  </p>

  <p>
    <a href="#visual-preview">Preview</a> ·
    <a href="#key-features">Features</a> ·
    <a href="#supported-protocols">Protocols</a> ·
    <a href="#architecture--privacy">Architecture</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#quick-start-4-steps">Usage</a> ·
    <a href="#faq">FAQ</a>
  </p>
</div>

---

## Overview

**Antigravity Next-Prompt Suggester** is a lightweight, open-source plugin built on the official **Google Antigravity Plugin + MCP App (SEP-1865)** architecture:
- Automatically predicts **3 context-aware, 1-click follow-up prompt pills** right below each assistant reply;
- Supports bringing your own API keys across **OpenAI-compatible / OpenAI Responses / Anthropic Claude / Google Gemini / Ollama** endpoints;
- Integrates a native visual settings panel directly into **Antigravity Settings (`✦ Next-Prompt 预测`)** as well as the **sidebar / `+` auxiliary pane menu**, complete with **JSON bulk import/export** and **live connection testing**.

---

## Visual Preview

### 1. Inline 3-Pill Next-Prompt Suggestions
Click any pill to send it immediately to the active conversation via SEP-1865 `ui/message`, or click **Regenerate** for fresh suggestions:

<p align="center">
  <img src="./assets/preview-pills.svg" alt="Next-Prompt 3 clickable suggestion pills preview" width="840" />
</p>

### 2. Built-In Antigravity Settings Integration
Open **Antigravity Settings** and select **`✦ Next-Prompt 预测`** below `Browser` to manage multiple providers, test 3 live predictions, and bulk-import/export JSON configs:

<p align="center">
  <img src="./assets/preview-settings.svg" alt="Antigravity Settings integrated Next-Prompt panel" width="860" />
</p>

---

## Key Features

- **Zero Dependencies**: Powered purely by Node.js 20+ built-in `fetch`, `WebSocket`, and `node:test`. No `npm install` required.
- **Dual Settings Entrypoints**:
  - **Native Antigravity Settings Sidebar**: Automatically discovers `DevToolsActivePort` and binds via loopback `Runtime.addBinding` — zero host binary edits and zero extra HTTP ports.
  - **Official MCP App Panel**: Also accessible from the left sidebar (`global`) or side pane `+` menu (`aux_pane`).
- **Multi-Protocol & 8 Built-In Presets**: Ready-to-use templates for DeepSeek, OpenAI Chat, OpenAI Responses, Google Gemini, Anthropic Claude, OpenRouter, SiliconFlow, and local Ollama.
- **Smart JSON Import / Export**: Supports importing a single provider object, a provider array, or a full backup file in either Merge or Replace mode.
- **Strict Local Secret Isolation**: All config and test tools declare `visibility: ["app"]`. Your API keys stay strictly on local disk (`${PLUGIN_DATA}/providers.json`) and are **never exposed to the conversation model**.

---

## Supported Protocols

| Protocol (`protocol`) | Endpoint Path | Compatible Providers |
| :--- | :--- | :--- |
| `openai` | `POST /v1/chat/completions` | OpenAI, DeepSeek, OpenRouter, SiliconFlow, OneAPI / NewAPI, Groq, vLLM, Ollama, LM Studio |
| `openai-responses` | `POST /v1/responses` | OpenAI Responses API (e.g. `gpt-4.1-mini`) |
| `anthropic` | `POST /v1/messages` | Anthropic Claude & compatible proxies |
| `gemini` | `POST /v1beta/models/{model}:generateContent` | Google Gemini REST API |

---

## Architecture & Privacy

<p align="center">
  <img src="./assets/architecture.svg" alt="Next-Prompt Suggester Architecture Diagram" width="860" />
</p>

1. **Zero Host File Modification**: Never touches Antigravity's `app.asar` or installation directory; disabling the plugin cleanly tears down the Settings sidebar entry.
2. **Local Secret Isolation**: Settings UI talks to the local Node server via `visibility: ["app"]` tools and loopback `Runtime.addBinding` — API keys never enter LLM chat context.
3. **Cross-Platform**: Works across **Windows, macOS, and Linux** with automated GitHub Actions CI (`node --test`).

---

## Installation

### Prerequisites
- **Node.js >= 20.0.0** (zero external npm packages)
- **Google Antigravity** desktop app

### Option 1: Install from Release Archive (Recommended)

1. Download **`antigravity-next-prompt-v1.0.0.zip`** from [Releases v1.0.0](https://github.com/Depthia/antigravity-next-prompt/releases/tag/v1.0.0) and extract it.
2. **Windows** (PowerShell inside extracted folder):
   ```powershell
   npm run install:win
   ```
3. **macOS / Linux** (Terminal inside extracted folder):
   ```bash
   chmod +x scripts/install-unix.sh
   ./scripts/install-unix.sh
   ```

### Option 2: Clone from Source

```powershell
# Windows
git clone https://github.com/Depthia/antigravity-next-prompt.git
cd antigravity-next-prompt
npm run install:win
```

```bash
# macOS / Linux
git clone https://github.com/Depthia/antigravity-next-prompt.git
cd antigravity-next-prompt
chmod +x scripts/install-unix.sh
./scripts/install-unix.sh
```

---

## Quick Start (4 Steps)

### Step 1: Enable the Plugin
Open Antigravity -> **Customizations / Plugins** and make sure **`Next-Prompt Suggester`** is enabled.

### Step 2: Configure or Bulk-Import API Providers
Open **Antigravity Settings** and click **`✦ Next-Prompt 预测`** below `Browser` (or open **Next-Prompt Settings** from the side pane `+` menu):
- Pick a preset (DeepSeek, OpenAI, Gemini, Anthropic, Ollama, etc.), enter your API key, and click **Save**; OR
- Paste a JSON array into the **Bulk Import / Export** box and click **Merge Import**:

```json
[
  {
    "name": "DeepSeek Fast Predict",
    "protocol": "openai",
    "baseUrl": "https://api.deepseek.com/v1",
    "apiKey": "sk-your-deepseek-key",
    "model": "deepseek-chat"
  },
  {
    "name": "OpenAI GPT-4o mini",
    "protocol": "openai",
    "baseUrl": "https://api.openai.com/v1",
    "apiKey": "sk-your-openai-key",
    "model": "gpt-4o-mini"
  },
  {
    "name": "Anthropic Claude Haiku",
    "protocol": "anthropic",
    "baseUrl": "https://api.anthropic.com/v1",
    "apiKey": "sk-ant-your-key",
    "model": "claude-3-5-haiku-latest"
  },
  {
    "name": "Google Gemini Flash",
    "protocol": "gemini",
    "baseUrl": "https://generativelanguage.googleapis.com/v1beta",
    "apiKey": "AIza-your-gemini-key",
    "model": "gemini-2.5-flash"
  },
  {
    "name": "Ollama Local (No Key Required)",
    "protocol": "openai",
    "baseUrl": "http://127.0.0.1:11434/v1",
    "apiKey": "",
    "model": "qwen2.5:7b"
  }
]
```

### Step 3: Test Connection & Preview 3 Predictions
Click **Test Connection** in the Settings panel to verify latency and preview 3 live generated suggestion pills, then click **Save**.

### Step 4: Enjoy 1-Click Follow-Up Predictions
Start a new Antigravity conversation. After any substantive turn, **3 clickable prediction pills** appear below the reply — click any pill to send it immediately, or click **Regenerate** for another batch.

---

## Project Structure

```text
antigravity-next-prompt/
├── plugin.json                      # Antigravity plugin manifest
├── mcp_config.json                  # MCP App server configuration
├── assets/                          # Logo and README SVG visuals
├── src/
│   ├── server.mjs                   # Zero-dependency JSON-RPC 2.0 MCP App server
│   ├── providers.mjs                # Multi-protocol LLM client & 3-pill parser
│   ├── config-store.mjs             # Local persistence & JSON bulk import/export
│   ├── ui-pills.mjs                 # Inline 3-pill MCP App UI
│   ├── ui-settings.mjs              # MCP App Settings UI
│   ├── settings-bridge.mjs          # Loopback CDP bridge for Settings sidebar
│   └── settings-injector.mjs        # Zero-innerHTML Settings sidebar injector
├── skills/next-prompt-settings/     # Plugin skill instructions
├── rules/AGENTS.md                  # Prediction trigger rule
├── scripts/                         # Windows & macOS/Linux installers
└── test/plugin.test.mjs             # Built-in node:test suite
```

---

## FAQ

- **Q: Which models work best for next-prompt prediction?**
  - Fast, low-cost models such as `deepseek-chat`, `gpt-4o-mini`, `gemini-2.5-flash`, `claude-3-5-haiku-latest`, or local Ollama `qwen2.5:7b` typically respond in 300–800ms.
- **Q: Can I disable the Settings sidebar bridge and use pure MCP App mode only?**
  - Yes! Set `NEXT_PROMPT_DISABLE_SETTINGS_BRIDGE=1`, or on Windows run:
    ```powershell
    powershell -NoProfile -ExecutionPolicy Bypass -File scripts/install-local.ps1 -UninstallBridge
    ```
- **Q: How do I run the test suite?**
  - Run `npm test` in the repository root (no installation needed).

---

## License

Released under the [MIT License](./LICENSE). Contributions, forks, and PRs are welcome!
