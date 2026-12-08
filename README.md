# Antigravity Next-Prompt Suggester

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Release v1.0.0](https://img.shields.io/badge/release-v1.0.0-blue.svg)](https://github.com/Depthia/antigravity-next-prompt/releases/tag/v1.0.0)
[![Node.js >= 20](https://img.shields.io/badge/node-%3E%3D20.0.0-brightgreen.svg)](https://nodejs.org/)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-success.svg)](./package.json)

一个 **MIT 开源、零第三方依赖** 的 **Google Antigravity 插件（Plugin + MCP App）**。  
在每轮对话回复下方生成 **3 条可一键点击发送的「下一句预测」胶囊建议**，并将多协议 API 密钥管理面板直接集成进 **Antigravity 设置侧栏** 与 **MCP App 设置页**。

```text
╭──────────────────────────────────────────╮
│  帮我查看当前还剩下哪些技能            →  │
╰──────────────────────────────────────────╯
╭──────────────────────────────────────────╮
│  把备份文件夹也一起彻底删掉吧          →  │
╰──────────────────────────────────────────╯
╭──────────────────────────────────────────╮
│  执行 /compact 刷新一下技能列表        →  │
╰──────────────────────────────────────────╯
```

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

## 安装指南

### 环境要求
- **Node.js >= 20.0.0**（无需执行 `npm install`，零第三方依赖）
- **Google Antigravity** 桌面端

### 方式一：下载 Release 压缩包安装（最推荐，无需 Git）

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

## 高级选项与卸载

- **仅使用纯 MCP App 模式（禁用设置侧栏注入）**：设置环境变量 `NEXT_PROMPT_DISABLE_SETTINGS_BRIDGE=1`。
- **Windows 一键停止并移除设置侧栏桥接自启**：
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File scripts/install-local.ps1 -UninstallBridge
  ```
- **运行本地单元测试**：
  ```bash
  npm test
  ```

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎 Star、Fork、PR 与二次开发。
