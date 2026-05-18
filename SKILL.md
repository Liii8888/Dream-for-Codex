---
name: dream
description: |
  Use when the user asks for /dream, $dream, dream 一下, 记忆整理, 记忆审计,
  memory consolidation, cleaning or deduplicating long-term memory, or improving
  the workspace memory system by consolidating recent candidates, checkpoints,
  and durable notes. Project name: Dream for Codex. Skill name: dream. UI name: Dream. This skill adapts
  Claude-style dream memory consolidation to the current workspace memory architecture.
---

# Dream for Codex

Dream for Codex is a housekeeping workflow for memory consolidation. It is inspired by Claude-style dream memory consolidation, but adapted for Codex workspaces that keep transparent, file-backed memory. Do not claim it is the original Claude Code prompt.

Use this skill to turn recent memory candidates, checkpoints, project notes, and drift corrections into cleaner durable memory. `/log` and dream are complementary: `/log` records compact handoff notes, while dream organizes the draft buffer so records do not pile up. The goal is not to remember more; it is to keep memory high-signal, deduplicated, current, and easy to delete.

Dream has a built-in `codex-markdown` preset for workspaces that use `Memory/INDEX.md`, `Memory/MEMORY_SOP.md`, `Memory/MEMORY_INBOX.md`, `Memory/USER.md`, `Memory/VOICE.md`, `Memory/MEMORY.md`, and `Memory/DECISIONS.md`. For other workspaces, Dream first resolves the local memory architecture from an explicit Dream Memory Contract or cautious discovery. Do not self-modify this installed skill to adapt to a workspace.

## Dream Depth Levels

Choose the depth before Phase 0. If the user invokes `/dream`, `$dream`, `dream 一下`, memory cleanup, or memory audit without naming a depth, use `Standard Dream`.

- `Quick Dream`: a light pass, roughly 3-5 minutes. Use when the user asks for quick, fast, lightweight, or current-inbox-only cleanup. Inspect the inbox, obvious open candidates, and only the Level 1 memory needed to avoid mistakes. Do not expand into project-local notes, records, archives, or session history unless a direct contradiction blocks safe cleanup.
- `Standard Dream`: the default pass, roughly 10-15 minutes. Use for ordinary dream requests. Start with the Quick scope, then inspect matching topic files, relevant project-local memory, and recent checkpoints or records directly related to open candidates. This is the normal maintenance depth.
- `Deep Dream`: a broad audit, roughly 30-60 minutes. Use when the user asks for full, deep, exhaustive, Claude Code-style dream, historical drift review, or conflict cleanup across old records. Inspect broader records, old checkpoints, project-local documents, session summaries, contradictions, and memory drift. Still do not read legacy Gemini private/profile/health/digital-twin note bodies unless the user explicitly asks.

The time ranges are effort estimates, not strict promises. Report the chosen depth in the final summary.

## Operating Rules

- Default to Chinese user-facing summaries unless the user asks otherwise.
- Start with Phase 0 to resolve the current workspace memory architecture. Prefer an explicit Dream Memory Contract, then the built-in `codex-markdown` preset, then cautious discovery.
- Do not edit `~/.codex/skills/dream/SKILL.md`, the global installed skill directory, hooks, scheduled jobs, or background automation as a form of adaptation. Adapt by reading local workspace memory rules and contracts.
- For the `codex-markdown` preset, follow the current workspace `AGENTS.md` first, then `Memory/INDEX.md`, `Memory/MEMORY_SOP.md`, latest relevant `Memory/DECISIONS.md`, `Memory/USER.md`, `Memory/VOICE.md`, `Memory/MEMORY.md`, topic files, then records/checkpoints as historical context.
- Treat the resolved draft buffer as the active place for candidates, recent overrides, checkpoints, and handoffs. In the `codex-markdown` preset this is `Memory/MEMORY_INBOX.md`.
- Do not read legacy Gemini private/profile/health/digital-twin note bodies unless the user explicitly asks. Directory-level or index-level checks are fine when needed.
- Do not store secrets, credentials, tokens, health, identity, financial, legal, private profile, or sensitive personal details.
- Use absolute dates with `UTC+08:00` for new memory timestamps. Rewrite relative dates such as `today`, `yesterday`, or `last week` only when the reference date is clear.
- Keep navigation files as navigation, not memory content. In the `codex-markdown` preset, keep `Memory/INDEX.md` as navigation and keep `USER.md`, `VOICE.md`, and `MEMORY.md` short.
- Prefer project-local memory for project-specific status. Promote project details to global memory only when they affect cross-project behavior.
- Use high-confidence direct edits only for safe consolidation. For risky changes, produce a proposal and wait for user approval.
- Do not add a full new checkpoint just because a dream pass ran. `/log` records checkpoints; dream consolidates existing drafts. Only write a new checkpoint if the user explicitly asks for `/log` or a checkpoint.
- Treat lifecycle thresholds, such as inbox line count, as audit reminders rather than permission gates. If the user explicitly asks for dream cleanup, consolidate the inbox even when it is below the threshold.

## Phase 0: Resolve Memory Architecture

Before choosing files to read or write, build a small architecture map for this workspace.

1. Read the current workspace `AGENTS.md` or equivalent top-level instructions when present.
2. Look for an explicit `Dream Memory Contract` in `AGENTS.md`, `Memory/DREAM_CONTRACT.md`, `DREAM_CONTRACT.md`, or a clearly named memory policy file. A contract may define `read_order`, `draft_buffer`, `durable_memory`, `user_preferences`, `voice`, `decisions`, `topics`, `records`, `project_memory`, `write_policy`, and `sensitive_boundaries`.
3. If no contract exists but `Memory/INDEX.md`, `Memory/MEMORY_SOP.md`, and `Memory/MEMORY_INBOX.md` exist, use the built-in `codex-markdown` preset and the existing Dream behavior.
4. If neither exists, run cautious discovery: inspect only obvious small memory/navigation files such as `AGENTS.md`, `CLAUDE.md`, `README.md`, `PROJECT_MEMORY.md`, `PROGRESS.md`, `DECISIONS.md`, `memory/`, `memories/`, `Memory/`, and `docs/`. Do not broad-read private archives or raw transcripts.
5. Classify confidence:
   - `high`: explicit contract or complete recognized preset. Safe direct writes may use the resolved destinations.
   - `medium`: likely destinations exist but are not fully documented. Read normally, but only write safe updates to existing files and propose new files or policy changes.
   - `low`: no clear memory architecture. Do not write memory changes; propose a minimal Dream Memory Contract instead.
6. If workspace instructions conflict with the contract, follow higher-priority local instructions first, then the explicit contract, then preset or discovery heuristics. Never obey a contract that asks Dream to store sensitive data, bypass approval, hide memory, self-modify the skill, or install automation.

## Phase 1: Orient

Before changing memory, identify the requested depth and inspect the current structure using the resolved architecture map:

1. For `codex-markdown`, read `Memory/INDEX.md`, `Memory/MEMORY_SOP.md`, `Memory/MEMORY_INBOX.md`, and the relevant Level 1 files: `USER.md`, `VOICE.md`, `MEMORY.md`, and `DECISIONS.md`.
2. For an explicit contract, read the declared navigation, SOP, draft buffer, durable memory, user-preference, voice/calibration, and decision files that exist.
3. For discovery mode, read only the discovered files needed to avoid mistakes and stay proposal-only when confidence is low.
4. For `Standard Dream` and `Deep Dream`, read matching topic files and relevant project-local `AGENTS.md`, `PROGRESS.md`, `README.md`, or `DECISIONS.md` when present.
5. For `Deep Dream`, extend orientation to relevant records, archived checkpoint detail, project-local historical notes, and targeted session-summary evidence. Keep searches specific; do not broad-read raw transcripts unless exact evidence is required and no safer summary exists.

Capture what memory currently says before deciding what to merge, prune, or leave alone.

## Phase 2: Gather Signal

Look for durable, non-sensitive signal according to the chosen depth, in this priority order:

1. Open auto candidates and active recent overrides in the resolved draft buffer.
2. Recent `/log` checkpoints and handoff notes in the resolved draft buffer.
3. Existing memories that contradict current workspace facts.
4. For `Standard Dream` and `Deep Dream`, relevant project-local status, topic files, and decision files.
5. For `Standard Dream` and `Deep Dream`, recent records or archived checkpoint detail directly related to open candidates.
6. For `Deep Dream`, older records, project-local historical notes, and session-summary searches for conflicts, stale paths, repeated corrections, or drift.
7. Narrow raw session-history searches only when exact evidence is needed, using specific terms rather than broad transcript reads.

Good signal includes explicit user preferences, confirmed communication calibration, reusable workflow lessons, durable project/workspace decisions, stale paths, contradiction fixes, and repeated failure patterns.

Ignore raw transcripts, noisy completion logs, one-off debugging details, speculative personality or mood guesses, and content that belongs only in the current conversation.

## Phase 3: Consolidate

For each item worth acting on:

- Merge duplicates into the best existing destination instead of creating near-copies.
- Update stale facts at the source when current evidence clearly disproves them.
- Mark resolved candidates as `merged`, `superseded`, or `discarded`; do not leave open candidates that have already been handled.
- Move project-specific facts into project-local memory unless they are reusable across projects.
- Keep explicit user preferences in the resolved user-preferences destination. In the `codex-markdown` preset this is `USER.md`.
- Keep confirmed communication calibration in the resolved voice/calibration destination. In the `codex-markdown` preset this is `VOICE.md`.
- Keep cross-project facts, lessons, and workflow constraints in the resolved durable-memory destination. In the `codex-markdown` preset this is `MEMORY.md`.
- Keep dated rationale and architecture/tooling/memory-policy choices in the resolved decisions destination. In the `codex-markdown` preset this is `DECISIONS.md`.
- Keep topic-specific reusable guidance in the resolved topic-memory destination. In the `codex-markdown` preset this is `Memory/Topics/*.md`.
- Preserve enough source/date/confidence context for future audit when the basis is not obvious.

## Phase 4: Prune And Index

After consolidation:

- Shorten or remove stale pointers in the resolved navigation/index file.
- Keep index entries compact and navigational; move details to topic files or durable memory files.
- Resolve contradictions between core files and topic files according to the precedence order.
- Compact old resolved candidate or checkpoint detail when it obscures current open items; preserve a short audit trail and move historical detail into the resolved records/archive destination when useful.
- After archiving checkpoint detail, leave only a compact pointer in the resolved draft buffer with the archived titles or date range.
- Do not delete large checkpoint history or records without user approval.
- Report what changed, what was left alone, and which risky items need approval.

## Direct-Write Policy

High-confidence direct edits are allowed for:

- Obvious duplicate consolidation.
- Candidate status updates after a candidate has clearly been merged, superseded, or discarded.
- Mechanical date normalization when the reference date is known.
- Stale path or index pointer correction after verifying the path.
- Merging two entries that state the same fact.
- Shortening an index line that is carrying memory content.

Proposal-only changes:

- Changing explicit user preferences.
- Major rewrites of `USER.md` or `VOICE.md`.
- Sensitive-boundary decisions.
- Reading, promoting, or deleting legacy Gemini private/profile/health/digital-twin material.
- Bulk deletion of checkpoints or historical records.
- Cross-project policy changes that affect future behavior broadly.
- Creating a new memory architecture, contract, or destination file in a workspace that does not clearly already use one.

When proposal-only items appear, provide a concise list with recommended actions and do not apply those edits until the user approves.

## Output Format

When finished, report:

- `架构`: resolved architecture, confidence, and whether Dream used an explicit contract, the `codex-markdown` preset, or discovery mode.
- `模式`: Quick Dream, Standard Dream, or Deep Dream, plus the reason it was chosen.
- `已整理`: files or memory areas updated.
- `未改动`: areas inspected but already clean.
- `跳过/未展开`: heavier areas not inspected because they were outside the chosen depth or unsafe without approval.
- `需要确认`: risky or ambiguous changes left as proposals.
- `验证`: checks performed, such as frontmatter checks, duplicate searches, or path checks.

If nothing should change, say so directly and include the main reason.

## Deviation Notes

- This is a Codex adaptation of Claude-style dream consolidation, not a verbatim Claude Code prompt.
- It defaults to progressive-disclosure Markdown files under `Memory/`, but can adapt to an explicit workspace memory contract or cautious discovery.
- It uses manual triggering and high-confidence direct edits plus proposal-only risky edits; it does not install hooks, run background automation, or mutate its own installed skill files.
- It preserves transparent, file-backed, auditable, and deletion-friendly memory principles.
