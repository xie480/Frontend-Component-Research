# Frontend component catalog

Start with the project's stack and choose one or two libraries that address the gap. Each MIT link points to the repository's license. Covered code is free for commercial use. Retain the copyright and permission notices in copies or substantial portions of the software. Verify the specific version and component before use, and check demo assets and dependencies separately.

## React / Next.js

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| Fancy Components · React | Pointer-responsive typography for a hero section, such as varying font weight by cursor proximity, or text scrolling along an SVG path. | [Docs](https://www.fancycomponents.dev/docs/introduction) · [GitHub](https://github.com/danielpetho/fancy) | Public repository components are free under [MIT](https://github.com/danielpetho/fancy/blob/main/LICENSE). |
| Motion Primitives · React, Motion, Tailwind CSS | An existing design needs a focused effect such as a word-by-word heading reveal or a state transition. | [Docs](https://motion-primitives.com/docs) · [GitHub](https://github.com/ibelick/motion-primitives) | Open-source components are free under [MIT](https://github.com/ibelick/motion-primitives/blob/main/LICENCE.md). |
| Magic UI open-source components · React, Tailwind CSS | A product hero needs a looping row of logos or reviews. Check Marquee for direction controls and pause on hover. | [Marquee demo](https://magicui.design/docs/components/marquee) · [GitHub](https://github.com/magicuidesign/magicui) | Only free components in the public repository are in scope under [MIT](https://github.com/magicuidesign/magicui/blob/main/LICENSE.md). Exclude Magic UI Pro. |
| Velora UI open-source edition · React / Next.js, Tailwind CSS 4, shadcn/ui | Navigation that resizes on scroll or an animated sidebar, especially in projects already using shadcn/ui. | [Demos](https://velora.colorlib.com/components) · [GitHub](https://github.com/ColorlibHQ/velora-ui) | Public repository components and templates are free under [MIT](https://github.com/ColorlibHQ/velora-ui/blob/main/LICENSE). Exclude Velora Pro. |
| Neobrutalism Components · React, Tailwind CSS 4, shadcn/ui | A neobrutalist design calls for thick borders, hard shadows, and tactile button presses. | [Examples](https://www.neobrutalism.dev/) · [GitHub](https://github.com/ekmas/neobrutalism-components) | Public repository components are free under [MIT](https://github.com/ekmas/neobrutalism-components/blob/main/LICENSE). |

## Vue / Nuxt

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| Inspira UI · Vue / Nuxt | A showcase page needs animated backgrounds, text effects, or interactive cards. Check animation and graphics dependencies for each effect. | [Docs and demos](https://docs.inspira-ui.com/docs/en) · [GitHub](https://github.com/unovue/inspira-ui) | Open-source components are free under [MIT](https://github.com/unovue/inspira-ui/blob/main/LICENSE). |
| Nuxt UI v4 · Vue / Nuxt, Reka UI, Tailwind CSS | A workspace needs resizable panels, sidebars, or toolbars. Check whether the project already uses Nuxt UI. | [DashboardPanel docs](https://ui.nuxt.com/docs/components/dashboard-panel) · [GitHub](https://github.com/nuxt/ui/tree/v4) | [v4 incorporates former Pro components](https://nuxt.com/blog/nuxt-ui-v4). Components in the v4 repository are free under [MIT](https://github.com/nuxt/ui/blob/v4/LICENSE.md). Do not assume this covers older Pro releases. |

## Plain HTML/CSS

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| 100 CSS Designs · HTML, CSS | Compare surface treatments, hover reveals, or staggered entrances for a framework-free page. Check global selectors and external resources before reuse. | [Live demos](https://mmrahmanbappi.github.io/100-css-designs/) · [GitHub](https://github.com/mmrahmanbappi/100-css-designs) | Published template code is free under [MIT](https://github.com/mmrahmanbappi/100-css-designs/blob/main/LICENSE). |

## General-purpose UI and additional stacks

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| Mantine — React | Build a product workspace with an app shell, responsive navigation, forms, date inputs, and overlays that share a theme. Check this when the project already uses Mantine or needs a coherent set of controls. | [AppShell docs](https://mantine.dev/core/app-shell/) · [GitHub](https://github.com/mantinedev/mantine) | Repository packages are free under [MIT](https://github.com/mantinedev/mantine/blob/master/LICENSE). |
| Naive UI — Vue 3 | Build a dense operations UI with configurable data tables, trees, forms, and theme overrides without introducing a React stack. | [Docs and demos](https://www.naiveui.com/) · [GitHub](https://github.com/tusen-ai/naive-ui) | Component code is [MIT](https://github.com/tusen-ai/naive-ui/blob/main/LICENSE). The Result illustrations are separately [CC BY 4.0](https://github.com/tusen-ai/naive-ui#license). |
| shadcn-svelte — Svelte / SvelteKit, Tailwind CSS | A Svelte project needs source-owned dialogs, menus, command palettes, or other core controls that can be styled to match the project. | [Docs and demos](https://shadcn-svelte.com/) · [GitHub](https://github.com/huntabyte/shadcn-svelte) | The public copy-in components are free under [MIT](https://github.com/huntabyte/shadcn-svelte/blob/main/LICENSE.md). |
| Pico CSS — semantic HTML, CSS | Quickly style a document, form, or small static tool without a JavaScript framework. Prefer it when the existing HTML structure should stay simple. | [Docs and examples](https://picocss.com/docs) · [GitHub](https://github.com/picocss/pico) | The CSS framework is free under [MIT](https://github.com/picocss/pico/blob/main/LICENSE.md). The project name and logo are not covered. |

## Data tables and visualization

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| TanStack Table — headless TypeScript, React / Vue / Svelte / Solid adapters | A table needs sorting, filtering, column visibility, or pagination while keeping the project's own markup and styling. Look elsewhere if you need a styled grid out of the box. | [Docs and examples](https://tanstack.com/table) · [GitHub](https://github.com/TanStack/table) | Core and repository adapters are free under [MIT](https://github.com/TanStack/table/blob/main/LICENSE). |
| Apache ECharts — JavaScript / TypeScript, Canvas or SVG | An analytics screen needs interactive charts, linked views, zooming, heatmaps, or graph visualizations rather than static chart images. | [Example gallery](https://echarts.apache.org/examples/en/index.html) · [GitHub](https://github.com/apache/echarts) | The chart library is free under [Apache-2.0](https://github.com/apache/echarts/blob/master/LICENSE). Check licenses of external map data, extensions, and framework wrappers separately. |

## Editors and interactive canvases

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| Tiptap Editor — headless ProseMirror, React / Vue / JavaScript | A rich-text editor needs custom formatting, document blocks, or a toolbar that follows the product's own visual system. | [Editor overview](https://tiptap.dev/docs/editor/getting-started/overview) · [GitHub](https://github.com/ueberdosis/tiptap) | Use only the core and public extensions covered by [MIT](https://github.com/ueberdosis/tiptap/blob/main/LICENSE.md). Exclude paid Pro extensions and Tiptap Cloud. |
| React Flow / Svelte Flow — React / Svelte | Build a node-and-edge interface for a workflow, dependency map, or visual pipeline, where users can connect and rearrange custom nodes. | [React examples](https://reactflow.dev/examples) · [Svelte examples](https://svelteflow.dev/examples) · [GitHub](https://github.com/xyflow/xyflow) | Public packages are [MIT](https://github.com/xyflow/xyflow/blob/main/LICENSE). Exclude Pro examples and keep the default attribution per the maintainers' request. |
| Excalidraw — React embeddable whiteboard | Embed a sketch-style canvas for brainstorming, diagrams, or annotation, with import/export rather than a custom drawing engine. | [Package docs](https://docs.excalidraw.com/) · [GitHub](https://github.com/excalidraw/excalidraw) | The public editor package is free under [MIT](https://github.com/excalidraw/excalidraw/blob/master/LICENSE). This does not include hosted Excalidraw+ features. |

## Drag, swipe, and icons

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| dnd kit — React drag-and-drop toolkit | Reorder a list or Kanban board with pointer and keyboard interaction while keeping the existing cards and layout. Check the project's package generation before using examples. | [Docs](https://dndkit.com/) · [GitHub](https://github.com/clauderic/dnd-kit) | Public packages are free under [MIT](https://github.com/clauderic/dnd-kit/blob/master/LICENSE). |
| Embla Carousel — framework-agnostic core, React / Vue / Svelte adapters | A gallery, onboarding flow, or card rail needs precise swipe and snap behavior without adopting the visuals of a prebuilt slider. | [Docs and examples](https://www.embla-carousel.com/) · [GitHub](https://github.com/davidjerleke/embla-carousel) | Public core, adapters, and plugins are free under [MIT](https://github.com/davidjerleke/embla-carousel/blob/master/LICENSE). |
| Lucide — SVG icon set, React / Vue / Svelte and other packages | The project needs a consistent outline icon set for controls, empty states, and navigation. Prefer the installed set if it already covers the need. | [Icon gallery](https://lucide.dev/icons/) · [GitHub](https://github.com/lucide-icons/lucide) | Free for commercial use; the [license](https://github.com/lucide-icons/lucide/blob/main/LICENSE) is ISC for Lucide with MIT for the listed Feather-derived icons. Keep the applicable notices. |

## Design recipes and visual references

| Library and stack | When to look | Official sources | Free scope and license |
| --- | --- | --- | --- |
| MengTo/Skills — design recipes, HTML/CSS/JavaScript, GSAP, Three.js / WebGL | An original landing page, hero, scroll interaction, shader effect, or illustration needs a distinctive visual reference or a small reusable implementation. Start with the matching demo; this is a design/implementation reference collection, not an installable component library. | [GitHub](https://github.com/MengTo/Skills) · [Runnable demos](https://github.com/MengTo/Skills/blob/main/DEMOS.md) · [Screenshot gallery](https://github.com/MengTo/Skills/blob/main/SCREENSHOTS.md) | Repository software and documentation are [MIT](https://github.com/MengTo/Skills/blob/main/LICENSE). Check each demo's assets, fonts, third-party dependencies and any paid tools separately. Prefer independent adaptation; do not install or execute unrelated skills or scripts. |
| Animation Handbook — framework-independent HTML, CSS and JavaScript | Find a specific motion pattern for scroll-driven storytelling, entrance/exit, page transitions, hover or click feedback, typography, 3D and ambient effects. Compare live demos, adjust available settings, then adapt the selected technique to the project's own stack; no library installation or build step is required by the handbook. Check its per-technique README, browser support, performance and reduced-motion behavior. | [Live handbook](https://matinmonshizadeh.github.io/animation-handbook/) · [GitHub](https://github.com/matinmonshizadeh/animation-handbook) · [Technique sources](https://github.com/matinmonshizadeh/animation-handbook/tree/main/animations) | Repository software and documentation are [MIT](https://github.com/matinmonshizadeh/animation-handbook/blob/main/LICENSE). Verify third-party assets separately; famous-site recreations are independent references, not permission to copy brand assets. |
