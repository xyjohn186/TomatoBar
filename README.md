# TomatoBar
# TomatoBar · 轻专注番茄钟（桌面端 + Android）

一款极简克制的跨端番茄钟工具，包含 **Windows 桌面悬浮条（Electron）** 与 **Android 原生客户端（Jetpack Compose）**，支持同一 Wi-Fi 下电脑与手机**一键发现 / 扫码直连**、倒计时实时同步、专注统计汇总以及双端联动结束提醒。

---

## ✨ 核心特性

### 1. 统一的色彩与极简交互（轻专注视觉体系）
- **三阶段独立配色**（支持浅色 / 深色模式及自动切换）：
  - **专注模式**：森林绿 `#3A634B`（深色 `#9FD6B6`）
  - **小憩模式**：静谧雾蓝 `#4A8B9B`（深色 `#9FCBD6`）
  - **长休模式**：暮色薰衣草 `#7C6A96`（深色 `#B69FD6`）
- **无打扰切换预览**：计时进行中点击顶部阶段选项卡仅预览对应阶段与时长，不会中断当前倒计时；点击「开始」后才真正切换并重置原阶段。

### 2. 电脑端 · 迷你悬浮番茄条（`tomato-bar`）
- **双形态切换**：默认超小桌面悬浮胶囊，展开为托盘面板，开始计时后可自动收拢到系统托盘，阶段结束时自动弹出提醒。
- **全局快捷键**：
  - `Ctrl/⌘ + Alt + P`：开始 / 暂停
  - `Ctrl/⌘ + Alt + N`：跳过到下一阶段
  - `Ctrl/⌘ + Alt + O`：显示 / 隐藏悬浮条
- **零外部依赖局域网服务**：内置轻量 HTTP/WebSocket 服务（默认端口 `17825`）与 UDP 局域网广播应答（端口 `17826`），并在设置页内嵌纯前端 SVG 二维码生成器。
- **开机自启与便携单文件**：支持 Windows 便携绿色版单文件打包（`TomatoBar.exe`）。

### 3. 手机端 · Android 客户端（`qingfocus-android`）
- **免打开应用快捷控制**：
  - 支持系统通知栏 **下拉快捷开关（Quick Settings Tile）** 一键开始/暂停。
  - 提供 **桌面微件（App Widget）** 与长按图标 **快捷方式（立即专注 / 立即小憩）**。
- **温和且可靠的提醒策略**：
  - **柔和单声提示音**（`AudioTrack` 媒体通道平滑渐变音色）+ **5 秒分段波形震动**。
  - **勿扰模式自动静音**：处于系统勿扰模式下自动静音免打扰，仅在通知栏展示提醒。
  - **休息小贴士**：进入休息阶段时随机展示「起身、喝水、拉伸」微习惯建议。
  - **后台与息屏唤醒**：前台通知保活 + `AlarmManager` 精确闹钟 + 短时唤醒锁，降低息屏漏提醒风险。

### 4. 双端局域网直连同步（无需云服务器）
- **一键自动同步**：手机端点击「一键同步电脑」，自动通过 UDP 广播（`17826`）与局域网 `/24` 网段并行 `/health` 探测发现电脑端并自动完成口令配对。
- **扫码连接**：桌面端展开「局域网配对二维码」（`tomatobar://pair?...`），手机端使用内置相机扫码即可多网卡自动优选 IP 并完成连接。
- **状态、统计与提醒同步**：计时状态（开始/暂停/切换/跳过）、偏好设置（各阶段时长/长休间隔/自动连播）、历史专注记录以及阶段完成事件（`lastCompletion`）双向实时同步，任一端到达 `00:00` 时另一端同步触发提示通知、音效与震动，并自动去重防重复响铃。

---

## 📁 目录结构

```text
.
├── tomato-bar/           # 桌面端 (Electron 33, 单文件 EXE 打包支持)
│   ├── main.js           # 主进程、托盘/快捷键、局域网 HTTP/WS/UDP 服务
│   ├── preload.js        # 预加载安全桥接
│   ├── index.html        # 桌面 UI、音频合成、SVG 二维码生成与同步逻辑
│   ├── assets/           # 桌面端图标 (icon.png / icon.ico)
│   └── package.json
└── qingfocus-android/    # Android 端 (Kotlin + Jetpack Compose, Android 8.0+ / minSdk 26)
    ├── app/src/main/java/com/qingfocus/timer/
    │   ├── data/         # 状态仓库、统计汇总与跨端快照合并
    │   ├── service/      # 前台计时服务与精确闹钟唤醒
    │   ├── feedback/     # 柔和提示音、5 秒波形震动与勿扰检测
    │   ├── sync/         # WebSocket 长连接、局域网自动发现与扫码解析
    │   ├── tile/         # 下拉快捷开关 TileService
    │   ├── widget/       # 桌面微件 AppWidgetProvider
    │   └── ui/           # Compose 三标签界面 (计时 / 统计 / 设置)
    └── app/build.gradle.kts
```

---

## 🛠️ 本地运行与构建

### 桌面端（Windows / Node.js 18+）
```bash
cd tomato-bar
npm install
npm start          # 开发/直接运行
npm run dist       # 使用 electron-builder 打包为 dist/TomatoBar.exe
```

### Android 端（JDK 17 + Android SDK 34 + Gradle 8.9）
```bash
cd qingfocus-android
gradle testReleaseUnitTest assembleRelease --no-daemon
```
产物位于 `app/build/outputs/apk/release/`。

---

## 📦 使用说明

1. 下载安装包（Windows 运行 `TomatoBar.exe`，Android 安装 `TomatoBar-v1.5.0.apk`），保持电脑与手机连接**同一局域网 / Wi-Fi**。
2. 在手机端打开「**设置 → 局域网直连同步**」，点击「**一键同步电脑**」（或点击桌面端「显示配对二维码」后在手机端点击「**扫码连接**」）。
3. 若 Windows 防火墙首次弹窗提示网络权限，请允许专用/局域网通信；连接成功后两端将自动保持计时与完成提醒同步。
