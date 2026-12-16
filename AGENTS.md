# CRUSH.md - Codebase Reference for Agents

## Content boundary

This repository is awesome-ai-hardware (`https://github.com/0xWelt/awesome-ai-hardware`), one English list. The live site is `https://0xwelt.github.io/awesome-ai-hardware/`.

The list is hardware whose core selling point is AI or an AI agent: a device a person buys because of that agent. In-scope form factors are AI phones, AI glasses, and AI wearables (pins, pendants, voice recorders, earbuds). Robot whole machines are not listed here; they belong in [awesome-embodied-ai](https://github.com/0xWelt/awesome-embodied-ai), Robot Bodies.

Out of scope:

- Chips, NPUs, accelerators, dev boards, and edge-compute boxes.
- Software-only products. Those belong in [awesome-agent-ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem).
- A mainstream phone, pair of glasses, or wearable that only added an assistant feature. The agent has to be why the product exists.
- Robot whole machines, including desktop companion robots and humanoids. They belong in [awesome-embodied-ai](https://github.com/0xWelt/awesome-embodied-ai), Robot Bodies (`contents/robot-bodies/`), so the same robot is not listed in both places.

One product, one file. Do not list the same device twice, and do not add a second file for a companion app, skill, or protocol that only reaches a product already listed.

## Taxonomy and placement

Three sections, filed directly under `contents/`. Do not add another directory level until a form factor inside a section has its own entries and no longer fits the section description.

- `contents/ai-phones/` — phones sold as AI or agent phones.
- `contents/ai-glasses/` — glasses sold as AI products.
- `contents/ai-wearables/` — pins, pendants, voice recorders, earbuds, and similar worn devices. File them directly in this folder.

These three section folders are the taxonomy, including a section that has no entries yet. Keep the folder and its `_meta.md`. Do not add a fourth top-level section for a product that fits one of these three. yaal ignores a directory with no entries under it, so an empty section does not appear on the site until it has an entry.

Every folder has `_meta.md` with YAML `title:` and a short English description in the body. Put the product in the folder that matches how it is sold. If two form factors could apply, use the one the vendor leads with, and do not copy the file.

## Entry format

Create one markdown file in the matching `contents/` folder:

```markdown
---
name: Product Name
link: https://example.com
---

Short description of the product.
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical product URL, without UTM, referral, or affiliate parameters. The description is the markdown body. State only facts you can verify from the vendor's product page or from a dated report you have actually read. The description is English.

`image` is optional. When present, it is an absolute `https` URL of the product's official preview, typically the page's Open Graph image when that image is a product preview. Do not use a logo, an app icon, a slogan card, an unofficial screenshot, an ad, or a price-promotion card. Do not invent a URL, and do not commit image binaries. If no official product preview is available, omit `image`. The small card icon is derived from `link` and is not a frontmatter field.

This list does not use `tags`. Do not add a tag vocabulary.

Do not hand-bump the `yaal` submodule from a contents change. The pin moves only when this list deliberately adopts a newer yaal commit.

## Other lists

[yaal](https://github.com/0xWelt/yaal) is the index of these lists:

- [Awesome-Agent-Ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem): Terminal products people open, the services agents call, the models that drive them, and the open standards they share. A tool that authors an image or video as code and then renders it belongs here, under Agent Services / Design.
- [Awesome-AI-Hardware](https://github.com/0xWelt/awesome-ai-hardware): Hardware products whose core selling point is AI or an AI agent.
- [Awesome-AIGC](https://github.com/0xWelt/awesome-aigc): Generative image and video models, and products whose core is model-generated images or video.
- [Awesome-Embodied-AI](https://github.com/0xWelt/awesome-embodied-ai): Published robot bodies and embodied models, plus key papers confirmed by the maintainer.
- [Awesome-LLM-RL](https://github.com/0xWelt/awesome-llm-rl): Open-source projects, tools, and learning resources for reinforcement learning with LLMs.

## Toolchain

This project consumes the [yaal](yaal/) submodule (Vite+ powered). Use
[Vite+](https://viteplus.dev) (`vp`) as the unified command entry point; ESLint,
Prettier, Husky, and lint-staged are no longer used.

## Build/Lint/Test Commands

**First run:** `cd yaal`

- `vp run build` - Build production bundle (auto-detects config and README)
- `vp run dev` - Development server (auto-detects config and README)
- `vp check` - Format, lint, and type-check in one pass (use `--fix` to auto-fix)
- `vp fmt` - Format only
- `vp lint` - Lint only
- `vp run parse-readme` - Parse README to generate tool data
- `vp install` - Install dependencies

## Code Style Guidelines

- **Imports**: TypeScript, no extensions, use `@/` alias for root
- **Formatting**: 2 spaces, single quotes, semicolons, trailing commas (Oxfmt)
- **Types**: Interfaces for props, strict TypeScript enabled
- **Naming**: PascalCase components, camelCase functions/variables
- **Error handling**: Try-catch with fallbacks, never throw in UI
- **Styling**: Tailwind CSS, custom classes in `globals.css`
- **Structure**: `/app` Next.js pages, `/components` React components
- **Config**: Use `lib/config.ts` for environment detection
- **Pre-commit**: `vp staged` runs automatically via `.vite-hooks/pre-commit`

## Single Test/Script Commands

- `cd yaal && vp node scripts/parse-readme.js` - Run single script
- `cd yaal && vp node scripts/generate-github-config.js` - Generate GitHub config
- Use `cd yaal && vp check` for quick quality validation
