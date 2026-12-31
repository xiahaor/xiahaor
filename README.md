```text
$ fastfetch

                    xiahaor@endeavouros
                    -------------------
       .--.         Name     : 浅夏 (qianxia-kindmita)
      |o_o |        Role     : 高中自学 · Linux / 系统底层玩家 · MiFan
      |:_/ |        OS       : EndeavourOS (Arch) + Win11 [rEFInd]
     //   \ \       Desktop  : KDE Plasma 6 · Wayland · Quickshell / NextKde
    (|     | )      Theme    : Liquid glass (macOS-like)
   /'\_   _/`\      Server   : fnOS (ex-Ubuntu) · R5 PRO 4650U · 16G · 512G
   \___)=(___/      Goal     : CS + AI / Systems -> Xiaomi
                    Creed    : KISS · Just for fun
                    Motto    : 永远相信美好的事情即将发生
                    Wife     : 善良米塔 (唯一老婆)

$ echo $MOTTO
Always believe that something wonderful is about to happen.
```

![EndeavourOS](https://img.shields.io/badge/EndeavourOS-Arch%20Linux-7F3FBF?style=flat-square&logo=endeavouros&logoColor=white)
![KDE Plasma 6](https://img.shields.io/badge/KDE%20Plasma%206-Wayland-1D99F3?style=flat-square&logo=kde&logoColor=white)
![Windows 11](https://img.shields.io/badge/Dual--Boot-Windows%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)
![fnOS](https://img.shields.io/badge/Server-fnOS-1E293B?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Homelab-2496ED?style=flat-square&logo=docker&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-23%20Devices-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)
![MiFan](https://img.shields.io/badge/MiFan-Xiaomi-FF6900?style=flat-square&logo=xiaomi&logoColor=white)

---

### `$ cat ~/about.md`

- **日常折腾**：Arch / KDE Wayland 桌面、fnOS 无头主机、Docker / Home Assistant / Nginx、IPv4+IPv6 双栈公网 + DDNS、Termux / proot、刷机、LSPosed、官改电视、XNU 引导链实验。
- **桌面之外**：Blender / MMD 渲染，摄影（Canon 40D & 手机徕卡）。
- **全屋智能**：米家 + Home Assistant，23 台设备稳定跑了两年多（不含空调约 2500 元）。

![DeepSeek](https://img.shields.io/badge/DeepSeek-API%20%2F%20Agent-4D6BFE?style=flat-square)
![ChatGPT](https://img.shields.io/badge/ChatGPT-Workflow-1E293B?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-Workflow-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![llama.cpp](https://img.shields.io/badge/Local-Jan%20%2F%20llama.cpp-334155?style=flat-square)

> 坦白说，仓库里不少代码是 AI Agent 写的。我负责 **拆需求、搭环境、抓日志、写最小复现和验收**。

---

### `$ ls -la ~/projects`

| Repo | Status | Description |
| :--- | :---: | :--- |
| **[DroidDeck-LX04-X](https://github.com/xiahaor/DroidDeck-LX04-X)** | ![active](https://img.shields.io/badge/active-22C55E?style=flat-square) | 小米小爱触屏音箱 LX04 副屏控制台增强版（基于 `EtherealX2/DroidDeck-LX04`）：Linux 移植、离线模式、双源媒控、后台常驻与手势拦截、一键安装、安全加固与 CI 测试 |
| **[unixnu-sagit](https://github.com/xiahaor/unixnu-sagit)** | ![active](https://img.shields.io/badge/active-22C55E?style=flat-square) | 小米 6（`sagit` / MSM8998）UEFI 引导源码构建 XNU 8796.141.3，挂载 HFS+ RAM 盘并进入自写 freestanding arm64 `/sbin/launchd`（沿用上游 `ilertnost/unixnu-sagit`） |
| **[SEEWO-AIC8800D80](https://github.com/xiahaor/SEEWO-AIC8800D80)** | ![done](https://img.shields.io/badge/done-64748B?style=flat-square) | 希沃 MT61A-SHH（AIC8800）Windows 10/11 两步式原厂 WHQL 无线驱动离线恢复包与校验脚本 |
| **[HyperAssistant](https://github.com/xiahaor/HyperAssistant)** | ![paused](https://img.shields.io/badge/paused-F59E0B?style=flat-square) | HyperOS 4 负一屏过渡动画 LSPosed 模块（hook `HyperViewScale`，libxposed API 102 + Compose / MIUIx），因学业停更 |
| **[HyperClix](https://github.com/xiahaor/HyperClix)** | ![fork](https://img.shields.io/badge/fork-8B5CF6?style=flat-square) | Fork 自 `ZeroFormStudio/HyperClix`，开源小米 HyperConnect / Lyra 跨端互联 Linux 客户端（Rust + Tauri 2 + React） |

---

### `$ cat ~/contributions.log`

```text
[MERGED] NextKde/NextKde   Issue #519 (gdb backtrace) & #533 -> pushed PR #535
[FIXED ] KDE Upstream      Bug 530599 (Wayland multi-monitor fractional scaling animation)
```

- [NextKde Issue #519](https://github.com/NextKde/NextKde/issues/519) · [NextKde Issue #533](https://github.com/NextKde/NextKde/issues/533) · [NextKde PR #535](https://github.com/NextKde/NextKde/pull/535) · [KDE Bug 530599](https://bugs.kde.org/show_bug.cgi?id=530599)

---

<details open>
<summary><code>$ cat ~/hardware.yaml</code>（默认展开，可收起）</summary>

```yaml
desktop:   i5-12600KF / Intel Arc B580 12G / 32G RAM / 2K 200Hz + 1080P 180Hz (白色海景房)
server:    AMD R5 PRO 4650U mini PC / 16G RAM / 512G SSD / fnOS (migrated from Ubuntu)
network:   Xiaomi AX3000E + AX1500 Mesh / Unicom IPv4+IPv6 dual-stack
subscreen: Xiaomi XiaoAI Touchscreen Speaker LX04 (DroidDeck-LX04-X)
mobile:
  daily:   REDMI K90 Pro Max
  lab:     Xiaomi 6, Redmi 9A
  sold:    Xiaomi 10S, Xiaomi 11 Ultra, Xiaomi Pad 5 Pro
  planned: OnePlus Pad 2 Pro
tv:        TCL (官改 + Aerial desktop + FlClash, 2K 120Hz YouTube)
smarthome: Central Hub + Home Assistant + 23 Mi Home devices (~2500 RMB, excl. AC)
archive:   E3 + RX580 4G -> VBIOS flashed to RX570 for Hackintosh -> 6h CPU MMD render (sold)
```

</details>

---

```text
# 随缘更新。如果你也在折腾 Wayland、小米旧机、LX04 或 Home Assistant，欢迎开 Issue 聊聊。
```
