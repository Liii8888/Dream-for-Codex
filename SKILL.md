---
name: dream
description: |
  Use when the user asks for /dream, $dream, dream 一下, 记忆整理, 记忆审计,
  memory consolidation, cleaning or deduplicating long-term memory, or improving
  the workspace memory system by consolidating recent candidates, checkpoints,
  and durable notes. Project name: Dream for Codex. Skill name: dream. UI name: Dream. This skill adapts
  Claude-style dream memory consolidation to the local Codex Markdown memory stack.
---

# Dream for Codex

Dream for Codex is a housekeeping workflow for memory consolidation. It is inspired by Claude-style dream memory consolidation, but adapted for Codex workspaces that keep transparent Markdown memory under `Memory/`. Do not claim it is the original Claude Code prompt.

Use this skill to turn recent memory candidates, checkpoints, project notes, and drift corrections into cleaner durable memory. `/log` and dream are complementary: `/log` records compact handoff notes, while dream organizes the draft buffer so records do not pile up. The goal is not to remember more; it is to keep memory high-signal, deduplicated, current, and easy to delete.

## Dream Depth Levels

Choose the depth before Phase 1. If the user invokes `/dream`, `$dream`, `dream 一下`, memory cleanup, or memory audit without naming a depth, use `Standard Dream`.

- `Quick Dream`: a light pass, roughly 3-5 minutes. Use when the user asks for quick, fast, lightweight, or current-inbox-only cleanup. Inspect the inbox, obvious open candidates, and only the Level 1 memory needed to avoid mistakes. Do not expand into project-local notes, records, archives, or session history unless a direct contradiction blocks safe cleanup.
- `Standard Dream`: the default pass, roughly 10-15 minutes. Use for ordinary dream requests. Start with the Quick scope, then inspect matching topic files, relevant project-local memory, and recent checkpoints or records directly related to open candidates. This is the normal maintenance depth.
- `Deep Dream`: a broad audit, roughly 30-60 minutes. Use when the user asks for full, deep, exhaustive, Claude Code-style dream, historical drift review, or conflict cleanup across old records. Inspect broader records, old checkpoints, project-local documents, session summaries, contradictions, and memory drift. Still do not read legacy Gemini private/profile/health/digital-twin note bodies unless the user explicitly asks.

The time ranges are effort estimates, not strict promises. Report the chosen depth in the final summary.

## Operating Rules

- Default to Chinese user-facing summaries unless the user asks otherwise.
- Follow the current workspace `AGENTS.md` first, then `Memory/INDEX.md`, `Memory/MEMORY_SOP.md`, latest relevant `Memory/DECISIONS.md`, `Memory/USER.md`, `Memory/VOICE.md`, `Memory/MEMORY.md`, topic files, then records/checkpoints as historical context.
- Treat `Memory/MEMORY_INBOX.md` as the only active draft buffer for candidates, recent overrides, checkpoints, and handoffs. A dream pass should organize this inbox: merge what is durable, discard what is stale, and archive or compact old resolved checkpoint detail when it is no longer active context.
- Do not read legacy Gemini private/profile/health/digital-twin note bodies unless the user explicitly asks. Directory-level or index-level checks are fine when needed.
- Do not store secrets, credentials, tokens, health, identity, financial, legal, private profile, or sensitive personal details.
- Use absolute dates with `UTC+08:00` for new memory timestamps. Rewrite relative dates such as `today`, `yesterday`, or `last week` only when the reference date is clear.
- Keep `Memory/INDEX.md` as navigation, not memory content. Keep `USER.md`, `VOICE.md`, and `MEMORY.md` short.
- Prefer project-local memory for project-specific status. Promote project details to global memory only when they affect cross-project behavior.
- Use high-confidence direct edits only for safe consolidation. For risky changes, produce a proposal and wait for user approval.
- Do not add a full new checkpoint to `MEMORY_INBOX.md` just because a dream pass ran. `/log` records checkpoints; dream consolidates existing drafts. Only write a new checkpoint if the user explicitly asks for `/log` or a checkpoint.
- Treat lifecycle thresholds, such as inbox line count, as audit reminders rather than permission gates. If the user explicitly asks for dream cleanup, consolidate the inbox even when it is below the threshold.

## Phase 1: Orient

Before changing memory, identify the requested depth and inspect the current structure:

1. Always read `Memory/INDEX.md` and `Memory/MEMORY_SOP.md` from the current workspace.
2. Always read `Memory/MEMORY_INBOX.md` for open auto candidates, recent overrides, and recent checkpoints.
3. Always read the relevant Level 1 files: `USER.md`, `VOICE.md`, `MEMORY.md`, and `DECISIONS.md`.
4. For `Standard Dream` and `Deep Dream`, read matching `Memory/Topics/*.md` files and relevant project-local `AGENTS.md`, `PROGRESS.md`, `README.md`, or `DECISIONS.md` when present.
5. For `Deep Dream`, extend orientation to relevant `Memory/Records/`, archived checkpoint detail, project-local historical notes, and targeted session-summary evidence. Keep searches specific; do not broad-read raw transcripts unless exact evidence is required and no safer summary exists.

Capture what memory currently says before deciding what to merge, prune, or leave alone.

## Phase 2: Gather Signal

Look for durable, non-sensitive signal according to the chosen depth, in this priority order:

1. Open auto candidates and active recent overrides in `MEMORY_INBOX.md`.
2. Recent `/log` checkpoints and handoff notes in `MEMORY_INBOX.md`.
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
- Keep explicit user preferences in `USER.md`.
- Keep confirmed communication calibration in `VOICE.md`.
- Keep cross-project facts, lessons, and workflow constraints in `MEMORY.md`.
- Keep dated rationale and architecture/tooling/memory-policy choices in `DECISIONS.md`.
- Keep topic-specific reusable guidance in `Memory/Topics/*.md`.
- Preserve enough source/date/confidence context for future audit when the basis is not obvious.

## Phase 4: Prune And Index

After consolidation:

- Shorten or remove stale pointers in `Memory/INDEX.md`.
- Keep index entries compact and navigational; move details to topic files or durable memory files.
- Resolve contradictions between core files and topic files according to the precedence order.
- Compact old resolved candidate or checkpoint detail when it obscures current open items; preserve a short audit trail and move historical detail into `Memory/Records/MEMORY_INBOX_ARCHIVE_YYYY-MM-DD.md` when useful.
- After archiving checkpoint detail, leave only a compact pointer in `MEMORY_INBOX.md` with the archived titles or date range.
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

When proposal-only items appear, provide a concise list with recommended actions and do not apply those edits until the user approves.

## Output Format

When finished, report:

- `模式`: Quick Dream, Standard Dream, or Deep Dream, plus the reason it was chosen.
- `已整理`: files or memory areas updated.
- `未改动`: areas inspected but already clean.
- `跳过/未展开`: heavier areas not inspected because they were outside the chosen depth or unsafe without approval.
- `需要确认`: risky or ambiguous changes left as proposals.
- `验证`: checks performed, such as frontmatter checks, duplicate searches, or path checks.

If nothing should change, say so directly and include the main reason.

## Deviation Notes

- This is a Codex adaptation of Claude-style dream consolidation, not a verbatim Claude Code prompt.
- It targets progressive-disclosure Markdown files under `Memory/` instead of Claude `CLAUDE.md` files or managed memory stores.
- It uses manual triggering and high-confidence direct edits plus proposal-only risky edits; it does not install hooks or run background automation.
- It preserves this workspace's transparent, file-backed, auditable, and deletion-friendly memory principles.
