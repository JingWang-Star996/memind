# Memind — Memory That Understands

> An AI memory system built for OpenClaw. Unlike passive storage systems, Memind doesn't just remember — it understands, digests, and acts.

[中文](README.zh.md) · English

⚠️ **Status: Under active development.**

---

## Why Memind?

MemPalace won the benchmark. Memind wins the experience.

|  | MemPalace | Memind |
|---|---|---|
| **Integration** | MCP protocol (needs adapter) | Native OpenClaw tools |
| **Language** | English-first | Deep Chinese optimization |
| **Workflow** | Passive storage | Active memory → execution |
| **Quality loop** | None | Diting quality monitoring |
| **Auto-digest** | No | Yes (with human confirmation) |

## Features

- **Smart digestion** — Old memories are summarized, not deleted. Suggestions first, human confirms.
- **Memory palace architecture** — Organized as Wing → Room → Closet → Drawer, inspired by the method of loci.
- **Layered memory (L0–L3)** — Token-efficient loading. Only pull in what you need.
- **Soft delete + 30-day recycle bin** — Nothing is gone forever without intention.
- **Quality monitoring** — Built-in Diting integration tracks memory quality over time.
- **Zero new dependencies** — Pure Markdown + OpenClaw built-in tools. Nothing to install.

## Quick Start

Memind runs entirely inside your OpenClaw workspace. No servers, no databases.

```bash
# 1. Clone
git clone https://github.com/JingWang-Star996/memind.git
cd memind

# 2. Review the structure
ls -la

# 3. Follow setup instructions (coming soon)
```

See the [docs/](docs/) folder for detailed guides.

## Recommended Stack

Memind is designed to work alongside other OpenClaw memory components:

| Component | Role |
|---|---|
| **Memind** | Core memory system (this project) |
| **Dream** | Short-term → long-term memory consolidation |
| **Lao** | Memory retrieval and search |

Together they form a complete memory pipeline.

## License

MIT. See [LICENSE](LICENSE) for details.
