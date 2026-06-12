# 🎬 AI 双语字幕视频翻译一键助手 | AI Bilingual Subtitle Video Translator

> **一句话/一键操作：** 将外语/中文视频转化为**带双语字幕的视频 + 双语字幕文件 + 多语种干净文稿**。
> **One-click / One-sentence:** Translate any video into a **bilingual-subtitled video + subtitle files + a clean transcript**. 

---
<img width="1882" height="942" alt="Snipaste_2026-06-12_23-08-19" src="https://github.com/user-attachments/assets/acfb8b43-b4d8-4901-bbc2-1bc901963096" />

## 📖 目录 | Table of Contents
- [中文说明](#-中文说明)
  - [✨ 核心特性](#-核心特性)
  - [🚀 快速开始 (WebUI)](#-快速开始-webui)
  - [🤖 AI 编程工具技能集成 (CLI)](#-ai-编程工具技能集成-cli)
  - [🔧 进阶配置与字体设置](#-进阶配置与字体设置)
- [English Guide](#-english-guide)
  - [✨ Features](#-features)
  - [🚀 Quick Start (WebUI)](#-quick-start-webui)
  - [🤖 AI Agent Skill Integration (CLI)](#-ai-agent-skill-integration-cli)
  - [🔧 Advanced Configuration](#-advanced-configuration)

---

# 🇨🇳 中文说明

## ✨ 核心特性

- **🚀 现代化极简 WebUI 界面**
  - **拖拽即用**：支持视频文件、字幕文件的拖拽与一键上传处理。
  - **多方向翻译**：支持“智能检测”、“英文 ➔ 中文”、“中文 ➔ 英文”、“中文 ➔ 日语”、“日语 ➔ 中文”、“中文 ➔ 西班牙语”等双向及多向翻译。
  - **实时字幕编辑器**：支持双击直接修改字幕文本与时间轴，并进行一键**“🔥 烧录预览”**。
  - **视频片段裁剪**：可视化双向滑块，直接选择起始时间点并快速裁剪下载所需视频片段。
  - **动画与样式**：支持烧录多种字幕动画样式（如：简约淡入淡出、活力缩放、弹跳、经典等）。
- **📐 智能屏幕自适应字号 (ASS)**
  - **横屏自适应**：横屏视频（如 16:9）自动匹配**中文 `24` / 英文 `15` (`{\fs15}`)** 字号，清爽饱满。
  - **竖屏自适应**：竖屏视频（如 9:16 抖音/短视频）自动匹配**中文 `11` / 英文 `7` (`{\fs7}`)** 字号，确保窄屏下不溢出不折行。
- **🛡️ 纯本地 / 混合云，安全且免费**
  - **Whisper 离线转写**：使用 `faster-whisper` (Windows/Linux) 或 `mlx-whisper` (macOS 苹果芯片 GPU 加速) 进行本地高质量转写，零 API 费用。
  - **翻译大模型支持**：支持本地 **Ollama** 模型（如 Qwen3.6、Gemma 4<img width="1882" height="942" alt="Snipaste_2026-06-12_23-08-19" src="https://github.com/user-attachments/assets/d3938670-cf68-4054-8280-c6558977a057" />
 等）或云端 [SiliconFlow (硅基流动)](https://cloud.siliconflow.cn/i/GpGhJbTG) / [AtlasCloud](https://www.atlascloud.ai?ref=VXHJP6) 极速 API 翻译。
- **📝 专业级字幕处理规范**
  - 自动过滤标点符号，智能合并或按语义断句（每行控制在 12 字内），术语保留英文。
  - **中文始终置顶 (Large Primary Font)**，外语在下 (Small Secondary Font)，主次分明，观感极佳。
  - 生成 `_bilingual.srt` / `_bilingual.ass` / `_{lang}.srt` 完整文件包。

---

## 🚀 快速开始 (WebUI)

```
       视频链接/本地文件 
             │
             ▼
┌───────────────────────────┐
│        1. 一键下载        │ (支持 yt-dlp 自动抓取)
└────────────┬──────────────┘
             ▼
┌───────────────────────────┐
│     2. 音频提取 & 转写    │ (Whisper 识别, 自动区分语种)
└────────────┬──────────────┘
             ▼
┌───────────────────────────┐
│     3. 智能翻译与润色     │ (Ollama / SiliconFlow / AtlasCloud)
└────────────┬──────────────┘
             ▼
┌───────────────────────────┐
│     4. 生成双语字幕 & 烧录 │ (横竖屏自适应字号, 动画特效)
└────────────┬──────────────┘
             ▼
      双语视频 + 干净文稿
```

### 1. 依赖安装
首先确保你的系统已安装 `ffmpeg` (若无可前往 [FFmpeg官网](https://ffmpeg.org/) 下载安装，并配置好环境变量)。

```bash
# 克隆仓库
git clone https://github.com/huanggou666/Video-bilingual-subtitle-Maker-Webui.git
cd Video-bilingual-subtitle-Maker-Webui

# 安装 Python 依赖
pip install -r requirements.txt
```

### 2. 启动 WebUI
```bash
python webui.py
```
启动后在浏览器中访问 **`http://localhost:6090`**。

- **使用方法**：
  1. 拖入你的 `.mp4`/`.mkv` 视频文件（或者也可以只拖入 `.srt` 字幕文件单独进行双语翻译）。
  2. 选择你的翻译方向（例如：`中文 → 英语` 或 `智能检测`）。
  3. 配置好翻译 Provider (如使用硅基流动 API，直接输入密钥；若使用本地 Ollama，需要提前运行 Ollama 服务)。
  4. 点击 **“开始生成”**。
  5. 生成后，可以在**字幕编辑器**中精修字幕，双击即可修改，修改后点击 **“🔥 烧录预览”** 即可在播放器中查看。
  6. 确认无误后，通过 **“📥 下载文件”** 列表下载打包好的双语 ASS 字幕、SRT 字幕及视频；也可以使用下方的 **“✂️ 选中片段下载”** 裁剪精彩瞬间。
  - **下载命名**：下载的视频文件会自动以 `[原文件名]_dubbed_YYYYMMDD_HHmmss.mp4` 命名，保留你的原片标识和精确的导出时间。

---

## 🤖 AI 编程工具技能集成 (CLI)

本项目同时提供了三个独立的 AI 编程 CLI 技能 (Skills)，适用于 **Claude Code**、**OpenClaw**、**Gemini CLI** 等：

| 技能名称 | 职责定位 |
|------|------|
| **`xiaohu-video-md`** | 总调度。负责下载、提音、Whisper 转写、翻译整合、视频烧录及 Markdown 文稿生成。 |
| **`xiaohu-subtitle-polish`** | 字幕翻译与润色。负责断句、纠错、去标点、双语时间轴对齐及 ASS 格式处理。 |
| **`xiaohu-video-download`** | 纯下载工具。支持高清视频/音频/列表下载，以及为本地视频外挂烧录字幕。 |

### CLI 安装 (以 Claude Code 为例)
```bash
# 运行安装脚本，会将三个技能自动安装进 ~/.claude/skills/
bash install.sh
```
安装后，编辑 `~/.claude/skills/xiaohu-video-md/config.json`，配置你的 `output_dir` (视频保存的绝对路径)。

### CLI 常用指令示例
重启你的 AI 编程 CLI 工具后，可以直接对它说：
- *“把这个链接翻译成中文字幕视频：https://youtu.be/xxxx”* (全流程自动运行)
- *“翻译这个日语视频，要中英双语字幕”*
- *“给这个本地视频加中文字幕：~/Movies/talk.mp4”*
- *“仅下载这个视频：https://...”*

---

## 🔧 进阶配置与字体设置

### 字幕字形配置 (避免方块字)
1. **Windows**：Windows 默认不包含苹方字体。如果在播放/烧录中发现中文字幕为方块，请在烧录命令中确保使用 `Microsoft YaHei` (微软雅黑)。
2. **Linux**：建议在 Linux 系统中安装并使用 `Noto Sans CJK`。

在 [bilingual_ass.py](skills/xiaohu-subtitle-polish/scripts/bilingual_ass.py) 中，你可以根据需求自定义全局字幕字体及样式。

---

# 🇺🇸 English Guide

## ✨ Features

- **🚀 Interactive Modern WebUI**
  - **Drag-and-Drop**: Easily drop local videos, audios, or `.srt` files.
  - **Flexible Translation Directions**: Support for Auto Detect, English ➔ Chinese, Chinese ➔ English, Chinese ➔ Japanese, Japanese ➔ Chinese, Chinese ➔ Spanish, and Spanish ➔ Chinese.
  - **Real-time Subtitle Editor**: Double-click to modify text/timestamps directly and trigger **"🔥 Burn Preview"** instantly.
  - **Interactive Visual Cropper**: Drag dual-sliders to trim, preview, and download customized video clips.
  - **Dynamic Video Naming**: Exported videos are automatically saved as `[Input_Name]_dubbed_YYYYMMDD_HHmmss.mp4`.
- **📐 Adaptive Screen Sizing (ASS)**
  - **Horizontal Video (Landscape)**: Fits **Chinese `24` / English `15` (`{\fs15}`)** font sizes.
  - **Vertical Video (Portrait)**: Fits **Chinese `11` / English `7` (`{\fs7}`)** font sizes. It dynamically resizes font parameters on mobile formats to prevent line wrapping or overflow.
- **🛡️ 100% Local / Mixed-Cloud Pipeline**
  - **Offline Whisper ASR**: Powered by local `faster-whisper` (Windows/Linux) or `mlx-whisper` (macOS Apple Silicon GPU acceleration) for zero-cost transcribing.
  - **Translation Engines**: Choose between local **Ollama** models or lightning-fast cloud APIs like [SiliconFlow](https://cloud.siliconflow.cn/i/GpGhJbTG) and [AtlasCloud](https://www.atlascloud.ai?ref=VXHJP6).
- **📝 High-Quality Translation Layout**
  - Removes unnecessary punctuation, aligns pauses, and ensures **Chinese is always on top (Large primary font)** while foreign text is on bottom (Small secondary font).

---

## 🚀 Quick Start (WebUI)

### 1. Requirements
Ensure `ffmpeg` is installed and accessible from your system PATH.

```bash
git clone https://github.com/huanggou666/Video-bilingual-subtitle-Maker-Webui.git
cd Video-bilingual-subtitle-Maker-Webui

# Install python dependencies
pip install -r requirements.txt
```

### 2. Run the WebUI
```bash
python webui.py
```
Open **`http://localhost:6090`** in your browser.

---

## 🤖 AI Agent Skill Integration (CLI)

Three standalone skills are available for **Claude Code**, **OpenClaw**, **Gemini CLI**, etc.:

| Skill | Role |
|------|------|
| **`xiaohu-video-md`** | Orchestrator: downloads, transcribes, translates, burns-in subtitles, and exports Markdown transcripts. |
| **`xiaohu-subtitle-polish`** | Subtitle Translator & Polisher: aligns timestamps, breaks lines, and creates bilingual ASS files. |
| **`xiaohu-video-download`** | Media Downloader: downloads videos/playlists and burns subtitles on demand. |

To install (Mac/Linux/WSL):
```bash
bash install.sh
```

---

## 🔧 Advanced Configuration

* **Subtitle Fonts**: Standard default is set to `PingFang SC` (ideal for macOS). 
* **Windows Native users**: Please swap the font style output to `Microsoft YaHei` in [bilingual_ass.py](skills/xiaohu-subtitle-polish/scripts/bilingual_ass.py) to avoid rendering issues (squares).
* **Linux users**: Use `Noto Sans CJK`.

---

## 🙏 致谢 | Acknowledgements

本项目的开发参考并借鉴了以下优秀的开源项目：
The development of this project referenced and drew inspiration from the following outstanding open-source projects:

- [xiaohu-video-translate](https://github.com/xiaohuailabs/xiaohu-video-translate) (MIT License) - 提供全流程视频转写与翻译参考。
- [pycaps](https://github.com/francozanardi/pycaps) (MIT License) - 提供出色的字幕渲染与管道处理。

非常感谢这些开源作者的贡献！
Special thanks to these open-source contributors!

---

## 📄 License
This project is licensed under the [MIT License](LICENSE).
