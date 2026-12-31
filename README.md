<h1 align="center">Frontend Component Research</h1>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

一个帮助 Codex 在写前端代码前完成组件选型的 Skill。它先检查项目里已经有哪些组件，只有遇到缺口时，才从索引中挑选 1–2 个相关库，核对官方示例、源码、商用许可和依赖。

适用于新增或明显重设计页面、窗口和组件。纯逻辑改动、文案调整和小范围样式修复无需触发。

## 使用示例

在 Codex 中打开要开发的前端项目，输入 `$frontend-component-research`，再说明要做的界面和限制条件。

**只做选型**

> $frontend-component-research 为 React 产品首屏选型。主按钮沿用项目样式，客户标志需要循环滚动，并支持减少动效。请说明哪些组件能直接用、哪些需要改造。只给选型结论，不生成原型，不安装组件。

**选型后继续做原型**

> $frontend-component-research 重设计 Vue 工作台。左侧是可调宽度的文件列表，右侧是编辑区。先检查项目里的分栏组件，不要引入整套 UI 库。选型后用 Image2 生成视觉原型，等我确认再编码。

## 如何判断是否值得复用

Codex 会先读项目的共享组件、调用位置、设计规范和依赖清单，再为每个关键组件给出一个结论和最重要的理由。下面以工作台为例，实际结论取决于项目代码。

| 结论 | 示例 |
| --- | --- |
| 直接复用 | 现有工具栏已支持键盘操作和窄屏折叠，可以沿用。 |
| 局部改造 | 保留现有对话框的焦点管理，只调整内容布局。 |
| 仅借鉴设计 | 项目未接入 Nuxt UI，可参考 DashboardPanel 的拖动手柄交互，引入整套依赖的成本过高。 |
| 自定义 | 现有分栏组件无法满足编辑区的最小宽度约束，也没有扩展接口，需要自行实现尺寸控制。 |

项目内的结论会指向实际文件。外部候选会附上具体来源、许可证和新增依赖。调研期间不运行 `add`，不安装组件，也不改业务文件。新页面、窗口或组件需要先完成视觉原型，确认后再安装组件和编码。

## 安装到 Codex

将仓库克隆或下载到本地，在仓库根目录打开 PowerShell。以下命令会把当前目录链接到用户级 Skills 目录。已有同名项时先检查其目标，避免覆盖。

```powershell
$skills = Join-Path $HOME '.agents\skills'
$target = Join-Path $skills 'frontend-component-research'
New-Item -ItemType Directory -Path $skills -Force | Out-Null
New-Item -ItemType Junction -Path $target -Target (Get-Location).Path
```

使用 Junction 时只需维护仓库里的文件。若环境不支持目录链接，可将 `SKILL.md` 和 `references/catalog.md` 按原目录结构复制到 `$target`，之后需要手动同步更新。

打开新的 Codex 会话，输入 `$frontend-component-research` 检查是否可选。组件调研无需额外脚本、MCP 或运行依赖。生成视觉原型需要当前环境提供 Image2 能力。

## 组件索引

目前收录 25 个项目。目录按技术栈和用途组织，先找到缺的那类，再按项目现有依赖选 1–2 个查官方示例。

| 要解决的问题 | 从这里找 |
| --- | --- |
| React 首屏、动效与视觉风格 | Fancy Components、Motion Primitives、Magic UI 开源组件、Velora UI 开源版、Neobrutalism Components |
| React / Vue 应用控件与布局 | Mantine、Nuxt UI v4、Naive UI；Vue 动效另外看 Inspira UI |
| Svelte 与纯 HTML/CSS | shadcn-svelte；Pico CSS 适合作为样式基础，100 CSS Designs 适合查视觉示例 |
| 数据表格与图表 | TanStack Table、Apache ECharts |
| 编辑器与交互画布 | Tiptap Editor、React Flow / Svelte Flow、Excalidraw |
| 拖拽、轮播与图标 | dnd kit、Embla Carousel、Lucide |
| 创意网页、滚动动效与 3D 视觉参考 | MengTo/Skills（设计案例、可运行演示与实现参考，不是组件库） |
| 网页动效、微交互、页面转场与滚动叙事 | Animation Handbook（原生 HTML/CSS/JavaScript 的可交互动效示例、参数与提示词，不是组件库） |
| CSS 微交互、状态反馈、表单与无障碍动效 | uxe-skills（100+ 动效及交互规则，MIT；作为参考，不自动安装插件或运行脚本） |
| 真实产品交互录屏、触屏手势与转场设计参考 | Open UI（500+ 应用、2,400+ 交互示例；授权未明确，仅设计参考，独立实现） |
| 创意网页、前端视觉设计、多层滚动视差及研究插图 | Gemini DemoLab（Gemini 团队的设计 Skill 与实现参考，Apache-2.0；不自动安装或调用外部模型） |

查看[选型流程](SKILL.md)和[组件索引](references/catalog.md)可了解完整规则及各库的官方 Demo、GitHub 源码和许可原文。两份文件的正文均为英文。

索引中的许可说明只适用于相应项目及其授权范围。使用前仍需核对具体版本和组件，排除付费 Pro，单独检查图片、字体、图标及第三方代码。授权不明时只参考设计，不复制素材或源码。
