# Changelog

All notable changes to **Antigravity Next-Prompt Suggester** will be documented in this file.

## [1.0.0] - 2026-12-09

### Added
- Clean-room MIT-licensed Antigravity Plugin (`plugin.json`, `mcp_config.json`, `skills/`, `rules/AGENTS.md`).
- Zero-dependency Node.js 20+ MCP App server (`src/server.mjs`) with strict local secret isolation (`visibility: ["app"]`).
- Multi-protocol prediction engine (`src/providers.mjs`) supporting:
  - OpenAI Chat Completions compatible (`/v1/chat/completions`) — OpenAI, DeepSeek, OpenRouter, SiliconFlow, OneAPI/NewAPI, Ollama, vLLM
  - OpenAI Responses API (`/v1/responses`)
  - Anthropic Claude Messages API (`/v1/messages`)
  - Google Gemini REST API (`:generateContent`)
- Inline 3-pill follow-up suggestion UI (`ui://next-prompt/pills.html`) with 1-click `ui/message` send and regenerate button.
- Built-in Antigravity Settings UI (`ui://next-prompt/settings.html`) + native Antigravity Settings sidebar integration (`src/settings-bridge.mjs` & `src/settings-injector.mjs`) via loopback CDP `Runtime.addBinding`.
- JSON bulk import/export (single provider, provider array, or full backup) and live connection testing with latency readout.
- Cross-platform install scripts (`scripts/install-local.ps1` for Windows, `scripts/install-unix.sh` for macOS/Linux) and `node --test` CI suite.
