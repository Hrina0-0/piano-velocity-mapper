<div align="center">

# 钢琴力度重映射

**把「力度打不满」的 MIDI 键盘，实时重映射到完整的 1–127 力度。**

Windows 桌面工具 · 系统级生效 · 所有 DAW 与音源只需设置一次

<p>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/Hrina0-0/piano-velocity-mapper?label=release"></a>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/releases"><img alt="下载量" src="https://img.shields.io/github/downloads/Hrina0-0/piano-velocity-mapper/total?label=downloads"></a>
  <a href="LICENSE"><img alt="许可" src="https://img.shields.io/github/license/Hrina0-0/piano-velocity-mapper"></a>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/actions/workflows/build-windows.yml"><img alt="构建状态" src="https://github.com/Hrina0-0/piano-velocity-mapper/actions/workflows/build-windows.yml/badge.svg"></a>
</p>

<p>
  <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D4?logo=windows">
  <img alt="Python 3.10 – 3.13" src="https://img.shields.io/badge/Python-3.10--3.13-blue?logo=python">
  <img alt="界面语言：中文 / English" src="https://img.shields.io/badge/UI-%E4%B8%AD%E6%96%87%20%2F%20English-lightgrey">
</p>

<p>
  <a href="https://github.com/Hrina0-0/piano-velocity-mapper/releases/latest"><img alt="下载最新版本" src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC-Releases-2ea043?style=for-the-badge"></a>
  <a href="README_EN.md"><img alt="English README" src="https://img.shields.io/badge/English-README-0078D4?style=for-the-badge"></a>
</p>

<img src="docs/screenshot-zh.png" width="880" alt="主界面：力度映射、实时力度、力度曲线、端口与运行日志">

</div>

---

## 目录

- [它解决什么问题](#它解决什么问题)
- [工作原理](#工作原理)
- [功能特性](#功能特性)
- [快速开始](#快速开始)
- [系统要求](#系统要求)
- [常见问题](#常见问题)
- [文档](#文档)
- [从源码构建](#从源码构建)
- [许可](#许可)

## 它解决什么问题

不少入门级与便携式 MIDI 键盘的力度传感器动态范围偏窄：无论怎么用力砸，实测最大力度往往停在 95–110，而音源支持到 127。结果是整体偏轻，强弱层次做不出来。

本工具在系统层面把键盘的真实上限重新标定成 127，再经虚拟 MIDI 端口送给宿主。所有 DAW、所有音源同时受益，不必在每个软件里重画一遍力度曲线。

| 做法 | 生效范围 | 重复劳动 |
| --- | --- | --- |
| 在每个 DAW 里画力度曲线 | 只影响该软件，甚至只影响当前工程 | 换宿主、换工程都要重做 |
| 宿主里的 MIDI 插件 | 只影响挂了插件的轨道 | 每个宿主都要装、每条轨道都要挂 |
| **本工具** | 系统级：所有 DAW 与音源同时生效 | 只需设置一次 |

## 工作原理

```mermaid
flowchart LR
    A["MIDI 键盘<br/>力度 1 – 95"] -->|USB-MIDI| B["钢琴力度重映射<br/>1 – max → 1 – 127"]
    B -->|虚拟端口 loopMIDI| C["DAW / 音源"]
```

力度按下面的公式重映射，结果四舍五入并限制在 1–127；达到或超过上限时直接输出 127：

```
v' = 1 + 126 × ((v − 1) / (max − 1)) ^ exp
```

默认设置（最大力度 100、线性曲线）下的实际效果：

| 键盘发出 | 1 | 20 | 40 | 60 | 80 | 100 | 110 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 重映射后 | 1 | 25 | 51 | 76 | 102 | 127 | 127 |

曲线预设（也可在 0.2–3.0 之间连续微调）：

| 预设 | 指数 | 手感 |
| --- | --- | --- |
| 线性（默认） | 1.0 | 1–max 均匀拉伸，最自然 |
| 柔和 | 1.7 | 轻触更轻，用力才出效果，动态范围大 |
| 爆发 | 0.6 | 轻触就出声，层次集中在下段 |

转发规则：

- 只改写 **Note On 的力度**；力度为 0 的 Note On 原样透传（MIDI 中它等价于 note-off）
- Note Off / CC（含延音踏板 CC64）/ 弯音 / 通道信息等**一律原样透传**
- 音符经虚拟 MIDI 端口转发，所以 **DAW 收到的一定是重映射之后的力度**

## 功能特性

**映射**

| 特性 | 说明 |
| --- | --- |
| 智能标定 | 弹几下即可给出建议的最大力度，一键采用 |
| 力度曲线 | 线性 / 柔和 / 爆发三档预设，0.2–3.0 连续可调，实时生效 |
| 实时反馈 | 逐音符显示「原始 → 映射」力度与最近范围 |
| 只改力度 | Note On 以外的 MIDI 消息全部原样透传 |

**连接**

| 特性 | 说明 |
| --- | --- |
| 端口自动发现 | 输入口自动挑最像键盘的那个；输出口默认 `loopMIDI Port` |
| 热插拔 | 端口列表每秒重扫一次，键盘后插、loopMIDI 后开都会自动接上 |
| 断线重连 | 设备掉线后每 2 秒自动重试，无需重启 |
| 虚拟端口接管 | 找不到虚拟端口时，自动启动你已安装的 loopMIDI |
| 单实例保护 | 同一时间只允许一个实例，避免两个进程争抢同一个端口 |

**界面**

| 特性 | 说明 |
| --- | --- |
| 桌面图形界面 | 双击即用，无命令行窗口；力度、曲线、端口、日志都在一个窗口里 |
| 系统托盘常驻 | 关闭窗口时可选择缩到托盘继续转发 |
| 中英双语 | 右上角一键切换，默认中文 |
| 运行日志 | 端口变化、连接状态与映射结果都有记录 |
| 抗锯齿绘制 | 曲线、落点、滑块手柄均为平滑绘制 |
| 低占用 | 界面静止时几乎不占 CPU |
| 可选网页控制台 | 命令行转发模式附带网页控制台，加 `--no-web` 可关闭 |

## 快速开始

### 1. 准备一个虚拟 MIDI 端口

硬件 MIDI 口是独占的：本工具占着键盘的输入口之后，DAW 就只能去听一个**虚拟端口**。Windows 上最常见的选择是 [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)（个人使用免费）：

1. 从官网下载并安装
2. 打开 loopMIDI，右键托盘图标 →「添加端口」，名字随意（例如 `Piano`）
3. 保持它运行，端口处于活动状态

> loopMIDI 装好之后，本工具会**自动把它启动起来**，通常你什么都不用多做。

### 2. 安装本工具

到 **[Releases](https://github.com/Hrina0-0/piano-velocity-mapper/releases/latest)** 下载最新版本的压缩包（≈18 MB），解压后双击 `PianoVelocityMapper.exe` 即可，**不需要安装 Python**。第一次启动会解压依赖，慢一两秒属正常。

压缩包里只有本工具与说明文档，**不含任何第三方软件**：

| 文件 | 用途 |
| --- | --- |
| `PianoVelocityMapper.exe` | 主程序，单文件 |
| `使用说明.md` / `README-EN.md` | 随包说明（中文 / 英文） |
| `创建桌面快捷方式.cmd` | 可选：创建桌面快捷方式（内部调用 `make_shortcut.ps1`） |
| `app.ico` | 程序图标 |
| `third_party_licenses.txt` | 第三方组件许可 |

### 3. 接入 DAW

把本工具的「**输出（虚拟端口）**」和 DAW 的 MIDI 输入**选成同一个端口**。

- **FL Studio**：`Options > MIDI settings`（F10）→ 勾上那个虚拟端口
- **Cubase**：`Studio > Studio Setup > MIDI Ports` → 勾上 → 本工具的输出也选它
- **其他宿主**：找到 MIDI 输入设置，勾选同一个虚拟端口即可

> ⚠️ 别忘了在 DAW 里**停用键盘的直连输入**，否则同一个音符会响两遍（双音符）。

### 第一次启动会发生什么

- **输入端口**：工具会自己挑一个，优先挑名字里带 `piano` / `keys` / `keyboard` 的那种真键盘。挑不出来（例如键盘还没插）就显示 `（无可用端口）`，不会连到一个不存在的设备。
- **输出端口**：默认是 `loopMIDI Port`。还没装 loopMIDI 时那一栏会显示 `⚠ loopMIDI Port · 未找到`，装好并打开就自动接上。
- **端口列表每秒自动重扫**：loopMIDI 后开、键盘后插，界面都会自己刷新，不用手点「刷新端口」。
- 端口卡片下面那行提示会说明当前状态；运行日志里也会列出**实际可用**的端口名，照着选最快。

## 系统要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11（64 位） |
| 运行 exe | 无需 Python，解压即用 |
| 从源码运行 | Python 3.10 – 3.13（推荐 3.12：python-rtmidi 在 3.12 有官方预编译包） |
| 依赖 | mido、pygame；python-rtmidi 可选，缺失时自动退回 pygame 后端 |
| 虚拟 MIDI 端口 | 需要一个，例如 loopMIDI（需自行安装） |
| 宿主 | 任何支持 MIDI 输入的 DAW 或音源 |

## 常见问题

**Q：窗口顶上显示「没找到输出端口」怎么办？**
虚拟 MIDI 端口还没起来。装好 loopMIDI 并启动它，工具每 2 秒自动重试，不用重启本工具。端口列表每秒自动重扫一次，所以 loopMIDI **后启动也没问题**，界面会自己刷新。

**Q：怎么知道现在用的是不是虚拟端口？**
窗口「端口」卡片下面那行提示会直接告诉你：

- 🟢 绿色 `虚拟端口「loopMIDI Port」· DAW 里请选同一个` —— 对了
- 🟠 橙色 `「xxx」是硬件端口，DAW 收不到重映射后的力度` —— 选错了，换一个

**Q：弹奏出现双音符？**
DAW 里还开着键盘的直连输入，停用它即可。

**Q：怎么知道我的键盘实际最大力度是多少？**
弹几下，窗口里的「建议最大力度」会给出，直接点「采用 xx」。

**Q：可以只改某一个键吗？**
本工具是全局力度重映射（按值缩放）。要单独改某些键，用 DAW 里的力度曲线或 MIDI 插件更合适。

**Q：关掉窗口后还会继续转发吗？**
关闭时会问你要不要完全退出。选「留在后台运行」就缩到托盘继续转发（托盘图标在任务栏右下角，可能藏在 `^` 展开的折叠区里），选「完全退出」才结束进程。

**Q：为什么它不自带 loopMIDI？**
Tobias Erichsen 明确要求「未经作者书面同意不得以任何方式分发」他的软件。本工具只负责**启动你自己装的那一份**，不夹带二进制。

**Q：升级到新版本需要改配置吗？**
不需要。配置文件与端口名沿用旧值，端口名按子串匹配；把新压缩包解压到原来的目录、覆盖 exe 即可保留原有设置。

## 文档

| 文档 | 内容 |
| --- | --- |
| [`docs/使用说明.md`](docs/使用说明.md) | 随包分发的简版说明（中文） |
| [`docs/使用说明-EN.md`](docs/使用说明-EN.md) | 随包分发的简版说明（英文） |
| [`docs/详细说明.md`](docs/详细说明.md) | 完整说明：安装、界面、配置、DAW 接入、排错、卸载 |
| [`docs/DETAILS_EN.md`](docs/DETAILS_EN.md) | 完整说明（英文） |
| [`docs/release-notes.md`](docs/release-notes.md) | 最新版发布说明 |
| [`docs/RELEASE_NOTES_v1.3.0.md`](docs/RELEASE_NOTES_v1.3.0.md) · [v1.3.1](docs/RELEASE_NOTES_v1.3.1.md) · [v1.3.2](docs/RELEASE_NOTES_v1.3.2.md) · [v1.3.3](docs/RELEASE_NOTES_v1.3.3.md) | 历史版本发布说明 |

## 从源码构建

```powershell
# 跑起来
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python app.py

# 命令行用法
.venv\Scripts\python velocity_mapper.py --list       # 列出当前 MIDI 端口
.venv\Scripts\python velocity_mapper.py --monitor    # 标定模式：只打印 raw → mapped，不转发
.venv\Scripts\python velocity_mapper.py --no-web     # 纯命令行转发，不开网页控制台

# 打单文件 exe
.venv\Scripts\pip install pyinstaller
.venv\Scripts\python build_exe.py

# 组装分发包（release\PianoVelocityMapper-v<版本>.zip）
powershell -ExecutionPolicy Bypass -File make_release.ps1 -Version 1.3.3

# 回归测试
.venv\Scripts\python dev\test_port_hotplug.py
.venv\Scripts\python dev\test_port_defaults.py
```

仓库自带 GitHub Actions：推送一个 `v*` 标签，就会自动在 Windows 上打包，并把压缩包附到对应的 Release 上。

项目结构：

| 文件 | 作用 |
| --- | --- |
| `app.py` | 桌面版入口 |
| `gui.py` | 图形界面（tkinter 自绘） |
| `engine.py` | MIDI 后台线程 |
| `velocity_mapper.py` | 核心映射逻辑、端口查找、命令行模式 |
| `midi_ports.py` | 虚拟端口检测 / 找 loopMIDI / 自动拉起它 |
| `tray.py` | 系统托盘图标（纯 ctypes，不依赖第三方库） |
| `i18n.py` | 界面语言（中英双语） |
| `paths.py` | 区分只读资源目录 / 可写数据目录（打包 exe 时要用） |
| `aa.py` | 抗锯齿绘图 |
| `webui.py` / `webui.html` | 可选的网页控制台 |
| `build_exe.py` / `make_release.ps1` | 打包 exe / 组装分发包 |

## 许可

本项目采用 [MIT 许可](LICENSE)。

打包进 exe 的第三方组件：

| 组件 | 许可 |
| --- | --- |
| [mido](https://github.com/mido/mido) | MIT |
| [pygame](https://www.pygame.org) | LGPL-2.1-or-later |
| [python-rtmidi](https://github.com/SpotlightKid/python-rtmidi)（含 RtMidi） | MIT |

详见 [`third_party_licenses.txt`](third_party_licenses.txt)。虚拟 MIDI 端口工具（loopMIDI）**不包含**在分发包内，需自行从官网获取。

## 致谢

- [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) —— Tobias Erichsen，免费且好用的虚拟 MIDI 端口工具
- [mido](https://github.com/mido/mido) —— 友好的 MIDI 消息库
- [python-rtmidi](https://github.com/SpotlightKid/python-rtmidi) —— 能实时枚举端口的 MIDI 后端
- [pygame](https://www.pygame.org) —— 本项目的抗锯齿绘制靠它

---

如果这个工具帮到了你，欢迎点一个 Star。
