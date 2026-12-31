<h1 align="center">Frontend Component Research</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

A skill that helps Codex select components before writing frontend code. It first checks the project's existing components. Only when a gap is identified does it select one or two relevant libraries from the catalog and review their official examples, source code, commercial-use licenses, and dependencies.

Use it when adding or substantially redesigning pages, windows, or components. Pure logic changes, copy edits, and small style fixes do not require it.

## Usage examples

Open the frontend project in Codex, enter `$frontend-component-research`, and describe the desired interface and constraints.

**Component selection only**

> $frontend-component-research Select components for a React product landing page. Keep the project's existing primary button style. Client logos should scroll continuously and support reduced motion. Explain which components can be used directly and which need adaptation. Give selection recommendations only; do not generate a prototype or install components.

**Selection followed by a prototype**

> $frontend-component-research Redesign a Vue workbench with a resizable file list on the left and an editor on the right. Check the project's existing split-pane components first; do not bring in an entire UI library. After selection, use Image2 to generate a visual prototype and wait for my approval before coding.

## How reuse decisions are made

Codex first reads the project's shared components, usage sites, design guidelines, and dependency manifest. It then gives a verdict and the main reason for each important component. The workbench examples below are illustrative; actual recommendations depend on the project code.

| Verdict | Example |
| --- | --- |
| Reuse directly | The existing toolbar supports keyboard navigation and narrow-screen collapsing. |
| Adapt locally | Keep the existing dialog's focus management and modify only the content layout. |
| Borrow the design only | The project does not use Nuxt UI. Borrow the interaction design of DashboardPanel's resize handle without adding the entire dependency. |
| Build a custom component | Existing split-pane components cannot enforce the editor's minimum width and lack extension points, so implement size control independently. |

Project-specific conclusions link to actual files. External candidates include sources, licenses, and additional dependencies. During research, do not run `add`, install components, or modify business-logic files. New pages, windows, or components require a visual prototype and approval before installation and coding.

## Install in Codex

Clone or download the repository locally and open PowerShell in its root. The commands below link the current directory to the user-level Skills directory. If an entry already exists, check its target first to avoid overwriting it.

```powershell
$skills = Join-Path $HOME '.agents\skills'
$target = Join-Path $skills 'frontend-component-research'
New-Item -ItemType Directory -Path $skills -Force | Out-Null
New-Item -ItemType Junction -Path $target -Target (Get-Location).Path
```

With a junction, you only need to maintain files in the repository. If directory links are unavailable, copy `SKILL.md` and `references/catalog.md` into `$target` while preserving their directory structure; future updates must then be synchronized manually.

Start a new Codex session and enter `$frontend-component-research` to check its availability. Component research needs no additional scripts, MCP servers, or runtime dependencies. Visual prototyping requires Image2 support in the current environment.

## Component catalog

The catalog currently includes 25 projects, organized by technology stack and use case. Find the missing category, then select one or two candidates compatible with the project's existing dependencies and consult official examples.

| Problem to solve | Where to look |
| --- | --- |
| React landing pages, motion and visual style | Fancy Components, Motion Primitives, Magic UI open-source components, Velora UI open-source edition, Neobrutalism Components |
| React / Vue application controls and layout | Mantine, Nuxt UI v4, Naive UI; for Vue motion, also see Inspira UI |
| Svelte and plain HTML/CSS | shadcn-svelte; Pico CSS for styling foundations; 100 CSS Designs for visual examples |
| Data tables and charts | TanStack Table, Apache ECharts |
| Editors and interactive canvases | Tiptap Editor, React Flow / Svelte Flow, Excalidraw |
| Drag and drop, carousels, and icons | dnd kit, Embla Carousel, Lucide |
| Creative websites, scroll effects, and 3D visual references | MengTo/Skills (design examples, runnable demos, and implementation references, not a component library) |
| Web animations, microinteractions, page transitions, and scrolling narratives | Animation Handbook (interactive vanilla HTML/CSS/JavaScript examples, parameters, and prompts, not a component library) |
| CSS microinteractions, status feedback, forms, and accessible motion | uxe-skills (100+ motion and interaction rules, MIT; reference only, no automatic plugin installation or script execution) |
| Real product interaction recordings, touch gestures, and transition design | Open UI (500+ apps and 2,400+ interaction examples; licensing unclear, design reference only, implement independently) |
| Creative websites, frontend visual design, layered scrolling parallax, and research illustrations | Gemini DemoLab (design skill and implementation references from the Gemini team, Apache-2.0; no automatic installation or external model calls) |

See the [selection workflow](SKILL.md) and [component catalog](references/catalog.md) for the full rules, official demos, GitHub source code, and original licenses. Both documents are written in English.

License notes in the catalog apply only to the relevant project and license scope. Before use, check the specific version and component, exclude paid Pro offerings, and independently verify images, fonts, icons, and third-party code. When licensing is unclear, use the design as reference only; do not copy assets or source code.
