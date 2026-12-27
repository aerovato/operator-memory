<p>
  <img src="docs/assets/banner.jpeg" alt="Operator Memory, the self-improving context engine for coding agents">
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README.zh-CN.md">简体中文</a>
</p>

---

#### Update on the future of Operator Memory

As I transition into a new professional role, my work will substantially overlap with the direction of Operator Memory. To maintain a clear separation between the two, I have made the decision to discontinue development of this project.

Operator Memory is still fully functional, and the existing source code remains publicly available under the BSD 3-Clause license. Anyone who wishes to continue development on Operator is welcome to fork it.

Aerovato Research is not stepping away from open source work. We are developing a self-improving personal assistant that can autonomously complete complex tasks and learn from every interaction, becoming increasingly capable over time.

Thank you to everyone who has used Operator Memory and contributed to its development. If you are interested in what we're building next, follow us on [GitHub](https://github.com/aerovato) or [Twitter](https://twitter.com/AerovatoAI).

---

### Operator Memory: The self-improving context engine for coding agents.

Operator Memory gives your agent a brain for documenting all their work. As the agent works, it automatically documents within this brain — specs, decisions, standards, research, lessons. Every new session starts knowing everything the last one learned.

#### Features

- **Complete Context Engine** — Documentation, memory, indexes, and skills within a single integrated system.
- **Automatic Documentation** — Specs, decisions, research, and more are automatically documented by the agent.
- **Transparent Memory** — Memory is stored as Markdown documents you can read, update, and delete.
- **Sharable Knowledge** — Track documents with Git and share knowledge with your team.
- **Zero Infrastructure** — No background agents, no embeddings, no vector database, no model configuration.

### Installation

Operator is managed via the Operator Helper, which also provides setup and agent instructions. Install the Helper with npm:

```sh
npm install --global @aerovato/operator-helper
```

Or Bun:

```sh
bun add --global --minimum-release-age 0 @aerovato/operator-helper@latest
```

Then install the Operator adapter for your harness. Click each link for harness-specific information.

| Harness | Status | Install |
| --- | --- | --- |
| [Claude Code (CLI + Desktop)](docs/harnesses/claude-code.md) | 🟢 Fully Supported | `operator-helper install claude-code` |
| [Codex (CLI + Desktop)](docs/harnesses/codex.md) | 🟢 Fully Supported | `operator-helper install codex` |
| [OpenCode](docs/harnesses/opencode-v2.md) | 🟢 Fully Supported (V2) | `operator-helper install opencode` |
| [OpenCode V1 (legacy)](docs/harnesses/opencode.md) | 🟡 Supported, Legacy | `operator-helper install opencode-v1` |
| [Pi](docs/harnesses/pi.md) | 🟢 Fully Supported | `operator-helper install pi` |
| [DeepSeek Harness](docs/harnesses/deepseek.md) | 🟢 Fully Supported | `operator-helper install deepseek` |
| [Kiro](docs/harnesses/kiro.md) | 🟡 Supported | `operator-helper install kiro` |

Setup is a conversation with your agent. Run each command in a new conversation.

1. First time only: `/operator:user-init` — set up your global user partition.
2. In each new project: `/operator:project-init` — scaffold Operator, migrate existing documents, and index the repo.
3. Start a new conversation and do normal work.

When starting cold on an existing project, expect a sparse brain at first; ask the agent to write the first specifications for the modules you work on. Once those documents exist, later sessions maintain them as part of ordinary work.

<p align="center"><big><strong>New to Operator? Read the <a href="docs/getting-started.md">Getting Started guide</a>.</strong></big></p>

### How Operator Works

Agents excel in a single session but forget everything the moment it ends. Future sessions waste tokens re-gathering an incomplete context: re-exploring the codebase, re-learning the architecture, re-teaching decisions and corrections.

Operator gives the agent a durable workspace of Markdown, kept in three places:

- `.operator/` — private project knowledge, stays on your machine
- `.operator-shared/` — project knowledge published with the repository
- `~/.operator/user/` — your personal rules and knowledge, used across projects

Every session runs the same loop:

1. **Consult** — the agent starts from your Brain: instructions, codebase index, specs, guides.
2. **Build** — the agent does normal development work, informed by that knowledge.
3. **Update** — the agent records what changed: new specs, decisions, standards, lessons.

When project truth changes, the agent updates the canonical file instead of adding a RAG database record. For more details, see [Architecture](docs/architecture.md).

<p>
  <img src="docs/assets/change-the-loop.png" alt="The memory-aware agentic loop: consult the brain, build, update the brain">
</p>

### Everyday Workflow

1. Give the agent normal development work.
2. The agent automatically consults existing knowledge: index for navigating code, specs for module contracts, guides for third-party integration details.
3. The agent automatically updates existing knowledge: When project truth changes, the relevant documents are automatically updated.
4. The next session continues from the updated knowledge.

Sometimes agents hesitate to create, consolidate, or split documents. In that case, steer the agent towards making larger architectural decisions:

- "Write a spec for this feature before implementing it."
- "Record this research so we do not repeat the investigation."
- "These two documents overlap. Consolidate them."
- "This document is too large. Split it."
- "Promote this spec to Shared so the team receives it."

### Roadmap

**Operator Memory is under active development.** More features are on the way. Each will come with an explicit on/off switch in case you prefer the vanilla Operator experience.

#### Brain Improvements

- **Observation Engine** — Learn durable user observations over time, kept separate from explicit User Instructions.
- **Reliable Brain Updates** — Keep specs and other Brain documents current during long conversations, instead of relying only on the agent to remember.

#### Context Management

- **Cache-Aware Preamble Rendering** — Automatically refresh preamble when cache expires.
- **Context Management** — Custom strategies for compaction, pruning, and context management.
- **Lossless Context Compression** — Losslessly extend context via lossless context compression.

### VS Other Memory Plugins

Snippet capture, RAG retrieval, and context compression all fail the same way.

- [Read the comparison.](docs/comparison.md)
- [Read the blog post.](https://liao.gg/blog/agents-dont-need-memory)
- [Looking for benchmarks?](https://github.com/aerovato/operator-memory/issues/48#issuecomment-5979061413)

### Learn More

- [Getting Started](docs/getting-started.md) - onboarding and usage guide: how Operator works, setup, daily use, directing the agent, and reviewing the Brain. Includes the command reference.
- [Architecture](docs/architecture.md) - how partitions, catalogs, indexes, and deterministic context loading work.
- [Harness docs](docs/harnesses/) - per-harness installation, verification, commands, updates, and troubleshooting.
- [Troubleshooting](docs/troubleshooting.md) - validation, repair, and update recovery.

### License

BSD 3-Clause. See [`LICENSE`](LICENSE).
