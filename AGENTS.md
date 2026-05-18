# Dream for Codex Project Notes

## Role

- This folder is the canonical source project for the local Codex skill `dream`.
- The installed runtime copy should live at `~/.codex/skills/dream`.
- Keep the source project and installed copy distinct: edit source first, then copy or sync the runtime copy.

## Skill Boundaries

- Dream for Codex is a memory consolidation workflow, not a background journaling system.
- It is inspired by Claude-style dream memory consolidation but is not a verbatim Claude Code prompt.
- Do not add hooks, auto-start scripts, or scheduled background automation unless the user explicitly asks.
- Do not make Dream self-modify the global installed skill to fit one workspace. Adapt by resolving a workspace-local Dream Memory Contract or by using cautious discovery.
- Keep this workspace's `codex-markdown` memory layout as the default preset and avoid changes that weaken the existing local behavior.
- Do not read or promote legacy Gemini private/profile/health/digital-twin material unless the user explicitly asks.

## Maintenance

- Keep `SKILL.md` concise and agent-facing.
- Keep `agents/openai.yaml` aligned with `SKILL.md`; display name should be `Dream`, and its default prompt should reference `$dream`.
- When behavior changes, update `README.md` and refresh the installed runtime copy before testing.
- Keep public documentation free of machine-specific private paths.
