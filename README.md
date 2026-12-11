# StatViewer

> 轻量、实时、专注的 Windows 硬件与性能监控工具。普通版完全离线；Pro 版仅在激活、授权校验、版本检查、公告拉取、用户主动发起应用内更新下载及可选邮箱账号操作时联网，无广告、无遥测。<br>
> A lightweight, real-time and focused hardware & performance monitor for Windows. Standard is fully offline; Pro connects only for activation, authorization checks, version checks, announcements, user-initiated in-app update downloads and optional email-account actions — no ads, no telemetry.

StatViewer 通过桌面悬浮窗实时展示 CPU、GPU、内存、磁盘、网络、电池、外设电量与 FPS 等关键数据，
支持卡片、胶囊、任务栏与极简 HUD 四种显示模式，并提供可搜索的键盘操作设置、版本亮点、镜像测速、后台下载与托盘更新入口。

StatViewer provides real-time CPU, GPU, memory, disk, network, battery, peripheral-battery and FPS metrics
in a desktop overlay, with card, capsule, taskbar and Minimal HUD display modes, keyboard-searchable
settings, release highlights, mirror speed tests, background downloads and tray update actions.

**StatViewer 不做系统管家，不做自动优化建议，只专注于实时数据监控。**  
**StatViewer is not a system manager or optimizer. It focuses on real-time monitoring.**

## Recent Updates / 近期更新

### v1.6.1

**中文**

- 外设电量兼容更多鼠标、键盘、耳机与手柄型号，补齐共享接收器与有线 / 2.4G 双身份读取，修正共享接收器与共享 VID/PID 设备的电量显示。
- 外设电量低于 20% / 10% / 5% / 3% 时通过系统通知提醒；极简 HUD 轮播同步显示外设电量，最多两台。
- Windows 性能计数器整体失效时，显卡占用 / 显存、磁盘读写与 CPU 频率不再误显示为 0，读不到即不显示。
- 贴右的面板与胶囊改为随内容向左生长；面板位置按锚边保存，重启后不再漂移。
- 应用图标统一加 TopUtils 角标（托盘、exe、安装包与商店），更新提示橙点移到右上。

**English**

- Peripheral battery support covers more mice, keyboards, headsets and controllers, with shared-receiver and wired/2.4G dual-identity readings, and fixes battery display on shared receivers and shared VID/PID devices.
- Low-battery notifications at 20% / 10% / 5% / 3%; Minimal HUD rotation now includes peripheral battery, showing up to two devices.
- When Windows performance counters fail, GPU usage/VRAM, disk throughput and CPU frequency are no longer shown as 0 — unavailable readings are hidden.
- Right-anchored panels and capsules now grow leftwards; panel placement is stored per anchored edge, so it no longer drifts after a restart.
- App icons carry the TopUtils corner badge across the tray, executable, installers and Store, with the update dot moved to the top right.

**Pro 中文**

- 详情抽屉新增「进程」卡：按 CPU / 内存 / 显卡 / 磁盘 / 网络展示占用最高的 10 个进程并可跳转任务管理器；行按程序聚合，显示程序名、图标与成员数，读数与任务管理器口径一致。
- 优化抽屉面板采集及绘制规则；帧率与进程卡采集合并为一个后台进程，抽屉关闭后释放窗口资源。
- 宽屏抽屉支持三列自由排布，卡片可拖到任意列、任意行，进程卡可选 1 列 / 2 列 / 全宽；新增 1x / 1.2x / 1.5x 快捷缩放。
- 抽屉恒置顶；多显示器重装或改名后回到原屏幕；主板型号最多 12 字符；圆角外阴影不再被裁成直角。
- Intel 核显频率改由 Intel 官方控制库读取，空闲时也能显示；修正主板风扇偶发的五万转异常读数。
- 设置 → 监控的处理器组读数全空时，说明缺 PawnIO 驱动还是管理员权限。
- 外设胶囊名称、图标与电量恢复一致不透明度，关闭名称时保留类型图标。
- 优化内存占用：本体约 20MB，FPS / 进程卡采集进程约 33MB。

**Pro English**

- The detail drawer gains a process card: top 10 processes by CPU / memory / GPU / disk / network with Task Manager hand-off; rows group by program with names, icons and member counts, matching Task Manager figures.
- Drawer collection and drawing are streamlined; frame-rate and process-card collection share one background process, and the drawer releases its window resources on close.
- The wide drawer supports a free three-column layout with one-lane / two-lane / full-width process-card spans and 1x / 1.2x / 1.5x quick zoom.
- The drawer stays always on top; multi-display placement survives reinstalls and display renames; the board model is limited to 12 characters; the shadow no longer clips outside rounded corners.
- Intel iGPU frequency now appears while idle via Intel's own control library; a spurious fan reading in the tens of thousands of RPM is fixed.
- The processor group explains whether PawnIO or administrator rights are missing.
- Capsule and taskbar peripheral icons keep consistent opacity and sizing, keeping the type icon when names are hidden.
- Memory use is lower: about 20MB for the main body and about 33MB for the FPS / process-card collection process.

### v1.6.0

**中文**

- 外设电量同步上游 1.17 设备与修复；图钉改为直立造型；面板、极简 HUD 与胶囊的英文文案补齐。
- 整机磁盘读写合计按物理盘去重，同一块盘上的多个分卷不再重复相加。
- 工具页新增「检查电池健康度」：读取系统电池报告并显示上次健康度与日期，可加入托盘菜单；没有电池的机器置灰禁用。
- 电源组新增「剩余时间」：不插电显示可用时间、插电未满显示充满还需，充满或读不到时不显示。
- 悬浮面板锁定悬停时背景隐去、只保留一成读数；解锁高亮边框画到面板外侧，拖到屏幕边缘时面板本体贴边；拖动时操作侧栏（工具条）跟随更顺滑。

**English**

- Peripheral support syncs upstream 1.17 devices and fixes; the pin mark is now upright; panel, Minimal HUD and capsule copy is complete in both Chinese and English.
- Machine-wide disk read/write totals are now counted once per physical disk instead of once per volume.
- Tools gains a battery-health check that reads the system battery report and keeps the last health and date, optionally in the tray menu; disabled on machines without a battery.
- The power group gains a time-left / time-to-full reading, hidden when full or unavailable.
- A locked panel fades its background to reveal the desktop while the pointer rests on it; the unlocked rim is drawn outside the panel so the panel itself sits flush at screen edges; the action rail now tracks drags more smoothly.

**Pro 中文**

- 新增详情抽屉：托盘菜单或屏幕边触发条打开，干净边缘悬停充满辉光即弹出，接缝 / 任务栏边需停留后点击；可停靠四边、沿边拖动，拖离边缘后浮动并分别记住每块屏的位置；460 / 780 / 1060 与自动档，开合为 Dock 式动画。
- 十类卡片（含核显与外设电量）按内容自适应高度、拖拽排序并在重启后保持；右键切换 1 分钟 / 5 分钟 / 本次会话图表窗口；可直接看到内存提交、缓存 / 分页池、磁盘读写与剩余空间、网络链路、逐核读数、会话统计与显示器 PNP 代码等。CPU 缓存与指令集、BIOS / 机箱、ACPI 热区、电池健康与剩余时间、显存频率与热点、磁盘队列 / 延迟、顶部进程等说明性读数已采集并格式化，但卡面说明行尚未绘制，当前不显示。
- 设置 → 常规新增带 Pro 标记的「显示抽屉」开关；Standard 构建不编译抽屉代码，未激活的 Pro 点击开关会提示 Pro 专属功能。整机功耗估算区分笔记本与台式机；磁盘容量按资源管理器口径（二进制 + 截断）。
- 新增分层采集日志（1 秒 3 天 → 5 分钟 30 天 → 1 小时 1 年 → 日聚合永久，默认不保存），支持占用显示、分层 CSV 的桌面 ZIP 导出、离线 HTML 分析报告与清空历史；抽屉会话卡显示帧率 / 1% Low 同图，另有功耗分项与主板风扇。

**Pro English**

- Pro adds the detail drawer: open it from the tray menu or the screen-edge trigger; a clean edge opens on the trigger's filled glow while seams and taskbar edges ask for a dwell-and-click. It docks to any edge, drags along it, detaches into a floating card and remembers its place per display; 460 / 780 / 1060 plus an automatic width, with a Dock-style pop.
- Ten card types (including iGPU and peripheral battery) size to their content, drag-reorder and keep their order across restarts; right-click to switch the chart between 1 minute, 5 minutes and the session. Visible new rows cover memory commit, cache/paged pool, disk read/write and free space, network link speed, per-core readings, session counters and display PNP codes; the collected-but-undrawn notes (CPU caches, BIOS/chassis, ACPI zone, battery health, memory clock/hotspot, disk queue/latency, top processes) are not shown yet.
- Settings → General gains a Pro-marked “Show drawer” switch; the Standard build compiles no drawer code, and an unlicensed Pro shows the Pro-feature notice when it is clicked. The system power estimate distinguishes laptops from desktops; disk capacities follow Explorer (binary, truncated).
- Pro also adds tiered history logs (1 s for 3 days → 5 min for 30 days → 1 h for 1 year → daily forever, off by default) with storage usage, a desktop ZIP of per-resolution CSVs, an offline HTML report and clear-history; the drawer's session card plots FPS and 1% low together, with power breakdown and board fan speeds.

---

## Editions / 版本

StatViewer is available in two editions.

StatViewer 提供两个版本：

| Edition / 版本 | Distribution / 发布渠道 | Description / 说明 |
|---|---|---|
| **StatViewer Standard** | Microsoft Store | 免费基础版 / Free edition with essential monitoring features |
| **StatViewer Pro** | Official Website & GitHub Releases | 完整功能版 / Full-featured edition |

This repository provides the **official public releases of StatViewer Pro**.

本仓库提供 **StatViewer Pro 的官方公开发行版本**。

For complete product information, visit the official website:

完整产品信息请访问官方网站：

**[StatViewer Official Website](https://statviewer.toputils.top/)**

---

## Features / 功能特性

### Real-Time Monitoring / 实时监控

| Feature / 功能 | Description / 说明 |
|---|---|
| CPU | Usage, frequency and optional short processor model; temperature and power (Pro) / 使用率、频率与可选精简处理器型号；温度与功耗（Pro） |
| GPU | Usage, VRAM and frequency; temperature, power and model (Pro) / 使用率、显存与频率；温度、功耗与型号（Pro） |
| iGPU | Usage, shared-memory VRAM, frequency and power (Pro), with temperature derived from CPU temperature when no sensor exists / 核显使用率、共享内存显存、频率与功耗（Pro）；无独立温度传感器时按 CPU 温度推算 |
| Memory | Usage, capacity, speed and modules / 内存占用、容量、速度及内存模块 |
| Disk | Capacity, read/write speed, temperature and hardware information; SMART health & details when readable (Pro; NVMe requires Microsoft standard storage driver) / 容量、读写速度、温度及硬件信息；可读取时提供 SMART 健康度与属性详情（Pro；NVMe 需 Microsoft 标准存储驱动） |
| Network | Real-time traffic per adapter, negotiated link speed in the drawer and IPv4/IPv6 details in the Hardware Information page / 按网卡显示实时速率；抽屉显示协商链路速度；硬件信息页提供 IPv4/IPv6 明细 |
| Battery | Status and capacity; design/full-charge capacity, health and time remaining are collected but their drawer note line is not drawn yet / 电池状态与容量；设计 / 满充容量、健康度与剩余时间已采集，抽屉说明行尚未绘制 |
| Peripheral Battery | Bluetooth, classic Bluetooth and 2.4 GHz wireless device battery with 14 device-type icons, sleep/cache handling, and per-device name/icon, connection, visibility and ordering controls / 蓝牙、经典蓝牙与 2.4G 无线设备电量；14 类设备图标、休眠缓存，以及按设备控制名称 / 图标、连接方式、显示状态与顺序 |
| System Power | Estimated total system power consumption (Pro) / 整机功耗估算（Pro） |
| FPS | Foreground-application FPS, 1% Low and sparkline (Pro; requires administrator; ETW host starts only while FPS and at least one FPS detail are enabled) / 前台应用 FPS、1% Low 与迷你曲线（Pro；需管理员；仅 FPS 与至少一个 FPS 子项启用期间启动 ETW Host） |
| Account | Optional email account (recommended, not required), email verification, security-notification toggle, device remark and recovery / 可选邮箱账号（推荐绑定，但不强制）、邮箱验证、安全通知开关、设备备注与原邮箱恢复 |
| Device Migration | Guided authorization migration after major hardware replacement; replacing a disk does not require migration / 更换主要硬件后可按提示迁移授权；更换硬盘不需要迁移 |
| Updates | In-app update highlights, GitHub / Gitee speed tests, progress, background downloads, tray badge and Update now (Pro) / 应用内版本亮点、GitHub / Gitee 测速、进度、后台下载、托盘提醒与“立即更新”（Pro） |

### Desktop Overlay / 桌面悬浮窗

- Real-time performance data at a glance  
  一眼查看整机实时性能状态

- Card, capsule, taskbar and detail drawer (Pro) and Minimal HUD (both editions) display modes<br>
  卡片、胶囊、任务栏与详情抽屉（Pro）以及极简 HUD（两版均可用）显示模式

- Minimal HUD stays on one row with up to three pinned hardware items and rotates the rest every five seconds; click to expand<br>
  极简 HUD 单行显示，最多固定 3 个硬件，其余项目每 5 秒轮播；点击即可展开

- Multiple theme presets  
  多套主题预设

- Transparency, independent text scaling and panel scale up to 3.0<br>
  透明度、独立文字缩放与最高 3.0 的面板缩放

- Unlock rail for quick Settings, always-on-top, hide and lock actions, with direct drag and resize after unlocking<br>
  解锁操作侧栏可快速打开设置、切换置顶、隐藏或锁定；解锁后可直接拖动与缩放

- Settings search and full keyboard control (`Ctrl+K`, `Tab`, arrows, `Space` / `Enter`)<br>
  设置搜索与完整键盘操作（`Ctrl+K`、`Tab`、方向键、`Space` / `Enter`）

- Always on top (enabled by default) and an optional short processor model<br>
  永久置顶（默认开启）与可选处理器精简型号

- Light-background adaptation and automatic tray-icon recovery after Explorer restarts<br>
  亮背景自动适配，Explorer 重启后自动恢复托盘图标

- Uniform 2% slider precision and per-item taskbar overflow<br>
  滑动条统一 2% 行程精度，任务栏空间不足时按子项截断

- Smart taskbar placement avoiding Start, app icons and the system tray (Pro)<br>
  任务栏默认位置避开开始按钮、应用图标与系统托盘（Pro）
- Freely draggable overlay with edge/corner snapping; position remembered per display
  悬浮窗可自由拖拽(边缘 / 四角吸附),按显示器记忆位置

- Designed for desktop and gaming scenarios  
  适用于日常桌面与游戏场景

### Hardware Information / 硬件信息

StatViewer also provides a dedicated hardware information centre for viewing
the system, CPU, memory, GPU, disk, network and other major hardware components.

StatViewer 提供独立的硬件信息中心，用于查看系统、CPU、内存、显卡、磁盘、网络等主要硬件组件。

### System Tools & Diagnostics / 系统工具与诊断

- Windows Disk Cleanup for the system drive, optionally pinned to the tray menu / 一键调起系统盘 Windows 磁盘清理，可固定到托盘菜单
- Save a diagnostics ZIP from the About page for support and troubleshooting / 关于页可保存诊断 ZIP，便于反馈与排障
- In-app updates with release highlights, mirror speed tests, progress and background download / 应用内更新提供版本亮点、镜像测速、进度与后台下载
- Windows screenshot and screen-recording compatibility / 兼容 Windows 截图与录屏

---

## Standard vs Pro / 普通版与 Pro 版

The Standard edition provides essential real-time monitoring through the Microsoft Store.
StatViewer Pro unlocks advanced monitoring and customization features.

普通版通过 Microsoft Store 提供基础实时监控功能；StatViewer Pro 提供完整的高级监控与自定义功能。

| Feature / 功能 | Standard | Pro |
|---|:---:|:---:|
| CPU usage & frequency / CPU 使用率与频率 | ✓ | ✓ |
| CPU temperature & power / CPU 温度与功耗 | — | ✓ |
| GPU usage, VRAM & frequency / GPU 使用率、显存与频率 | ✓ | ✓ |
| GPU temperature, power & model / GPU 温度、功耗与型号 | — | ✓ |
| iGPU usage, shared-memory VRAM & frequency / 核显使用率、共享内存显存与频率 | — | ✓ |
| iGPU temperature, power & model / 核显温度、功耗与型号 | — | ✓ |
| Memory monitoring / 内存监控 | ✓ | ✓ |
| Disk monitoring / 磁盘监控 | ✓ | ✓ |
| Network monitoring & IPv4/IPv6 details / 网络监控与 IPv4/IPv6 明细 | ✓ | ✓ |
| Battery monitoring / 电池监控 | ✓ | ✓ |
| Peripheral-battery monitoring / 外设电量监控 | ✓ | ✓ |
| System power estimate / 整机功耗估算 | — | ✓ |
| FPS, 1% Low & sparkline / FPS、1% Low 与曲线 | — | ✓ |
| Optional email account (recommended, not required) / 可选邮箱账号（推荐绑定，不强制） | — | ✓ |
| Device authorization migration / 设备授权迁移 | — | ✓ |
| In-app updates / 应用内更新（测速、亮点、后台下载、托盘提醒） | — | ✓ |
| Card layout / 卡片布局 | ✓ | ✓ |
| Detail drawer / 详情抽屉（贴边触发、浮动、三档布局、卡片排序） | — | ✓ |
| Tiered history logs / 分层采集日志（保留时间、ZIP 导出、离线报告） | — | ✓ |
| Minimal HUD / 极简 HUD | ✓ | ✓ |
| Capsule layout / 胶囊布局 | — | ✓ |
| Taskbar panel with smart placement / 任务栏模式与智能避让 | — | ✓ |
| Default theme / 默认主题 | ✓ | ✓ |
| Theme switching / 主题切换 | — | ✓ |
| Opacity, panel scale & independent text scale / 透明度、面板缩放与独立文字缩放 | ✓ | ✓ |
| Always on top / 永久置顶 | ✓ | ✓ |
| Short processor model / 处理器精简型号 | ✓ | ✓ |
| Settings search & full keyboard control / 设置搜索与完整键盘操作 | ✓ | ✓ |
| Light-background adaptation / 亮背景自动适配 | ✓ | ✓ |
| Autostart on first install / 首次安装默认开机自启 | ✓ | ✓ |
| Tray icon recovery after Explorer restart / 托盘图标恢复 | ✓ | ✓ |
| 2% slider precision & per-item taskbar overflow / 2% 滑杆精度与任务栏子项截断 | ✓ | ✓ |
| Hardware information centre / 硬件信息中心 | ✓ | ✓ |
| SMART health & details (Pro; NVMe requires Microsoft standard storage driver) / SMART 健康度与详情（Pro；NVMe 需 Microsoft 标准存储驱动） | — | ✓ |
| Drag overlay & per-display position / 悬浮窗拖拽与按屏位置记忆 | ✓ | ✓ |
| Unlock action rail / 解锁操作侧栏 | ✓ | ✓ |
| Move and resize the taskbar panel directly / 任务栏面板直接移动与缩放 | — | ✓ |
| Reorder panel readings and peripherals by drag / 面板读数与外设拖拽排序 | ✓ | ✓ |
| Tools: Windows Disk Cleanup & tray pin / 工具：Windows 磁盘清理与托盘固定 | ✓ | ✓ |
| Save diagnostics / 保存诊断日志 | ✓ | ✓ |
| Pro fan-speed monitoring / Pro 风扇转速监控 | — | ✓ |
| Announcement bar / 公告条 | — | ✓ |

> Features may change as StatViewer evolves.  
> 功能可能会随着 StatViewer 的后续版本持续更新。

---

## Design Philosophy / 产品理念

### Real-Time / 实时

StatViewer focuses on the information that matters **right now**.

StatViewer 专注于用户**当前这一刻**真正需要了解的数据。

It is designed to answer questions such as:

它主要用于回答：

- What is my CPU doing right now?
- 当前 CPU 正在以什么状态运行？
- How much power is the GPU using?
- 当前 GPU 正在消耗多少功耗？
- What frequency is the hardware running at?
- 当前硬件运行在什么频率？
- What is the current temperature?
- 当前温度是多少？
- What FPS is the application producing?
- 当前应用的 FPS 是多少？

### Lightweight / 轻量

StatViewer is designed to stay out of the way.

It does not aim to become a general-purpose system management suite.
It provides the monitoring data without unnecessary background features.

StatViewer 不希望成为一个臃肿的系统管理软件。

它只提供硬件与性能监控所需要的数据，不加入与核心用途无关的系统管理功能。

### Focused / 专注

StatViewer does not automatically optimize your computer or tell you how to configure it.

It provides the underlying real-time data and leaves analysis and decision-making to the user.

StatViewer 不负责自动优化，也不会告诉用户应该如何调整系统。

它负责提供真实、及时的数据，分析和决策交给用户自己完成。

---

## Privacy / 隐私

### Standard Edition / 普通版

StatViewer Standard is fully offline.

All monitoring data is collected and processed locally on the user's computer.
The Standard edition makes no network requests and does not collect telemetry,
usage analytics or hardware monitoring data.

**普通版完全离线运行。**

所有监控数据均在本机采集与处理。普通版不进行网络通信，
不收集遥测数据、使用分析数据或硬件监控数据。

- No telemetry / 无遥测
- No analytics / 无使用分析
- No advertising / 无广告
- No account required / 无需账号
- No hardware data upload / 不上传硬件监控数据

### Pro Edition / Pro 版

StatViewer Pro does not collect telemetry or hardware monitoring data.

Network communication is limited to license activation, authorization checks,
version checks, announcement retrieval, user-initiated in-app update downloads
and optional account actions initiated by the user.

**Pro 版不收集遥测数据，也不会上传硬件监控数据。**

Pro 版仅在许可证激活、授权校验、版本检查、公告拉取、用户主动发起的应用内
更新下载及可选邮箱账号操作中进行网络通信。

During Pro activation and authorization checks, StatViewer uses purpose-specific
salted HMAC-SHA256 hashes of CPU, motherboard and boot-drive hardware serials.
It no longer uses an Install ID or device_id. Plaintext hardware identifiers are
neither displayed nor uploaded. The optional email account is recommended but
not required; if used, only the email, verification state and account credential
required for account ownership, support lookup and security notices are collected.

Pro 版激活与授权校验使用 CPU、主板和启动盘硬件序列号的用途专属加盐 HMAC-SHA256 哈希，不再使用 Install ID 或 device_id，不展示或上传明文硬件标识。可选邮箱账号推荐绑定，但不强制；仅在用户主动使用时采集账号归属、客服定位和安全通知所需的邮箱、验证状态与账号凭据。

For complete privacy details, please refer to the official privacy policy.

完整隐私说明请参阅官方网站上的隐私政策。

**[Privacy Policy / 隐私政策](https://statviewer.toputils.top/privacy)**

---

## Permissions / 权限说明

- **Administrator privilege (optional, Pro only)**: FPS monitoring uses ETW and requires administrator privilege. Pro launches the dedicated `StatViewer.FpsHost.exe` only while FPS and at least one FPS detail are enabled; the host exits when FPS or all FPS details are disabled. Pro may also install the PawnIO kernel driver with UAC confirmation to read CPU/GPU temperature and power.
- **管理员权限（可选，仅 Pro 版）**：FPS 监控使用 ETW，需要管理员权限。Pro 仅在 FPS 与至少一个 FPS 子项启用期间启动专用 `StatViewer.FpsHost.exe`，FPS 或全部 FPS 子项关闭后 Host 退出；Pro 也可在 UAC 确认后安装 PawnIO 内核驱动以读取 CPU/GPU 温度与功耗。
- **Standard**: never requests elevation, never shows UAC and installs no drivers.
- **普通版**：不请求提权、不弹出 UAC，也不安装任何驱动。

---

## Download / 下载

### StatViewer Pro

**Latest Release / 最新版本：`v1.6.1`**

| Edition / 版本 | Format / 格式 | Architecture / 架构 | GitHub | Gitee |
|---|---|---|---|---|
| Installer / 安装版 | NSIS | x64 | [Download](https://github.com/KrisShin/StatViewer-Releases/releases/latest/download/StatViewer-Pro-installer-v1.6.1-x64.exe) | [Download](https://gitee.com/KrisShin/stat-viewer-releases/releases/download/v1.6.1/StatViewer-Pro-installer-v1.6.1-x64.exe) |
| Installer / 安装版 | MSI | x64 | [Download](https://github.com/KrisShin/StatViewer-Releases/releases/latest/download/StatViewer-Pro-installer-v1.6.1-x64.msi) | [Download](https://gitee.com/KrisShin/stat-viewer-releases/releases/download/v1.6.1/StatViewer-Pro-installer-v1.6.1-x64.msi) |
| Portable / 便携版 | ZIP | x64 | [Download](https://github.com/KrisShin/StatViewer-Releases/releases/latest/download/StatViewer-Pro-portable-v1.6.1-x64.zip) | [Download](https://gitee.com/KrisShin/stat-viewer-releases/releases/download/v1.6.1/StatViewer-Pro-portable-v1.6.1-x64.zip) |

**SHA256 Checksums / SHA256 校验文件：** [GitHub](https://github.com/KrisShin/StatViewer-Releases/releases/latest/download/SHA256SUMS-Pro.txt) · [Gitee](https://gitee.com/KrisShin/stat-viewer-releases/releases/download/v1.6.1/SHA256SUMS-Pro.txt)

### Verify Downloads / 校验下载

Each public Pro package has an accompanying `.sha256` file, and all hashes are also collected in `SHA256SUMS-Pro.txt`. Use PowerShell to calculate the downloaded file hash and compare it with the official checksum file. A matching hash confirms that the file is the same file published by the official repository, regardless of the download channel.

每个公开 Pro 安装包都附带 `.sha256` 文件，所有哈希也会汇总到 `SHA256SUMS-Pro.txt`。可使用 PowerShell 计算下载文件的哈希并与官方校验文件对比；哈希一致即可确认该文件与官方仓库公开发布的文件相同，与下载渠道无关。

```powershell
Get-FileHash .\StatViewer-Pro-installer-v1.6.1-x64.exe -Algorithm SHA256
```

> This repository provides the official public releases of **StatViewer Pro**.
>
> 本仓库提供 **StatViewer Pro 的官方公开发行版本**。

### Standard Edition / 普通版

StatViewer Standard is distributed through the Microsoft Store.

StatViewer 普通版通过 Microsoft Store 发布，并支持商店自动更新。

**[Get StatViewer Standard from Microsoft Store / 从 Microsoft Store 获取普通版](https://apps.microsoft.com/detail/9PPJKKZMJ9NF)**

---

## System Requirements / 系统要求

- Windows 10 version 1809 or later, or Windows 11 / Windows 10 1809 或更高版本，或 Windows 11
- No .NET Framework runtime required (native Rust) / 无需安装 .NET Framework 运行时（Rust 原生实现）
- x64 / x64

---

## Installation / 安装

### Pro Installer / Pro 安装版

Download the NSIS or MSI package and run the installer.

下载 NSIS 或 MSI 安装包并运行安装程序。

The installer provides Start Menu and Desktop shortcuts. NSIS upgrades reuse the existing install path and offer a Default path button; changing directories removes the previous installation first. Unsafe folders require separate confirmation and manual administrator approval at every launch, and no-UAC elevation tasks are kept in sync with the actual directory permissions. Pro also supports in-app speed-tested updates with progress, background downloads and tray reminders.

安装程序会创建开始菜单与桌面快捷方式。NSIS 覆盖安装会沿用已有安装路径，并提供「默认路径」按钮；切换安装目录前先卸载旧版本。选择非安全目录时会独立提示并二次确认，安装后每次启动都需要手动授权管理员权限；免 UAC 提权任务会按实际目录权限同步维护。Pro 还支持应用内测速更新、进度显示、后台下载与托盘提醒。

### Pro Portable / Pro 便携版

Download the ZIP package, extract it to any directory, and run StatViewer.

下载 ZIP 压缩包，解压到任意目录后即可运行 StatViewer。

No installation is required.

无需安装。

### Standard / 普通版

Get StatViewer Standard from the Microsoft Store.

普通版请通过 Microsoft Store 获取。

---

## Release History / 版本历史

Complete release history and changelogs are available here:

完整版本历史与更新日志：

**[GitHub Releases](https://github.com/KrisShin/StatViewer-Releases/releases)**

**[Gitee Releases](https://gitee.com/KrisShin/stat-viewer-releases/releases)**

---

## Official Links / 官方链接

- **Official Website / 官方网站:** [StatViewer](https://statviewer.toputils.top/)
- **Microsoft Store / Microsoft Store:** [StatViewer Standard](https://apps.microsoft.com/detail/9PPJKKZMJ9NF)
- **GitHub Releases / GitHub 发行仓库:** [StatViewer-Releases](https://github.com/KrisShin/StatViewer-Releases)
- **Gitee Releases / Gitee 发行仓库:** [StatViewer Releases](https://gitee.com/KrisShin/stat-viewer-releases)

---

## About / 关于

StatViewer is an independent Windows application developed by two developers: [Kris](https://github.com/KrisShin) and [Elyven](https://github.com/liuyashoot).

StatViewer 是一款独立开发的 Windows 应用程序,由 [Kris](https://github.com/KrisShin) 与 [Elyven](https://github.com/liuyashoot) 两人共同开发。

StatViewer is part of [TopUtils](https://toputils.top).

StatViewer 是 [TopUtils · 顶尖工具](https://toputils.top) 工具集的一员。

**StatViewer Standard and StatViewer Pro are two editions of the same product,
distributed through different channels with different feature sets.**

**StatViewer 普通版与 Pro 版属于同一产品的两个版本，
通过不同渠道发行，并提供不同的功能范围。**

---

## License / 许可

StatViewer Standard is free.

StatViewer Pro is a paid edition with online license activation and validation.

StatViewer 普通版免费。

StatViewer Pro 为付费版本，通过在线许可证激活与授权校验提供授权服务。

Third-party component licenses and notices are included with the corresponding release.

第三方组件的许可证及相关声明包含在对应发行版本中。

**[Third-Party Notices / 第三方声明 (GitHub)](https://github.com/KrisShin/StatViewer-Releases/blob/main/THIRD-PARTY-NOTICES.md)**  ·  **[Third-Party Notices / 第三方声明 (Gitee)](https://gitee.com/KrisShin/stat-viewer-releases/blob/main/THIRD-PARTY-NOTICES.md)**
