# Dream for Codex

**bring dream to your codex**

**让你的codex做梦**

Dream for Codex is a Codex skill for transparent, file-backed memory consolidation. The project name is Dream for Codex; the installed skill name is `dream`, and the UI name is `Dream`.

It adapts the useful shape of Claude-style dream memory consolidation into a Codex workspace that keeps memory in local files. It does not copy the original Claude Code prompt verbatim, does not install hooks, and does not run background automation.

## What It Does / 它做什么

- Reads a workspace memory stack progressively.
- Resolves the current workspace memory architecture before editing: explicit contract first, built-in `codex-markdown` preset second, cautious discovery third.
- Supports three explicit depths: `Quick Dream` for lightweight inbox cleanup, `Standard Dream` as the default for plain `/dream` requests, and `Deep Dream` for full historical drift or conflict audits.
- Consolidates open candidates, recent overrides, checkpoints, and stale memory.
- Keeps `/log` and dream separate: `/log` records compact checkpoints, while dream organizes the inbox so records do not accumulate.
- Treats the resolved inbox/draft file as a draft buffer. In the recommended layout this is `MEMORY_INBOX.md`; dream cleanup can run below line-count thresholds, archive old checkpoint detail, and avoid creating a new checkpoint unless `/log` is explicitly requested.
- Deduplicates, corrects drift, and keeps project-specific facts in project-local notes.
- Allows high-confidence direct edits for safe cleanup.
- Leaves risky preference, sensitive-boundary, legacy-private, and bulk-deletion changes as proposals.

## Install / 安装

Install the skill into your Codex skills directory:

```text
~/.codex/skills/dream
```

Minimal install:

```bash
git clone https://github.com/Liii8888/Dream-for-Codex.git
cd Dream-for-Codex
mkdir -p ~/.codex/skills/dream
cp SKILL.md ~/.codex/skills/dream/SKILL.md
cp -R agents ~/.codex/skills/dream/agents
```

Restart Codex or start a new session if the skill list does not refresh immediately.

## Recommended Memory Layout / 推荐记忆结构

Dream works best when the workspace uses a transparent Markdown memory stack:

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

Project-specific status can stay in project-local files such as `AGENTS.md`, `README.md`, `PROGRESS.md`, or `DECISIONS.md`.

## Custom Memory Architecture / 自定义记忆结构

Dream does not need every workspace to use the recommended layout. If your workspace already has a different memory system, add a small contract in `AGENTS.md`, `Memory/DREAM_CONTRACT.md`, or `DREAM_CONTRACT.md`.

Example:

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

When a contract is present, Dream follows the declared paths. When no contract is present but the recommended `Memory/` layout exists, Dream uses the built-in `codex-markdown` preset. When neither is clear, Dream enters cautious discovery mode: it reads obvious memory/navigation files, proposes an adapter, and avoids creating or rewriting memory architecture without approval.

Dream should adapt to the current workspace by reading local rules and contracts. It should not mutate the global installed skill files in `~/.codex/skills/dream` as a form of adaptation.

## Usage / 使用

Use one of these prompts in Codex:

```text
$dream
/dream
dream 一下
run a Standard Dream
run a Deep Dream for historical memory drift
```

Default behavior:

- Plain `/dream`, `$dream`, `dream 一下`, memory cleanup, or memory audit uses `Standard Dream`.
- Ask for `Quick Dream` when you only want a fast inbox cleanup.
- Ask for `Deep Dream` when you want a broad audit across records, checkpoints, project notes, and drift.

## Safety Boundaries / 安全边界

- No background hooks, scheduled jobs, or hidden journaling.
- No self-modifying installed skill files for workspace adaptation.
- No secrets, credentials, health, identity, financial, legal, or private profile data.
- Legacy private/profile/health/digital-twin material is not read or promoted unless the user explicitly asks.
- High-confidence cleanup can be written directly; risky memory policy or sensitive-boundary changes stay as proposals.

## Repository Layout / 仓库结构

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

## License / 许可证

MIT.
