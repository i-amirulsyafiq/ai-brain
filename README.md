# Agent Brain

Model-agnostic personal & project memory system built as plain Markdown files.

## Source of Truth
- **Operating rules:** [AGENTS.md](./AGENTS.md) (referenced automatically by `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md`).

## Structure
- `me.md` — Profile, decision principles, priorities, and working preferences.
- `voice.md` — Writing voice, channel script tone, and agent communication style.
- `facts.md` — Dated, verified facts and hard privacy/brand boundaries.
- `decisions.md` — Dated log of key decisions and rationale.
- `taste.md` — Creative bar, inspirations, bans, and rejection log.
- `inbox.md` — Daily notes and work annoyances to automate.
- `people/` — One file per collaborator/contact.
- `projects/` — One file per active project.
- `skills/` — Reusable 1-page playbooks (`SKILL.md`).
- `evals/` — Pass/fail test suites and graders for skills.
- `briefs/` — Reusable task briefs.
- `proposed/` — Staged proposals from nightly reviews before approval.

## Portability
- **Local CLI / IDE agents** (Claude Code, Gemini CLI, Codex, Cursor, Antigravity): Clone this repo and open it—root instruction files auto-route to `AGENTS.md`.
- **Web AI apps** (Gemini Gems, ChatGPT Projects, Claude Projects, Grok Bot): Upload `AGENTS.md`, `me.md`, `voice.md`, `facts.md`, and `taste.md` as project knowledge.
- **Human reading/editing:** Open directly as an Obsidian vault or in any Markdown editor.
