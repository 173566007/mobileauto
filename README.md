# 📱 MobileAuto Pro

**新一代 60 FPS 实时投屏、UI 控件检查与自动化工作台**  
*轻量、丝滑、开箱即用 —— 一行 Python 命令即可启动的桌面端手机控制与 AI 自动化工具。*

[![PyPI version](https://img.shields.io/pypi/v/mobileauto-pro.svg)](https://pypi.org/project/mobileauto-pro/)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## ✨ 核心特性

- **⚡ 超清硬件编码实时投屏（`scrcpy` + `WebCodecs`）**
  - 内置 `scrcpy-server` 硬件 H.264 推流 + 浏览器 `WebCodecs (VideoDecoder)` 硬件解码，低延迟丝滑操作。
  - **免费版**支持 `960p / 24 FPS`，**VIP 会员**解锁 **`1440p / 60 FPS`** 超清流。
  - 鼠标左键点击、按住拖拽滑动、滚轮上下翻页、Home/返回/多任务/音量/电源键、中英文 Unicode 文本直输。
- **🎯 专业级 UI 控件检查（免费开放）**
  - 基于 `uiautomator2` 稳定抓取页面节点，鼠标悬停画面实时高亮控件边界与浅色交互轮廓。
  - **双向联动折叠树**：点击画面控件自动逐级展开右侧父子树并滚动居中；悬停树节点同步高亮画面。
  - 支持**滚轮切换重叠层**、**双击穿透点击**、**仅可点击/含文本过滤**、**面包屑父级跳转**。
  - 一键复制 **Python `u2` 定位代码** 与多策略 **XPath**（附匹配数量）。
  - 右侧元素面板支持**左右拖拽自由调宽**并自动记忆宽度。
- **🎬 操作录制与 Python 脚本一键导出（VIP）**
  - 点击「🔴 录制」记录屏幕点击、滑动、按键与输入（也支持从控件检查直接「➕ 加入录制」），支持一键回放或导出可运行的 **`uiautomator2` Python 脚本**。
- **📦 应用管理 & 实用工具**
  - 支持无线 ADB（`IP:端口`）一键连接、高清 PNG 截图保存、一键查看前台包名/Activity；VIP 支持上传 `.apk` 安装、应用启停与设备剪贴板同步。
- **🚀 多设备勾选批量群控（VIP）**
  - 同时管理多台安卓真机/模拟器，支持勾选指定设备同步下发按键或批量回放录制宏。
- **🤖 内置 AI MCP Server（VIP）**
  - 提供标准 JSON-RPC 2.0 `/mcp` 接口（`list_devices`、`get_screen_hierarchy`、`tap`、`swipe`、`input_text`、`press_key`），轻松接入 Claude / Cursor / Antigravity 等 AI Agent 自动操控手机。

---

## 🆓 免费版 vs 💎 VIP 会员

| 功能 | 免费版 | VIP 会员 |
| :--- | :---: | :---: |
| 第 1 台设备实时控制（点击 / 滑动 / 按键 / 文本） | ✅ (`960p / 24fps`) | ✅ (`1440p / 60fps`) |
| UI 控件检查（父子树联动 / 高亮 / XPath / u2 代码） | ✅ | ✅ |
| 高清 PNG 截图下载 / 前台 Activity / 无线 ADB | ✅ | ✅ |
| 多设备无限并发与勾选批量群控 | ❌ | ✅ |
| 操作录制回放与 Python `u2` 脚本导出 | ❌ | ✅ |
| 应用管理（APK 上传安装 / 启停）/ 剪贴板同步 | ❌ | ✅ |
| 内置 AI MCP Server (`/mcp`) | ❌ | ✅ |

---

## 🚀 快速开始（一行安装 / 升级）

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

## 📝 最近更新（v2.2.7）

- **v2.2.7**：重构多画面群控底层通道（独立 `scid` 隔离、`scrcpy` 控制 socket `<1ms` 按键/触控直通注入、自动断流重连），彻底解决多机同时回桌面及同步操控卡死问题。
- **v2.2.6**：新增 **📺 多画面群控矩阵视图**，多台手机同屏实时渲染，操控任意一台画面其余设备同步跟着动。
- **v2.2.5**：VIP 默认画质优化为 `1080p / 45fps / 4Mbps`（大幅降低无线 Wi-Fi 延迟），并支持顶部自由切换 `流畅 720p / 高清 1080p / 超清 1440p` 档位。
- **v2.2.4**：新增主控实时同步群控（按分辨率比例并发同步点击/滑动/按键/文本）、批量应用启停、宏循环回放，并在设备列表完整展示未授权/离线状态。
- **v2.2.3**：修复检查模式切回操作模式偶发画面卡死问题（移除 P 帧丢弃、每秒强制关键帧、自动保活重连）。
- **v2.2.2**：免费版投屏分辨率提升至 `960p / 24fps`，VIP 提升至 `1440p / 60fps`。
- **v2.2.1**：新增父子折叠树双向联动、滚轮切层、双击穿透、快捷过滤、面包屑跳转、u2 代码复制与右侧拖拽调宽。
- **v2.2.0**：正式上线免费版与 VIP 会员分级（查看元素全面免费开放）。

完整更新清单见：[update_manifest.json](update_manifest.json)

---

## 💬 反馈与交流

欢迎提交 [Issues](../../issues) 反馈建议或 Bug！
