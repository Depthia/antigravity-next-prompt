<div align="center">
  <img src="./assets/logo.svg" alt="Antigravity Next-Prompt Suggester Logo" width="76" height="76" />
  <h1>Antigravity Next-Prompt Suggester</h1>
  <p><strong>MIT 开源 · 零第三方依赖 · 为 Google Antigravity 打造的多协议「下一句预测」插件</strong></p>

  <p>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
    <a href="https://github.com/Depthia/antigravity-next-prompt/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/release-v1.0.0-6c82ff.svg" alt="Release v1.0.0" /></a>
    <img src="https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg" alt="Node.js >= 20" />
    <img src="https://img.shields.io/badge/dependencies-0-success.svg" alt="Zero Dependencies" />
  </p>

  <p>
    <strong>简体中文</strong> · <a href="./README.en.md">English</a>
  </p>

  <p>
    <a href="#界面预览">界面预览</a> ·
    <a href="#核心特性">核心特性</a> ·
    <a href="#支持协议矩阵">支持协议</a> ·
    <a href="#系统架构与隐私安全">架构安全</a> ·
    <a href="#安装指南">安装指南</a> ·
    <a href="#使用示例4-步上手">使用示例</a> ·
    <a href="#常见问题-faq">FAQ</a>
  </p>
</div>

---

## 简介

**Antigravity Next-Prompt Suggester** 是一个基于 **Antigravity 官方 Plugin + MCP App（SEP-1865）规范** 开发的轻量级开源插件：
- 在每轮对话回复下方自动生成 **3 条贴合上下文、可一键点击发送的「下一句预测」胶囊建议**；
- 支持自由配置和切换 **OpenAI 兼容 / OpenAI Responses / Anthropic Claude / Google Gemini / Ollama** 等多种协议的 API 密钥；
- 将可视化设置面板直接整合到 **Antigravity「设置」左侧栏（`✦ Next-Prompt 预测`）** 与 **侧栏 / 辅助面板 `+` 菜单**，支持 **JSON 批量导入/导出** 与 **在线试跑延迟测试**。

---

## 界面预览

### 1. 对话回复下方：3 条可点击「下一句预测」胶囊
点击任意一条胶囊即通过 SEP-1865 `ui/message` 直接发送到当前对话，也可以点击 **「换一批」** 重新生成建议：

<p align="center">
  <img src="./assets/preview-pills.svg" alt="Next-Prompt 3 条预测胶囊预览" width="840" />
</p>

### 2. Antigravity 设置侧栏内嵌：多协议 API 密钥与导入管理
打开 Antigravity **设置**，即可在左侧栏 `浏览器` 下方看到 **`✦ Next-Prompt 预测`**，一站式管理多组 API 配置、测试 3 条预测与 JSON 批量导入：

<p align="center">
  <img src="./assets/preview-settings.svg" alt="Antigravity 设置内嵌 Next-Prompt 预测设置界面" width="860" />
</p>

---

## 核心特性

- **零第三方依赖（0 Dependencies）**：仅使用 Node.js 20+ 原生 `fetch`、`WebSocket` 与 `node:test`，无需 `npm install`，下载即用。
- **双入口可视化设置**：
  - **Antigravity「设置」左侧栏原生融入**：插件服务端自动读取 `DevToolsActivePort` 并通过 `Runtime.addBinding` 回环桥接挂载设置项，不修改 Antigravity 安装目录，不开放额外 HTTP 端口。
  - **官方 MCP App 面板**：也可从左侧全局栏或右侧面板 `+` 菜单直接打开 **「Next-Prompt 设置」**。
- **多协议与 8 套内置预设**：开箱内置 DeepSeek、OpenAI Chat、OpenAI Responses、Google Gemini、Anthropic Claude、OpenRouter、硅基流动（SiliconFlow）、Ollama 本地模型 8 套模板。
- **智能批量导入 / 导出**：支持导入单条 Provider JSON、Provider 数组或完整备份配置，支持「合并导入」与「覆盖导入」。
- **严格本地密钥隔离**：所有配置读写与连通性测试工具均声明 `visibility: ["app"]`，API Key 仅保存在本机 `${PLUGIN_DATA}/providers.json`，**绝不进入对话模型上下文**。

---

## 支持协议矩阵

| 协议标识 (`protocol`) | 对应接口路径 | 典型适用服务 |
| :--- | :--- | :--- |
| `openai` | `POST /v1/chat/completions` | OpenAI、DeepSeek、OpenRouter、硅基流动、OneAPI / NewAPI、Groq、vLLM、Ollama、LM Studio |
| `openai-responses` | `POST /v1/responses` | OpenAI Responses API（如 `gpt-4.1-mini` 等） |
| `anthropic` | `POST /v1/messages` | Anthropic Claude 官方及兼容中转 |
| `gemini` | `POST /v1beta/models/{model}:generateContent` | Google Gemini 官方 REST API |

---

## 系统架构与隐私安全

<p align="center">
  <img src="./assets/architecture.svg" alt="Next-Prompt Suggester 系统架构图" width="860" />
</p>

1. **宿主物理绝缘**：绝不修改 Antigravity 的 `app.asar` 或安装包文件，插件关闭后自动卸载设置侧栏。
2. **密钥零泄露**：配置面板与本地 Node 服务通过 `visibility: ["app"]` 和回环 `Runtime.addBinding` 通信，对话大模型无法读取您的 API Key。
3. **跨平台支持**：同一套源码同时兼容 **Windows / macOS / Linux**，已配备 GitHub Actions 双平台自动测试流水线。

---

## 安装指南

### 环境要求
- **Node.js >= 20.0.0**（零 `npm install` 依赖）
- **Google Antigravity** 桌面端

### 方式一：下载 Release 压缩包安装（推荐，无需 Git）

1. 前往 [Releases v1.0.0](https://github.com/Depthia/antigravity-next-prompt/releases/tag/v1.0.0) 下载 **`antigravity-next-prompt-v1.0.0.zip`** 并解压到任意目录。
2. **Windows**：在解压目录打开 PowerShell 执行：
   ```powershell
   npm run install:win
   ```
   *(会自动同步插件到 `%USERPROFILE%\.gemini\config\plugins\next-prompt-suggester` 并启用 Antigravity「设置」侧栏入口。)*
3. **macOS / Linux**：在解压目录终端执行：
   ```bash
   chmod +x scripts/install-unix.sh
   ./scripts/install-unix.sh
   ```

### 方式二：通过 Git 源码克隆安装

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

## 使用示例（4 步上手）

### 第 1 步：在 Antigravity 中确认插件已启用
打开 Antigravity -> **自定义扩展 / Plugins**，确认 **`Next-Prompt Suggester`** 处于开启状态。

### 第 2 步：在 Antigravity「设置」中配置或导入 API 密钥
打开 Antigravity **设置**，点击左侧栏 `浏览器` 下方的 **`✦ Next-Prompt 预测`**（或在右侧面板 `+` 菜单打开 **「Next-Prompt 设置」**）：

- **单条配置**：选择预设（如 `DeepSeek (OpenAI 兼容)`、`Google Gemini`、`Anthropic Claude` 或 `Ollama 本地模型`）-> 填写 API Key -> 点击 **「保存配置」**。
- **JSON 批量导入**：在页面底部的「批量导入 / 导出」框中粘贴如下 JSON，点击 **「合并导入」** 即可一次导入多套不同协议的 API：

```json
[
  {
    "name": "DeepSeek 快捷预测",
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
    "name": "Ollama 本地模型（无需 Key）",
    "protocol": "openai",
    "baseUrl": "http://127.0.0.1:11434/v1",
    "apiKey": "",
    "model": "qwen2.5:7b"
  }
]
```

### 第 3 步：在线测试 3 条预测效果
点击设置页中的 **「测试连接并试跑 3 条预测」**，若配置正确，几百毫秒内即可看到实测延迟与 3 条试跑预测胶囊，确认无误后点击 **「保存配置」**。

### 第 4 步：在对话中自动触发与一键发送
新开一个 Antigravity 对话，完成任意开发/调试/调研轮次后，回复下方会自动出现 **3 条可点击的下一句预测胶囊**：
- **点击任意一条胶囊**：直接作为下一轮提问发送到当前对话；
- **点击「换一批」**：不消耗主对话上下文，直接调用所选小模型重新生成 3 条建议。

---

## 目录结构

```text
antigravity-next-prompt/
├── plugin.json                      # Antigravity 官方插件清单
├── mcp_config.json                  # MCP App 服务端启动配置
├── assets/                          # 图标与 README 矢量展示图
├── src/
│   ├── server.mjs                   # 零依赖 JSON-RPC 2.0 MCP App 服务端
│   ├── providers.mjs                # 多协议 LLM 请求与 3 条预测解析引擎
│   ├── config-store.mjs             # 本地持久化与 JSON 批量导入/导出
│   ├── ui-pills.mjs                 # 内联 3 预测胶囊前端界面
│   ├── ui-settings.mjs              # MCP App 设置前端界面
│   ├── settings-bridge.mjs          # Antigravity 设置侧栏 CDP 回环桥接
│   └── settings-injector.mjs        # 零 innerHTML 设置侧栏注入器
├── skills/next-prompt-settings/     # 插件内置技能说明
├── rules/AGENTS.md                  # 预测触发规则
├── scripts/                         # Windows / macOS / Linux 一键安装脚本
└── test/plugin.test.mjs             # 内置 node:test 单元与端到端测试
```

---

## 常见问题 FAQ

- **Q：推荐使用什么模型做下一句预测？**
  - 推荐使用响应快、成本极低的轻量模型（如 `deepseek-chat`、`gpt-4o-mini`、`gemini-2.5-flash`、`claude-3-5-haiku-latest` 或本地 Ollama `qwen2.5:7b`），单次预测通常在 300–800ms 内完成。
- **Q：如果只想用纯官方 MCP App，不想挂载「设置」侧栏怎么办？**
  - 设置环境变量 `NEXT_PROMPT_DISABLE_SETTINGS_BRIDGE=1` 即可；Windows 上也可执行：
    ```powershell
    powershell -NoProfile -ExecutionPolicy Bypass -File scripts/install-local.ps1 -UninstallBridge
    ```
- **Q：如何运行本地测试？**
  - 在项目根目录运行 `npm test`（无需安装任何依赖）。

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎 Star、Fork、PR 与二次开发。
