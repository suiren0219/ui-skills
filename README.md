# UI Skills

一组给 AI agent（ZCode / Claude Code / Agents Skills 格式）使用的界面与动效设计规范。每个子目录是一份独立 skill：`SKILL.md` 提供触发条件与红线纪律，`references/` 放实测色值、组件签名、动效参数和来源索引。

规范不是凭空写的，每份都标明了基准来源——截图实测、Compose 源码实测或官方框架仓库。目的是让 agent 在写界面时按已有设计语言落地，而不是每次重新发明一套样式。

## 收录（共 7 份）

按定位分为四类：**视觉设计语言**（`ksu-ui` / `czero-ui` / `nexio-ui` / `nexioui-lib`）、**跨页面转场动效**（`hyperchanger-motion`）、**全平台总纲**（`fruit-flavor-design`）和**框架选型**（`rust-desktop-ui`）。

| Skill | 类别 | 基准来源 | 适用场景 | 实作案例 |
| --- | --- | --- | --- | --- |
| [`ksu-ui`](ksu-ui/SKILL.md) | 视觉规范 | KernelSU 官方 / KernelSU-Next / SukiSU-Ultra 三家 Compose 源码 | root 管理器风格：Monet 动态色 + AMOLED、实底状态卡、StatusTag 徽章、液态玻璃悬浮底栏 | [管理面板](showcase/ksu-ui/dashboard.png) |
| [`czero-ui`](czero-ui/SKILL.md) | 视觉规范 | CZero（Xocio/CZero）官方截图实测取色 | 工具型数据卡流：浅灰底白卡、超大纯黑数字、状态 tint 卡；含 App 页面与桌面 widget 两套规范 | [课表页](showcase/czero-ui/schedule.png) |
| [`nexio-ui`](nexio-ui/SKILL.md) | 视觉规范 | [NexioSchedule](https://github.com/suiren0219/gdust-v2/tree/main/nexio) 工程真实源码（旧 fork 已归档，现行在 `gdust-v2/nexio/`） | Miuix 设置页体系：20dp 连续圆角卡、胶囊按钮、CardExpand 淡入渐变、柔光玻璃/磨砂 | [设置页](showcase/nexio-ui/mcp-service.png) |
| [`nexioui-lib`](nexioui-lib/SKILL.md) | 控件库规范 | [HaoZai000/NexioUI](https://github.com/HaoZai000/NexioUI) 控件库源码（Apache-2.0） | 库层规范：`NexioTheme` 语义色板、按压高光替代水波纹、弹簧动效、液态玻璃 backdrop；与 `nexio-ui` 分工见该 skill 首页 | — |
| [`hyperchanger-motion`](hyperchanger-motion/SKILL.md) | 转场动效 | [ColdP/HyperChanger](https://github.com/ColdP/HyperChanger) 固定提交源码分析（AGPL-3.0） | Compose 应用内共享视图/一镜到底转场：源卡片到页面、统一进度、返回与退出覆盖层生命周期；不涉及系统 Hook | — |
| [`fruit-flavor-design`](fruit-flavor-design/SKILL.md) | 全平台总纲 | Apple Human Interface Guidelines | 全平台 UI/UX 总纲：工作流、平台差异、Design Tokens、组件状态清单、质量红线 | 贯穿各项目，无独立截图 |
| [`rust-desktop-ui`](rust-desktop-ui/SKILL.md) | 桌面选型 | GPUI Kit / egui / Slint / Iced / Tauri 官方仓库 | Rust 桌面应用：GUI 框架选型、历史记录与托盘设计、交付验证边界 | — |

## 使用方式

把需要的 skill 目录复制到 agent 对应的 skills 目录即可（只需复制包含 `SKILL.md` 的子目录，不必复制 `showcase/`）：

```text
~/.zcode/skills/          # ZCode
~/.claude/skills/         # Claude Code
~/.agents/skills/         # 通用 Agents Skills 目录
```

每个 skill 的 `description` 字段已写好触发条件，agent 会在相关任务里自动加载；也可以直接点名，例如「用果子味道做这个界面」「照 SukiSU 改」「用一镜到底转场」。

## 优先级

几份规范同时存在时的裁决顺序：

1. 用户点名某个具体设计语言（「CZeroX 风格」「KSU 风格」「Nexio 风格」）→ 对应 skill 的实测值优先；
2. 没点名 → `fruit-flavor-design` 的 HIG 理念打底，落到项目已有的设计语言（Miuix / Material 3），不强行换库；
3. 具体 skill 与总纲冲突时，以具体 skill 的实测取值为准，各 skill 的红线章节已写明这条规则。

`hyperchanger-motion` 只补充跨页面动效与生命周期，沿用现有视觉规范。它可以搭配任一设计语言，不覆盖配色、排版或组件库选择。

## 共同约定

- **先读基准再动手**：截图 / 源码 / 仓库实测，不凭印象写系统色。
- **禁改 vendor 源码**：Miuix 等上游组件库不改，风格只通过 token 与组合实现。
- **红线即自检**：每份 skill 末尾都有可判定的「不合格」条目，交付前逐条过。
- **数值可追溯**：色值、圆角、间距、动效时长都标注来源文件或截图，不发明尺寸。

## 实作记录

[`USAGE.md`](USAGE.md) 按项目记录每个 skill 的落地程度（深度落地 / 局部应用 / 仅参考）和证据链接。截图放在 [`showcase/`](showcase/README.md)，附隐私与真实性说明，与规范正文隔离。

使用记录里也有**不属于任何现有 skill** 的实作：`astrbot_plugin_schedule_lite` 的控制台是一套独立的 Miuix / HyperOS Web 移植，创建时间早于本仓库全部 skill，因此标为「独立实现」，不并入某个 skill 的案例。

## 目录结构

```text
ui-skills/
├── ksu-ui/
│   ├── SKILL.md
│   └── references/            # 三家管理器各自的规范
├── czero-ui/
│   ├── SKILL.md
│   ├── references/            # tokens / components / widgets
│   └── assets/                # 官方截图基准
├── nexio-ui/SKILL.md
├── nexioui-lib/               # 上游控件库规范，含 references/tokens|components|motion
├── hyperchanger-motion/       # 一镜到底动效，含 references/integration|motion|sources
├── fruit-flavor-design/SKILL.md
├── rust-desktop-ui/SKILL.md
├── showcase/                  # 实作截图，不参与 skill 加载
├── tools/sync.sh              # 本机源目录 -> 仓库，单向
├── USAGE.md
├── README.md
└── LICENSE
```

## 隔离与维护

- **按维护来源隔离**：最初五份 skill 从本机源目录经 `tools/sync.sh` 单向复制；`nexioui-lib` 与 `hyperchanger-motion` 由本仓库直接维护，不在脚本覆盖列表中。仓库改动不会自动写回本机或修改其他项目。
- **skill 自包含**：每个目录只依赖自身文件；跨 skill 的引用只出现在「冲突裁决」文字里，不加载对方的文件。
- **截图不进 skill**：`showcase/` 与 skill 目录分离，避免素材体积影响 skill 加载，也避免把项目细节混进通用规范。
- **发布前脱敏**：`sync.sh` 会把 skill 正文里的本机项目路径替换为公开仓库地址；新增内容若含本地路径，提交前要检查。
- **同步状态检查**：`tools/sync.sh --check` 只报告差异，不写文件。

## 许可

本仓库自撰的规范文本采用 MIT，见 [LICENSE](LICENSE)。

各 skill 中引用的第三方项目（KernelSU、KernelSU-Next、SukiSU-Ultra、CZero、Miuix、NexioUI、SoftGlass、HyperChanger 等）版权归各自作者所有；规范文本以独立描述、参数记录与来源索引为主。第三方资源的权利仍归原作者。

`hyperchanger-motion` 固定分析 HyperChanger 的 `9c9597ef` 提交；该版本 NOTICE 声明组合分发采用 AGPL-3.0，原创文件保留 AGPL-3.0-or-later。此 skill 未附带上游源码；后续直接移植代码时须另查文件头、LICENSE 与 NOTICE，不能以本仓库文本的 MIT 声明替代。

`nexioui-lib` 描述的上游 NexioUI 采用 Apache-2.0，其 `NOTICE` 另声明部分视觉与动效参数参考了小米 HyperOS / COUI，相关权利归小米集团，商用需自行确认授权。该约束同样适用于本仓库中与 NexioUI 相关的条目。
