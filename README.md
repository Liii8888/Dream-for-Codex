<div align="center">

# Dream for Codex

**面向 Codex 工作区的透明文件化记忆整理技能。**

**Transparent, file-backed memory consolidation for Codex workspaces.**

[![License: MIT](https://img.shields.io/badge/License-MIT-c9a227.svg)](LICENSE)
[![Skill name](https://img.shields.io/badge/skill-dream-2f6f73.svg)](SKILL.md)

[概览](#概览--overview) · [能力](#核心能力--core-capabilities) · [安装](#安装--install) · [使用](#使用--usage) · [安全边界](#安全边界--safety-boundaries)

</div>

---

## 概览 / Overview

Dream for Codex 是一个 Codex Skill，用来整理和压缩本地文件中的长期记忆。它的目标不是偷偷记录更多东西，而是把已经存在的候选记忆、检查点、近期修正和项目状态整理成可审计、可删除、可延续的 Markdown 记忆。

Dream for Codex is a Codex Skill for consolidating long-term memory stored in local files. Its goal is not to capture more information silently, but to organize existing candidates, checkpoints, recent corrections, and project state into auditable Markdown memory that can be reviewed, edited, or removed.

项目名是 **Dream for Codex**，安装后的技能名是 `dream`，Codex UI 中的显示名是 **Dream**。这个命名拆分是刻意保留的：项目仓库面向人类维护，技能名面向运行时调用，UI 名称面向使用入口。

The project name is **Dream for Codex**, the installed skill name is `dream`, and the Codex UI display name is **Dream**. The split is intentional: the repository is for maintainers, the skill name is for runtime invocation, and the UI name is for the user-facing entry point.

Dream 借鉴了 Claude 风格的 dream memory consolidation，但不会逐字复制 Claude Code prompt，不会安装 hooks，也不会启动后台自动化。它优先遵守当前工作区的本地记忆规则。

Dream adapts the useful shape of Claude-style dream memory consolidation, but it does not copy the Claude Code prompt verbatim, install hooks, or start background automation. It resolves and follows the current workspace's local memory rules first.

## 核心能力 / Core Capabilities

| 能力 / Capability | 中文说明 | English |
| --- | --- | --- |
| 渐进读取 / Progressive reading | 先读工作区入口和记忆索引，再按任务加载相关文件，避免一次性吞下整个历史。 | Reads workspace entry points and memory indexes first, then loads only the files relevant to the task. |
| 架构识别 / Architecture resolution | 优先使用工作区声明的 Dream Memory Contract；没有合同时再使用内置的 `codex-markdown` 预设或谨慎发现模式。 | Prefers an explicit Dream Memory Contract; falls back to the built-in `codex-markdown` preset or cautious discovery when no contract exists. |
| 三档整理 / Three depths | `Quick Dream` 做轻量收纳，`Standard Dream` 是默认整理，`Deep Dream` 用于历史漂移和冲突审计。 | `Quick Dream` handles light cleanup, `Standard Dream` is the default pass, and `Deep Dream` audits history, drift, and conflicts. |
| 候选合并 / Candidate consolidation | 整理 auto candidates、recent overrides、`/log` 检查点和项目局部状态，优先合并重复内容。 | Consolidates auto candidates, recent overrides, `/log` checkpoints, and project-local status while deduplicating repeated notes. |
| 风险分层 / Risk-aware writes | 高置信清理可以直接写入；涉及偏好、敏感边界、旧私密资料或批量删除时保留为提案。 | Allows safe direct cleanup, but leaves preference changes, sensitive boundaries, legacy private material, and bulk deletions as proposals. |

## 安装 / Install

把仓库克隆到本地后，将技能文件安装到 Codex skills 目录：

Clone the repository, then install the skill files into your Codex skills directory:

```bash
git clone https://github.com/Liii8888/Dream-for-Codex.git
cd Dream-for-Codex
mkdir -p ~/.codex/skills/dream
cp SKILL.md ~/.codex/skills/dream/SKILL.md
cp -R agents ~/.codex/skills/dream/agents
```

如果技能列表没有立即刷新，重启 Codex 或开启一个新会话。

If the skill list does not refresh immediately, restart Codex or start a new session.

## 推荐记忆结构 / Recommended Memory Layout

Dream 最适合透明的 Markdown 记忆栈：入口文件负责导航，草稿文件承接候选，长期文件只保留稳定结论。

Dream works best with a transparent Markdown memory stack: entry files provide navigation, draft files collect candidates, and durable files keep only stable conclusions.

```text
Memory/
├── INDEX.md
├── MEMORY_SOP.md
├── MEMORY_INBOX.md
├── USER.md
├── VOICE.md
├── MEMORY.md
├── DECISIONS.md
├── Topics/
└── Records/
```

项目局部状态可以放在项目自己的 `AGENTS.md`、`README.md`、`PROGRESS.md` 或 `DECISIONS.md` 中。Dream 会尽量把项目事实留在项目内，而不是无差别提升到全局记忆。

Project-specific status can stay in project-local files such as `AGENTS.md`, `README.md`, `PROGRESS.md`, or `DECISIONS.md`. Dream tries to keep project facts local instead of promoting everything into global memory.

## 自定义架构 / Custom Memory Architecture

Dream 不要求所有工作区都使用推荐结构。如果你已经有自己的记忆系统，可以在 `AGENTS.md`、`Memory/DREAM_CONTRACT.md` 或 `DREAM_CONTRACT.md` 中声明一个小型合约。

Dream does not require every workspace to use the recommended layout. If your workspace already has its own memory system, declare a small contract in `AGENTS.md`, `Memory/DREAM_CONTRACT.md`, or `DREAM_CONTRACT.md`.

```md
## Dream Memory Contract

- architecture: my-markdown-memory
- read_order: AGENTS.md -> docs/memory-policy.md -> notes/inbox.md -> notes/memory.md
- draft_buffer: notes/inbox.md
- durable_memory: notes/memory.md
- user_preferences: notes/user.md
- voice: notes/voice.md
- decisions: notes/decisions.md
- topics: notes/topics/
- records: notes/archive/
- project_memory: PROGRESS.md, DECISIONS.md
- write_policy: safe-direct-write, risky-proposal-only
- sensitive_boundaries: do not read private/, secrets/, raw transcripts, or personal profile notes without explicit approval
```

有合约时，Dream 按合约路径执行；没有合约但存在推荐 `Memory/` 布局时，Dream 使用内置 `codex-markdown` 预设；两者都不清楚时，Dream 会进入谨慎发现模式，先提出适配方案，再避免擅自重写记忆架构。

When a contract exists, Dream follows the declared paths. When no contract exists but the recommended `Memory/` layout is present, Dream uses the built-in `codex-markdown` preset. When neither is clear, Dream enters cautious discovery mode, proposes an adapter, and avoids rewriting memory architecture without approval.

## 使用 / Usage

在 Codex 中自然调用即可：

Invoke it naturally in Codex:

```text
$dream
/dream
dream 一下
run a Standard Dream
run a Deep Dream for historical memory drift
```

默认规则：

Default behavior:

| 请求 / Request | 行为 / Behavior |
| --- | --- |
| `/dream`、`$dream`、`dream 一下` | 使用 `Standard Dream` 做常规整理。 / Runs a `Standard Dream` consolidation pass. |
| `Quick Dream` | 只做快速 inbox 清理。 / Performs quick inbox cleanup only. |
| `Deep Dream` | 审计历史记录、检查点、项目笔记和记忆漂移。 / Audits records, checkpoints, project notes, and memory drift. |
| `/log` | 只记录紧凑检查点，不触发 Dream 整理。 / Writes a compact checkpoint without running Dream consolidation. |

## 安全边界 / Safety Boundaries

- 不安装后台 hooks、定时任务或隐藏日志。
- 不为了适配某个工作区而自改 `~/.codex/skills/dream` 中的全局技能文件。
- 不写入 secrets、credentials、health、identity、financial、legal 或私密 profile 信息。
- 不读取或提升旧的私密、健康、profile、digital-twin 资料，除非用户明确要求。
- 高置信清理可以直接执行；涉及敏感边界、偏好变更或批量删除时只给出提案。

- No background hooks, scheduled jobs, or hidden journaling.
- No self-modification of the global installed skill files in `~/.codex/skills/dream` for workspace adaptation.
- No secrets, credentials, health, identity, financial, legal, or private profile data.
- No reading or promotion of legacy private, health, profile, or digital-twin material unless the user explicitly asks.
- Safe cleanup can be written directly; sensitive boundaries, preference changes, and bulk deletion stay as proposals.

## 仓库结构 / Repository Layout

```text
.
├── .gitignore
├── LICENSE
├── SKILL.md
├── agents/
│   └── openai.yaml
├── AGENTS.md
├── CONTRIBUTING.md
└── README.md
```

## 贡献与许可 / Contributing And License

贡献前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。这个项目使用 MIT License。

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing. This project is released under the MIT License.
