# Templates

## Root AGENTS.md template

The paths in these templates and examples are from services.

Leave out any section that would be empty.

```markdown
# <repo name>

<One or two sentences: what this repo is and what it ships.>

## Commands
- Install: `<command>`
- Typecheck: `<command>`
- Lint and format: `<command>`
- Run one unit test file: `<command>`
- Run one integration test file: `<command>` (slow; needs local Postgres)
- After changing <schema or config>: `<codegen command>`

## Rules
- Before adding a new <kind of thing>, open the example file named in the nearest AGENTS.md. If there isn't one, copy the most recently changed similar file and say which one you copied. [agent]
- <Repo-wide rules, written as in "How to write a rule".>

## Where to look
| Read when | File |
|---|---|
| Changing anything under `packages/aggregates/` | `packages/aggregates/AGENTS.md` |
| Writing or running tests | `testing/AGENTS.md` |
| Changing billing or entitlements | `docs/billing/README.md` |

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

**UI directories:** the Verify section names the Storybook command, which is `pnpm storybook` in support-app. It also asks for a new or updated story for every new component state.

**Example "How it works" for billing**, adapted from services' `packages/core-graphql/src/billing/AGENTS.md` and `docs/billing/README.md`:

```markdown
## How it works
- Hyperline is the billing provider, but the `billing_accounts` row is our source of truth for plan and status. Webhooks in `lambdas/hyperline-webhook-handler` copy Hyperline changes into it.
- A customer has up to three credit products: allowance (monthly plan grant, expires at month end), committed (sales contract, granted once per term) and top-up (no expiry).
- Usage drains allowance, then committed, then top-up. Overage goes negative on the allowance, never on committed or top-up, unless there's no allowance product.
- The credit gate admits a workspace if any product is positive, and fails open when Hyperline is unreachable.
- Ari doesn't use the gate. An empty balance pauses it only while `ari_credits_billing_enabled` is on.
- `debit` is idempotent on `eventId`. `billing_disabled`, `no_customer`, `plan_not_supported` and `no_credit_products` are final; anything else is retried.
- Read when handling a subscription sales built in Hyperline: `docs/billing/hyperline.md`
```
