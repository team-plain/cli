# Wiring

## Who reads what

| File | Read by | Loaded when |
| -- | -- | -- |
| Root `AGENTS.md` | Claude Code, Cursor, Codex, Copilot. Greptile through `.greptile/files.json` | Every session |
| Nested `AGENTS.md` | Claude Code, Cursor, Codex, Copilot coding agent | Claude Code: only when the Read tool opens a file in that directory, and only while there's no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in that directory, the working directory or any directory above it. Codex: every file from the root down to the working directory, cut at 32 KiB (verify). Copilot: the nearest file only (verify) |
| `CLAUDE.md`, `CLAUDE.local.md` | Claude Code only | Every session. Any one of them in the working directory or an ancestor makes Claude Code skip every AGENTS.md, root and nested |
| `.cursor/BUGBOT.md`, root and nested | Bugbot only | Every review. A nested one loads when a changed file is under it. Linked `.md` files count as rules, up to 30k characters each and 100k in total (verify) |
| `.cursor/rules/*.mdc` | Cursor only | According to the rule's `alwaysApply`, `globs` or `description`. Plain `.md` files in that folder are ignored |
| `.claude/rules/*.md` | Claude Code only | Always, or when a file matching `paths:` is read, written or edited. These don't stop AGENTS.md loading |
| `.agents/skills/*/SKILL.md` | Claude Code (through the `.claude/skills` symlink), Cursor, Codex, Copilot | When the agent decides the description matches, which it often doesn't |
| `docs/**` | Nobody automatically | Only when a file links it and the agent chooses to open it |

## Loading facts (checked against the Claude Code docs)

- Claude Code reads AGENTS.md natively from the working directory and its ancestors. It never reads anything under `.agents/`, and never reads `AGENTS.local.md`.
- In the default mode a `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the working directory or any ancestor makes Claude Code skip every AGENTS.md, nested ones included. `~/.claude/CLAUDE.md` and `.claude/rules/` files don't count.
- The override is `pluginConfigs."cc-plugin-agents-md@builtin".options.instructionFiles = "claude-md-and-agents-md"` in user or managed settings; a project's settings can't set it. Before Claude Code 2.1.285 the plugin ID was `agents-md@builtin`, and those versions ignore the new ID.
- `@path` imports are expanded at launch and loaded with the file that imports them, up to four hops deep. They don't reduce context. A path in backticks isn't imported.
- A nested AGENTS.md loads on demand only when the Read tool opens a file in that directory. An agent working through Bash never triggers it. A nested CLAUDE.md also triggers on write or edit.
- On-demand files are truncated at 40,000 characters on a 200K context window.
- Nested files and path-scoped rules load again on demand after compaction.
- A `.claude/rules/*.md` file with a `paths:` list loads when Claude reads, writes or edits a matching file, including through read-style Bash commands. Without `paths:` it loads at launch. Cursor's `globs:` is the equivalent. These are the only path-triggered mechanisms; a "Read when" link is plain text the model may or may not follow.
- Skill frontmatter: `name` defaults to the folder name and need not match it. `description` and `when_to_use` together are truncated at 1,536 characters in the listing. `user-invocable` exists and defaults to true.

## Wiring

- **Name the file** `AGENTS.md`**.** Content lives there. Don't commit a `CLAUDE.md` anywhere, root or nested, because it makes Claude Code skip every AGENTS.md below it. A root `CLAUDE.md` containing `@AGENTS.md` still loads the root file but stops every nested one. Don't symlink agent files.
- **Personal notes** go in a gitignored `.claude/rules/<name>.local.md` or in `~/.claude/CLAUDE.md`. Neither stops AGENTS.md loading; `CLAUDE.local.md` does.
- **Don't use** `@` **imports.** An `@docs/guide.md` loads the whole guide into every session. Other tools just see the text. Write the path in backticks instead.
- **Content lives once; pointer files point.** A `.claude/rules/*.md` with `paths:` and a `.cursor/rules/*.mdc` with `globs:` may say "before touching files under X, read Y", where Y is a nested AGENTS.md, a doc or a skill. That is the reliable way to load area-specific material lazily. Pointer files never hold rules of their own, because Claude Code, Codex and Bugbot don't see Cursor rules and vice versa.
- **List nested files in the root index** with a "Read when" note. This is how the model and the reader find them; it is mandatory only if Codex or the Copilot coding agent is in use, because those tools find files by path.
- **Make BUGBOT.md a real file, not a symlink.** It holds review-only rules, a rule that flags PRs changing agent files, and links to the AGENTS.md files Bugbot should also apply.
- **Leave agent files in Greptile auto-approve**, like other docs, so a stale or wrong rule is cheap to fix.
- **List every AGENTS.md in `.greptile/files.json`**, scoped to its directory, because Greptile's dashboard pattern rules snapshot their file list once and never refresh. The `lint-stale-docs` check fails when the list drifts.
- **Use** `.cursor/rules` **only for Cursor-specific setup and pointers.** Cursor ignores plain `.md` files in `.cursor/rules`, so use `.mdc`, and write `globs:` as one comma-separated string, the only form Cursor's docs show.
- **Put skills in** `.agents/skills/<name>/`**.** `.claude/skills` is a symlink to that folder, because Claude Code never reads `.agents/`.

## Size guidance

- Aim under 200 lines per file. The root file holds pointers and critical gotchas; per-directory files hold that directory's conventions.
- CI warns above 8 KB per file and never fails on size until the cleanup has landed; after that, a no-growth ratchet.
- The root-plus-nested chain matters only to Codex, which cuts it at 32 KiB. Enforce a chain limit only if Codex is in use.
- Skip `.agents/skills/**` in every size and index check.

## Files that load this skill

An agent goes to touch an AGENTS.md, BUGBOT.md, rule file or skill. The path rule for its tool tells it to load this skill first. A line in each root AGENTS.md covers tools without path rules. People can run it with `/agents-md`. Once BUGBOT.md carries the rule below, Bugbot also flags the PR and asks for the checklist.

`.claude/rules/agents-md.md`

```markdown
---
paths:
  - "**/AGENTS.md"
  - "**/BUGBOT.md"
  - "**/CLAUDE.md"
  - ".cursor/rules/**"
  - ".claude/rules/**"
  - ".agents/skills/**"
  - ".greptile/**"
---

Before creating or editing this file, load the `agents-md` skill and follow it.
```

`.cursor/rules/agents-md.mdc`

```markdown
---
description: Plain's standard for AGENTS.md, BUGBOT.md, cursor rules and skills
globs: **/AGENTS.md,**/BUGBOT.md,**/CLAUDE.md,.cursor/rules/**,.claude/rules/**,.agents/skills/**,.greptile/**
alwaysApply: false
---

Before creating or editing this file, read `.agents/skills/agents-md/SKILL.md` and follow it.
```

Root `AGENTS.md`, under "Agent files":

```markdown
- Before changing any AGENTS.md, BUGBOT.md, cursor rule, Claude rule, skill or Greptile config, or adding a CLAUDE.md, use the `agents-md` skill (`.agents/skills/agents-md/SKILL.md`).
```

`.cursor/BUGBOT.md`, one rule:

```markdown
## Agent files
- When a PR adds or changes an AGENTS.md, BUGBOT.md, CLAUDE.md, or a file under `.cursor/rules`, `.claude/rules`, `.agents/skills` or `.greptile`, flag any rule that now appears in two files or contradicts a parent file. Flag any CLAUDE.md the PR adds, because it makes Claude Code skip every AGENTS.md. Flag a `.cursor/rules` or `.claude/rules` file that holds a rule instead of pointing to one or holding setup only that tool uses.
```
