<div align="center">

  # MAGI 战术 HUD

  **把 Hermes Desktop 变成 NERV 战术指挥台：窗口后是动态六边形同步网格与旋转的 MAGI 三贤拓扑环，消息框上是实时打字的 `同步率` 遥测条与 AT 力场冲击波。**

  Hermes Desktop 的战术 HUD 动画主题，含 **NERV 指挥（暗）** 与 **MAGI 实验室蓝图（亮）** 两种模式。
  打字可驱动 `同步率` 波形从 `42.0%` 到 `99.9%`，按 **回车** 会放射金色六边形 AT 力场冲击波，也可以拨动角落的 **校准** / **警报** 开关。

  <sub><a href="../README.md">← 全部主题</a> &nbsp;·&nbsp; 适用于 <a href="https://github.com/NousResearch/hermes-agent">HERMES DESKTOP</a> &nbsp;·&nbsp; 版本 0.1.0 · 中文</sub>

</div>

![MAGI 战术 HUD：NERV 背景、旋转的 MELCHIOR-1 / BALTHASAR-2 / CASPER-3 三贤拓扑环与实时同步率波形控制台](assets/catalog-banner.png)

## 一分钟上手

需要 Hermes Desktop `0.22.2` 或更高版本（新版界面）。

**1. 安装。** 在终端运行：

```sh
hermes plugins install NeoAiLabs/hermes-themes/hermes-magi
```

<details>
<summary>或从 Hermes Desktop 安装</summary>

<br />

打开 **Hermes Market → Plugins → Install from Git**，输入：

```text
NeoAiLabs/hermes-themes/hermes-magi
```

</details>

**2. 启用。** 在 **Plugins** 列表里打开 **MAGI 战术 HUD**。

**3. 切换主题。** 在消息框输入并回车：

```text
/skin magi-hud
```

## 暗色与亮色

- **NERV 指挥（暗色）：** 深黑曜炭色（`#0B0A0A` / `#141210`）、战术琥珀橙（`#FF8C1A`）、警报绯红（`#E63946`）、高亮青遥测色（`#38E8FF`），带 CRT 扫描线与半透明 HUD 面板。
- **MAGI 实验室蓝图（亮色）：** 干净的灰白工程终端（`#F4F7FA` / `#E7EEF5`）、深技术炭灰（`#1A2433`）、钴蓝（`#1B5299`）、警告朱红（`#D94826`），以及干净的制图网格。

## 战术控制台与交互

- **MAGI 三贤背景：** 动态六边形同步网格与缓慢旋转的神经网络拓扑环（`MELCHIOR-1`、`BALTHASAR-2`、`CASPER-3`）；在首页全亮度显示，进入聊天后平滑变暗以保证可读性。
- **实时 `同步率` 控制台：** 发光锁定括号贴住输入框顶部（打开状态托盘时自动跟随），带一个紧凑的 `同步率 42.0% → 99.9%` 仪表和随打字速度上升的波形柱，颜色从琥珀 → 高亮青 → 超载绯红。
- **回车 = AT 力场冲击波：** 按 **回车** 会在整个视口放射一圈扩大的金色六边形 AT 力场冲击波。
- **校准开关（左下角）：** 点击后一道青色谐波校准扫描掠过输入框与 MAGI 拓扑环。
- **警报开关（右下角）：** 点击后整个界面进入 4 秒的 **紧急红色警报** 绯红线框脉冲，并滚动斜向危险警示条。

## 命令面板操作

按 <kbd>Ctrl</kbd> <kbd>K</kbd>（macOS 是 <kbd>⌘</kbd> <kbd>K</kbd>）：

- **MAGI HUD：切换动画** — 暂停 / 恢复动态场景（会记住）。
- **MAGI HUD：切换战术 HUD** — 保留背景但隐藏输入框上的控制台（会记住）。
- **MAGI HUD：触发 AT 力场** — 立即放射一圈六边形 AT 力场冲击波。
- **MAGI HUD：紧急红色警报** — 触发 4 秒绯红线框红色警报序列。

## 性能与隐私

- **零网络请求、零外部依赖：** 嵌入的 NERV 背景图（紧凑 WebP data URI）与纯程序化 Canvas 2D 遥测，全部放在一个自包含 ESM 插件（[`desktop/plugin.js`](desktop/plugin.js)）里。
- **轻量：** 背景画布 30 fps（静态渐变/扫描线缓存），前景 HUD 60 fps；在 `prefers-reduced-motion: reduce`、`document.hidden` 和空闲休眠（聚焦 60 秒 / 失焦 6 秒）时自动暂停，并通过 `ctx.onDispose` 完整清理。

## 更新或移除

```sh
hermes plugins update magi-hud
hermes plugins remove magi-hud
```

## 中文化说明

本分支把插件自身画的界面文案翻成中文（同步率、校准、警报、命令面板项等）；`MELCHIOR-1` / `BALTHASAR-2` / `CASPER-3` 等代号与 `/skin magi-hud` 命令保持不变。上游更新可能覆盖本补丁。

## 许可

[MIT](LICENSE)。
