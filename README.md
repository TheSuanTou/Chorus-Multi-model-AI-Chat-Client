# Chorus

**简洁、原生感的多模型 AI 聊天客户端**  
Android · 单文件网页版 · 本地优先

Chorus 是一个本地优先的多模型 AI 聊天客户端，面向 Android 和浏览器。你可以把 OpenAI、DeepSeek、Gemini、Qwen、Claude、Ollama 等服务放进同一个界面，随时切换模型；会话、设置、API Key 和用量统计只保存在设备本地，不需要注册账号，也没有中转服务器。

> 当前版本：**1.0.5**。设计和开发受到 Cherry Studio 与 Google Material 3 的启发；本项目与它们没有关联。

## 功能

### 多模型，多协议

- 支持同时添加多个模型，一键切换；当前模型显示在顶部。
- 内置 OpenAI、DeepSeek、Gemini、Qwen、Claude、Ollama 预设，也可添加任意 OpenAI 兼容接口。
- 支持 **OpenAI Chat Completions**、**OpenAI Responses**、**Anthropic Messages** 三种协议。
- 自定义 Base URL、模型 ID、API Key、温度、最大 Token 与额外请求头；支持从接口获取模型列表。
- 支持图片输入（JPG/PNG/WebP）、文本文件（.txt/.md/.csv/.json）以及推理强度选择。
- 没有配置模型时也可以体验本地示例回复（不会调用真实接口）。

### 聊天体验

- 流式回复逐步显示，可随时停止；接口兼容性不佳时可关闭流式。
- Markdown 渲染支持代码块、表格、列表、引用、删除线等，并使用 DOMPurify 过滤。
- 复制回复、编辑并另存为分支、重新生成；若接口返回推理内容则折叠展示。
- 对话搜索、首条消息自动命名、删除、对话分支；上下文轮数可配置。
- 消息操作和模型切换都使用自定义圆角菜单，避免浏览器原生控件。

### 界面与 Android 体验

- Material 3 风格圆角界面，支持浅色、深色和跟随系统。
- 在支持的 Android 版本上可跟随壁纸动态取色。
- 自定义聊天字号（四档）、回车发送、流式回复和历史上下文轮数。
- Android 壳提供原生文件选择、剪贴板、返回键/手势关闭弹层、键盘弹出布局适配。
- 非输入区域禁用文本选择、长按菜单与页面缩放，隐藏滚动条，让 WebView 更接近原生应用。

### 本地优先与可迁移

- 会话、偏好和用量统计保存在 localStorage；不依赖 Chorus 后端。
- 支持导出全部对话为 JSON（手动备份），以及导入/合并备份；备份不包含 API Key。
- 查看单个对话或本机累计的请求数、Token、字符数和时延；接口未上报 usage 时给出估算值。
- 本地存储不可用或空间不足时会提醒先导出对话。

## 下载与使用

- **Android**：前往 [Releases](../../releases/latest) 下载最新 APK。需要 Android 8.0 或更高版本；安装时允许“安装未知应用”。仓库根目录也保留了当前构建的 [`Chorus.apk`](Chorus.apk)。
- **网页版**：下载或用浏览器打开 [`Chorus.html`](Chorus.html)；也可以把这个单文件放到任意静态托管（如 GitHub Pages）。

> 网页版直接由浏览器请求模型接口，是否可用取决于服务商的 CORS 配置；Android 版通过内置网络桥接请求，不依赖浏览器 CORS。安卓壳出于安全只接受 HTTPS 接口；Ollama 等本机 HTTP 服务请使用网页版。

## 配置模型

1. 打开左侧栏的「设置」→「模型管理」→「添加模型」。
2. 选择预设或直接填写 Base URL、模型 ID 和 API Key；按接口选择协议。
3. 需要时展开高级选项，填写温度、最大 Token 或自定义请求头。
4. 保存后回到对话，点击顶部的模型名称即可切换。

| 服务 | 协议 | Base URL 示例 |
| --- | --- | --- |
| OpenAI 或兼容服务 | OpenAI | `https://api.openai.com/v1` |
| DeepSeek | OpenAI | `https://api.deepseek.com/v1` |
| Gemini | OpenAI | `https://generativelanguage.googleapis.com/v1beta/openai` |
| 通义千问 | OpenAI | `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| Claude | Anthropic | `https://api.anthropic.com/v1` |
| Ollama（本机网页版） | OpenAI | `http://localhost:11434/v1` |

模型 ID 请填写服务商提供的实际名称；不同账号和地区可用的模型可能不同。

## 隐私与数据

- Chorus 没有账号系统和云端后端；聊天记录、API Key、设置和用量统计保存在当前设备（浏览器或 App 的 WebView 本地存储）。
- 消息会直接发送到你配置的模型接口，由相应服务商处理；请阅读服务商的隐私政策。
- API Key 以明文形式保存在本地存储中，建议使用单独创建的 Key 并定期更换；不要在公共设备上长期保存。
- 卸载 App 或清除站点数据会删除本地会话，操作前可在「设置 → 数据」导出备份；Android 版与网页版的本地存储互不相通。

## 项目结构

```text
index.html / style.css     界面与样式
app.js                     对话、消息操作与用量界面
model.js                   多模型管理与各协议请求
history.js / usage.js      会话存储与本地统计
preferences.js / theme.js  设置与外观
choices.js / drawer.js     菜单与侧栏交互
android/                   Android WebView 壳与打包脚本
build.py                   生成单文件 Chorus.html
test/                      单元测试与 Android 集成测试
```

## 开发与构建

```bash
# 生成单文件网页版
python3 build.py

# 构建并签名 Android APK（默认使用 SDK=/tmp/sdk）
bash android/apk.sh
```

Android 打包脚本使用 Android SDK 的 `android.jar`、`ecj.jar`、`dx.jar`，以及 PATH 中的 `aapt`、`apksigner` 等工具；首次运行时会生成签名密钥 `~/.qingkong/key.p12`。如果你有标准的 Android 工程环境，也可以复用本仓库的 `android/` 源码和资源。

测试脚本在 `test/`，需要 Node.js、Python 和 `jsdom`：

```bash
npm install --no-save jsdom
NODE_PATH=$PWD/node_modules node --test test/history.test.cjs test/model.test.cjs test/preferences.cjs
NODE_PATH=$PWD/node_modules node test/android.integration.cjs
```

## 已知限制

- 仅提供 Android 客户端与浏览器版，没有 iOS、Windows 或 macOS 原生客户端。
- 没有云端同步；不同设备上的会话需要手动导出/导入。
- 不同模型服务商对参数、流式、图片和推理内容支持不同；实际行为以接口为准。
- Android 壳只允许 HTTPS 模型接口。

## 致谢

- 交互和视觉灵感来自 [Cherry Studio](https://github.com/CherryHQ/cherry-studio) 与 Google Material Design；本项目不是它们的官方产品。
- 界面图标来自 Lucide；Markdown 渲染使用 marked，HTML 过滤使用 DOMPurify；第三方依赖的版权归各自作者所有。
- 使用 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 辅助开发。

<details>
<summary>English</summary>

**Chorus** is a local-first, multi-model AI chat client for Android and the web. It supports OpenAI-compatible, Anthropic Messages, and OpenAI Responses protocols, multiple providers, custom endpoints, local conversation history, image/text attachments, usage statistics, and JSON backup/restore. The Android app is a lightweight WebView shell; the browser version is a single self-contained HTML file. API keys and chats stay on the device.

</details>
