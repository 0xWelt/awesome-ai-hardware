<a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" align="right"></a>

# Awesome AI Hardware

Hardware products whose core selling point is AI or an AI agent.

[![Website](https://img.shields.io/website?url=https%3A%2F%2F0xwelt.github.io%2Fawesome-ai-hardware%2F&label=Live%20Site)](https://0xwelt.github.io/awesome-ai-hardware/)
[![GitHub stars](https://img.shields.io/github/stars/0xWelt/awesome-ai-hardware?style=social)](https://github.com/0xWelt/awesome-ai-hardware)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/awesome-ai-hardware?style=social)](https://github.com/0xWelt/awesome-ai-hardware/fork)

<br clear="right">

> **Content structure**: entries are organized in the [`contents/`](contents/) directory — one markdown file per entry, grouped by form factor, with `_meta.md` files describing each folder. The live website is generated from these files by `yaal/scripts/parse-readme.js`.

Phones, glasses, wearables, and robots whose core selling point is AI or an AI agent. Chips, NPUs, accelerators, dev boards, edge-compute boxes, and software-only products stay out. Software belongs in [Awesome Agent Ecosystem](https://github.com/0xWelt/awesome-agent-ecosystem).

## Contents

- [Architecture](#architecture)
- [Categories](#categories)
- [Adding an entry](#adding-an-entry)

## Architecture

The list is devices a person buys, grouped by form factor. AI Phones are phones sold around an on-device agent. AI Glasses are glasses sold as the agent interface. AI Wearables are worn devices — pins, pendants, voice recorders, and earbuds — whose core selling point is an AI assistant. Robots are desktop companion robots and humanoid robots sold as products. A mainstream device that only added an assistant feature is not an entry. Each product is one file.

```mermaid
flowchart TB
    Person["👤 Person"]

    subgraph phones["📱 AI Phones"]
        direction LR
        PH["Agent phones"]
    end

    subgraph glasses["👓 AI Glasses"]
        direction LR
        GL["AI glasses"]
    end

    subgraph wearables["⌚ AI Wearables"]
        direction LR
        W1["Pins and pendants"]
        W2["Recorders"]
        W3["Earbuds"]
    end

    subgraph robots["🤖 Robots"]
        direction LR
        R1["Desktop companions"]
        R2["Humanoids"]
    end

    Person --> phones
    Person --> glasses
    Person --> wearables
    Person --> robots
```

## Categories

<!--lint disable table-pipe-alignment-->

| Category | Description | Location |
| --- | --- | --- |
| AI Phones | Phones sold as AI or agent products, where the agent is the core of the device rather than an assistant added to an ordinary phone. | [contents/ai-phones/](contents/ai-phones/) |
| AI Glasses | Glasses sold as AI products, where the glasses themselves are the agent interface. | [contents/ai-glasses/](contents/ai-glasses/) |
| AI Wearables | Pins, pendants, voice recorders, earbuds, and similar worn devices whose core selling point is an AI assistant. | [contents/ai-wearables/](contents/ai-wearables/) |
| Robots | Desktop companion robots and humanoid robots sold as products whose core selling point is an AI agent. | [contents/robots/](contents/robots/) |

<!--lint enable table-pipe-alignment-->

## Adding an entry

Agents add entries. Category boundaries are in [AGENTS.md](AGENTS.md).

Create a markdown file in the matching `contents/` folder:

```markdown
---
name: Product Name
link: https://example.com
---

Short description of the product.
```

Required frontmatter is `name` and `link`. Leave out a `command` field. Use the canonical product URL, without UTM, referral, or affiliate parameters. An optional `image` must be an absolute `https` URL of the product's official preview, not a logo or slogan card. Do not invent one. The description states only verified facts.

Put an agent phone in AI Phones. Put AI glasses in AI Glasses. Put a pin, pendant, voice recorder, earbuds, or similar worn device in AI Wearables. Put a desktop companion robot or a humanoid sold as a product in Robots. The same product must not appear as two files.

The entry is picked up when the website builds. Prefer adding a separate file over editing an existing one — it keeps PRs small and conflict-free.

## Contributing

Submissions are made by agents. See [contributing.md](contributing.md).

## Footnotes

### Repository activity

![Repository activity](https://repobeats.axiom.co/api/embed/0xWelt/awesome-ai-hardware.svg 'Repository activity')

### Contributors

<a href="https://github.com/0xWelt/awesome-ai-hardware/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=0xWelt/awesome-ai-hardware" alt="Contributors">
</a>

### Star history

[![Star history](https://api.star-history.com/svg?repos=0xWelt/awesome-ai-hardware&type=Date)](https://star-history.com/#0xWelt/awesome-ai-hardware&Date)
