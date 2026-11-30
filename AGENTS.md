# cli

`@team-plain/cli`, the public npm CLI for the Plain API. It indexes pages and sitemaps as Knowledge Sources in Plain workspaces, for Plain Agents to use.

## Commands
- Install: `pnpm install`
- Build: `pnpm build`
- Typecheck: `pnpm typecheck`
- Lint: `pnpm lint`
- Format: `pnpm format` (check only: `pnpm format:check`)
- Run tests: `pnpm test` (builds first, then runs `test/*.test.ts` with Node's test runner)
- Check bundle size and package contents, as CI does after a build: `pnpm exec size-limit` and `pnpm exec publint --strict`
- Describe a change for the next release: `pnpm changeset`

## Where to look
| Read when | File |
|---|---|
| Adding or changing a command, its options or authentication | `README.md` |

## Agent files
- Before changing any AGENTS.md, BUGBOT.md, cursor rule, Claude rule, skill or Greptile config, or adding a CLAUDE.md, use the `agents-md` skill (`.agents/skills/agents-md/SKILL.md`).
- If the user corrects you on something a rule should have covered, propose the AGENTS.md change in the same PR.
