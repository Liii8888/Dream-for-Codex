# Contributing to Dream for Codex

Thanks for helping keep Dream for Codex practical, transparent, and low-noise.

## Local Setup

Clone the repository, then inspect the skill files directly:

```bash
git clone <repo-url>
cd Dream-for-Codex
```

Install locally for testing:

```bash
mkdir -p ~/.codex/skills/dream
cp SKILL.md ~/.codex/skills/dream/SKILL.md
cp -R agents ~/.codex/skills/dream/agents
```

Restart Codex or start a new session if the skill list does not refresh immediately.

## Validation

Before opening a pull request, check the frontmatter and YAML files:

```bash
ruby -e 'require "yaml"; text=File.read("SKILL.md"); fm=text.split(/^---\s*$/,3).fetch(1); data=YAML.safe_load(fm); raise "name must be dream" unless data["name"] == "dream"; raise "description is required" if data["description"].to_s.strip.empty?'
ruby -e 'require "yaml"; YAML.safe_load(File.read("agents/openai.yaml"))'
```

Also read the changed sections as an agent would: the instructions should be concise, operational, and safe.

## Branches And Commits

- Use branches like `feat/<topic>`, `fix/<topic>`, `docs/<topic>`, or `release/vX.Y`.
- Use concise Conventional Commits, optionally with gitmoji.
- Keep changes focused. Documentation updates, safety-boundary changes, and behavior changes should be easy to review separately.

## Pull Requests

Pull requests should include:

- what changed;
- why it helps memory consolidation;
- whether it changes default Dream behavior;
- validation commands or manual checks performed.

Do not add hooks, background jobs, telemetry, or hidden memory capture without an explicit design discussion.
