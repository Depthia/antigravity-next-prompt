# Antigravity Next-Prompt Suggester

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Node.js >= 20](https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg)](https://nodejs.org/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success.svg)](./package.json)

一个 **MIT 开源、零第三方依赖** 的 **Google Antigravity 插件（Plugin + MCP App）**。  
在每轮对话回复下方生成 **3 条可一键点击发送的「下一句预测」胶囊建议**，并将多协议 API 密钥管理面板直接集成进 **Antigravity 设置侧栏** 与 **MCP App 设置页**。

---

## 核心特性

- **3 条内联预测栏位（`ui://next-prompt/pills.html`）**：深色圆角胶囊 + `→` 箭头，点击直接通过 SEP-1865 `ui/message` 发送至当前对话，支持一键「换一批」。
- **双入口可视化设置界面**：
  - **Antigravity「设置」左侧栏原生融入**：打开 Antigravity 设置即可在 `浏览器` 下方看到 **`✦ Next-Prompt 预测`**（由插件内置 `Runtime.addBinding` 回环桥接自动挂载，无需改宿主安装包，零额外 HTTP 端口）。
  - **Antigravity 侧栏 / 辅助面板 `+` 入口**：支持通过官方 MCP App (`ui://next-prompt/settings.html`) 打开同一套设置界面。
- **多协议 API 密钥自由切换**：
  - `openai`：OpenAI Chat Completions 兼容协议（OpenAI、DeepSeek、OpenRouter、硅基流动、OneAPI/NewAPI、Ollama、vLLM 等）
  - `openai-responses`：OpenAI Responses API (`/v1/responses`)
  - `anthropic`：Anthropic Claude Messages API (`/v1/messages`)
  - `gemini`：Google Gemini REST API (`:generateContent`)
- **批量导入 / 导出与在线试跑**：支持单条配置、Provider 数组或完整备份 JSON 的合并/覆盖导入，内置「测试连接并试跑 3 条预测」及延迟统计。
- **本地密钥隔离**：所有配置读写工具声明 `visibility: ["app"]`，API Key 仅保存在本地 `${PLUGIN_DATA}/providers.json`，绝不进入对话模型上下文。

---

## 快速安装

### 环境要求
- `Node.js >= 20`（无需 `npm install`）

### Windows 一键安装
```powershell
git clone https://github.com/Depthia/antigravity-next-prompt.git
cd antigravity-next-prompt
npm run install:win
```

### macOS / Linux 一键安装
```bash
git clone https://github.com/Depthia/antigravity-next-prompt.git
cd antigravity-next-prompt
chmod +x scripts/install-unix.sh
./scripts/install-unix.sh
```

> 若仅需纯 MCP App 模式、不挂载设置侧栏，可设置环境变量 `NEXT_PROMPT_DISABLE_SETTINGS_BRIDGE=1`；Windows 上也可执行 `powershell -File scripts/install-local.ps1 -UninstallBridge` 停止独立桥接进程。

---

## 支持的 JSON 批量导入示例

```json
[
  {
    "name": "DeepSeek 快捷预测",
    "protocol": "openai",
    "baseUrl": "https://api.deepseek.com/v1",
    "apiKey": "sk-your-key",
    "model": "deepseek-chat"
  },
  {
    "name": "Anthropic Claude",
    "protocol": "anthropic",
    "baseUrl": "https://api.anthropic.com/v1",
    "apiKey": "sk-ant-your-key",
    "model": "claude-3-5-haiku-latest"
  },
  {
    "name": "Google Gemini",
    "protocol": "gemini",
    "baseUrl": "https://generativelanguage.googleapis.com/v1beta",
    "apiKey": "AIza-your-key",
    "model": "gemini-2.5-flash"
  }
]
```

---

## 本地测试

```bash
npm test
```

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎 Fork、PR 与二次开发。
