---
name: frontend-component-research
description: 新增或明显重设计前端页面、窗口、组件时，在 Image2 原型前完成组件选型，评估项目复用、外部组件许可和依赖成本。纯逻辑改动、仅改文案或小修样式时不触发。
---

# Frontend component research

Keep research read-only. Do not run `add` commands, install dependencies, or write application files. Use existing search tools if helpful, or inspect the project and official sources directly. This skill requires no additional scripts, MCP servers, or runtime dependencies.

## Start with the project

1. Look for similar implementations in nearby pages, shared components, and their call sites. Check design guidelines, theme tokens, and interaction patterns. Verify framework versions, styling tools, and animation libraries in the dependency manifest and lockfile.
2. Identify the key components users need to complete their tasks. Check whether existing components cover the required states, mobile layouts, keyboard interactions, and reduced-motion preferences. Reuse suitable components first. Prefer a small adaptation through existing extension points when needed. Skip external research if the project already covers every requirement.

## Research only what is missing

Choose the one or two most relevant libraries from the [component catalog](references/catalog.md) based on the stack and use case. Do not survey the entire catalog. Inspect each candidate's official demo, documentation, and source for the relevant version. Check behavior, configuration options, imports, styles, and runtime requirements. Never switch stacks or bring in a whole suite for one component.

Before reusing or adapting external code, verify that the specific component is free, its license permits the intended commercial use, and you can meet obligations such as retaining notices. Check new dependencies and version compatibility. Exclude paid Pro offerings. Verify images, fonts, icons, and third-party code separately. If the evidence is incomplete, state what remains unverified. Use the design only as a reference and do not copy code or assets with unclear licensing.

## Recommend an approach before prototyping

Give one sentence per key component with its name, one of the following decisions, and the main reason. Cite the actual file path for local components. For external candidates, include the specific source, license, and any new dependencies.

- **Reuse as is** when the existing API and styling meet the requirements.
- **Adapt locally** when a small change is enough. State what to keep and what to change, such as keeping a dialog's focus management while adjusting its content layout.
- **Use as design inspiration only** when a layout or interaction is worth studying. Identify the useful detail without copying the implementation.
- **Build a custom component** when existing options lack a key capability or cost too much to integrate. Explain the deciding factor.

Stop here for research-only requests. For design work, follow the project's Image2 workflow. For a new page, window, or component, create a visual prototype first. Wait for prototype approval before installing selected components or writing code. If Image2 is unavailable, disclose the limitation, provide an alternative prototype under the project rules, and wait for approval. Never substitute a full prototype image for an interactive interface.
