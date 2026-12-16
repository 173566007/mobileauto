# 📱 MobileAuto Pro

**新一代 60 FPS 实时投屏、UI 控件检查与自动化工作台**  
*轻量、丝滑、开箱即用 —— 一行 Python 命令即可启动的桌面端手机控制与 AI 自动化工具。*

[![PyPI version](https://img.shields.io/pypi/v/mobileauto-pro.svg)](https://pypi.org/project/mobileauto-pro/)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## ✨ 核心特性

- **⚡ 60 FPS 硬件编码实时投屏**
  - 内置 `scrcpy-server` 硬件 H.264 推流 + 浏览器 `WebCodecs (VideoDecoder)` 硬件解码，低延迟丝滑操作。
  - 鼠标左键点击、按住拖拽滑动、滚轮上下翻页、Home/返回/多任务/音量/电源键、中英文 Unicode 文本直输。
- **🎯 可视化 UI 控件树 & 智能 XPath**
  - 基于 `uiautomator2` 稳定抓取页面节点，鼠标悬停画面实时高亮控件边界。
  - 自动生成多策略 XPath 定位器（`resource-id`、`text`、`content-desc`、组合条件）并显示匹配数量，点击一键复制。
- **🎬 操作录制与 Python 脚本一键导出**
  - 点击「🔴 录制」记录屏幕点击、滑动、按键与输入，支持一键回放或直接导出可运行的 **`uiautomator2` Python 脚本**。
- **📦 应用管理 & 实用工具**
  - 支持无线 ADB（`IP:端口`）一键连接、上传 `.apk` 安装、启动/停止应用、查看前台 Activity、高清 PNG 截图保存、设备剪贴板同步。
- **🚀 多设备勾选批量群控**
  - 同时管理多台安卓真机/模拟器，支持勾选指定设备同步下发按键或回放录制脚本。
- **🤖 内置 AI MCP Server**
  - 提供标准 JSON-RPC 2.0 `/mcp` 接口（`list_devices`、`get_screen_hierarchy`、`tap`、`swipe`、`input_text`、`press_key`），轻松接入 Claude / Cursor / Antigravity 等 AI Agent 自动操控手机。

---

## 🚀 快速开始（一行安装）

> 环境要求：Python `3.10+`，电脑已连接安卓手机并开启「USB 调试」（或无线调试），使用 Chrome / Edge 等现代浏览器。

```bash
pip install -U mobileauto-pro
mobileauto
```

执行后会自动启动本地服务并打开浏览器工作台（默认 `http://127.0.0.1:8088`）。

### 常用启动参数

```bash
mobileauto --port 9000       # 自定义端口
mobileauto --no-browser      # 启动时不自动弹出浏览器
```

---

## 🤖 AI MCP 接入示例

启动后，工作台内置的 MCP 端点地址为：

```text
POST http://127.0.0.1:8088/mcp
```

支持工具列表：
- `list_devices`：列出已连接设备
- `get_screen_hierarchy`：抓取当前界面控件树与 XPath
- `tap` / `swipe` / `input_text` / `press_key`：执行点击、滑动、输入与按键

---

## 📦 版本更新

随时升级到最新版本：

```bash
pip install -U mobileauto-pro
```

更新清单详见：[update_manifest.json](update_manifest.json)

---

## 💬 反馈与交流

欢迎提交 [Issues](../../issues) 反馈建议或 Bug！
