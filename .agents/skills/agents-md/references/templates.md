# Templates

## Root AGENTS.md template


Leave out any section that would be empty.

```markdown
# <repo name>

<One or two sentences: what this repo is and what it ships.>

## Commands
- Install: `<command>`
- Typecheck: `<command>`
- Lint and format: `<command>`
- Run one unit test file: `<command>`
- Run one integration test file: `<command>`
- After changing <schema or config>: `<codegen command>`

## Rules
- Before adding a new <kind of thing>, open the example file named in the nearest AGENTS.md. If there isn't one, copy the most recently changed similar file and say which one you copied. [agent]
- <Repo-wide rules, written as in "How to write a rule".>

## Where to look
| Read when | File |
|---|---|
| Adding or changing a command | `README.md` |

## Agent files
- Before changing any AGENTS.md, BUGBOT.md, cursor rule, Claude rule or skill, use the `agents-md` skill (`.agents/skills/agents-md/SKILL.md`).
- If the user corrects you on something a rule should have covered, propose the AGENTS.md change in the same PR.
```

## Nested AGENTS.md template

```markdown
# <directory>

<One sentence: what this directory owns.>

## How it works
- <Facts an agent changing code here would get wrong without being told and can't work out from the code: invariants, how an external system behaves, exceptions to the normal path. One line each, about 30 lines at most.>
- Read when <specific task>: `docs/<page>.md`

## Copy these
- New <kind of thing>: `<path to the best current example>`
- Tests for <kind of thing>: `<path>`

## Don't copy
- `<legacy path>` still uses <old pattern>. Use <new pattern> in new code, even next to old code.

## Adding a <kind of thing>
- If <condition>: extend `<base>` in `<path>`, then run `<scaffold or codegen command>`.
- Otherwise: <the other branch>.

## Rules
- <Local rules only. Nothing that's already in a parent AGENTS.md.>

## Verify
- Tests: `<command for this package>`
- See it running: <Storybook story, simulator or local endpoint>
```

**UI directories:** the Verify section names the Storybook command. It also asks for a new or updated story for every new component state.

**Example "How it works"**, adapted from this repo's README:

```markdown
## How it works
- The CLI reads the Plain API key from the `PLAIN_API_KEY` environment variable.
- Running a command again for a URL or sitemap that's already a knowledge source reindexes it.
- Read when adding or changing a command: `README.md`
```
