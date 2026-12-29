# Jigx Skills

Installable AI skills for building Jigx solutions.

The main install includes the following skills.

- `jigx` - generic Jigx Core SDK app-building recipes.
- `jigx-acumatica` - Acumatica-specific integration recipes for Jigx apps.
- `jigx-performance` - audits a Jigx solution for sync and performance problems (a
  prioritized report: what is wrong, where, the fix), times it in the iOS Simulator and
  on Android, and measures fixes before and after.

The skills are intentionally split so generic Jigx guidance can remain reusable while
Acumatica conventions, endpoint rules, sync behavior, and ERP-specific payload shapes
stay isolated.

## Install

Install these skills with the Vercel Labs `skills` CLI:

```sh
npx skills add jigx-com/skills --skill jigx --skill jigx-acumatica --skill jigx-performance --agent claude-code --agent codex --global
```

Use the non-interactive shorthand when scripting installs:

```sh
npx skills add jigx-com/skills -s jigx -s jigx-acumatica -s jigx-performance -a claude-code -a codex -g -y
```

If the repository is private or you prefer SSH, use the Git URL:

```sh
npx skills add git@github.com:jigx-com/skills.git --skill jigx --skill jigx-acumatica --skill jigx-performance --agent claude-code --agent codex --global
```

### Install From A Branch (Testing A PR)

Name the branch after `#`; a branch name with a slash works this way, a GitHub
`/tree/<branch>` URL does not:

```sh
npx skills add "jigx-com/skills#<branch>" --skill jigx-performance --agent claude-code --global --yes
```

Restart Claude Code afterwards so it loads the new version.

### Install For One Agent

Claude Code only:

```sh
npx skills add jigx-com/skills --skill jigx --skill jigx-acumatica --skill jigx-performance --agent claude-code --global
```

Codex only:

```sh
npx skills add jigx-com/skills --skill jigx --skill jigx-acumatica --skill jigx-performance --agent codex --global
```

### Project-Local Install

Run this from the project repository when the skills should apply only to that project:

```sh
npx skills add jigx-com/skills --skill jigx --skill jigx-acumatica --skill jigx-performance --agent claude-code --agent codex
```

Project-local installs are useful when a repository needs pinned skill content checked
into the project workspace rather than installed globally for every agent session.

## Acumatica screen discovery

The Acumatica skill automatically looks for a local screen knowledge base before
designing forms, lookups, sync, writes and actions. The tools are optional and
separately provisioned. With no matching local release, follow
[screen discovery](skills/jigx-acumatica/references/acumatica-screen-logic.md)
using the customer's authorized schema and endpoint evidence.

## Testing and debugging skills

Install these separately for paired Android testing, investigation plans or
Dynamic Data checks. Use the same skill names with `npx skills update` and
`npx skills remove`.

```sh
npx skills add jigx-com/skills --skill jigx-mobile-testing --skill jigx-investigation --skill jigx-dynamic-data --agent claude-code --agent codex --global
```

- [jigx-mobile-testing](skills/jigx-mobile-testing/SKILL.md) uses adb and Jigx Debug
  to check paired Android journeys against device logs and SQLite. Store sanitized
  lessons with the solution when the project allows it.
- [jigx-investigation](skills/jigx-investigation/SKILL.md) prepares a reproducible
  investigation prompt and implementation plan.
- [jigx-dynamic-data](skills/jigx-dynamic-data/SKILL.md) checks and compares Dynamic
  Data through the Management API. Seeding requires a person at the terminal.

Validate changed YAML and its expressions with the SDK modules. Run Dynamic Data tests
locally with the same command as CI.

```sh
node skills/jigx-mobile-testing/scripts/jigx-validate.js path/to/changed.jigx
python3 -m unittest discover -s skills/jigx-dynamic-data/scripts/ddcheck/tests
```

### Agents

`agents/` holds two Claude Code subagents. The `skills` CLI installs skills only, so copy
them by hand (`.claude/agents/` for one project, `~/.claude/agents/` for every project):

```sh
mkdir -p ~/.claude/agents && cp agents/*.md ~/.claude/agents/
```

- `jigx-code-reviewer` - reviews the current diff (`.jigx` YAML, JSONata, datasources,
  actions) and returns ranked corrections; it never edits files.
- `jigx-research` - answers "how do I do this in Jigx" from the installed skills, the
  builder schemas, docs.jigx.com and the repo, with a citation for every claim.

The agents use installed Jigx skills and their available recipe indexes.
For unresolved questions, use `jigx-research` where available. Otherwise cite
the installed schema, implementation or documentation directly. Label unresolved questions explicitly.

## Manage Installed Skills

List installed skills:

```sh
npx skills list
```

Update installed skills from this repository:

```sh
npx skills update jigx
npx skills update jigx-acumatica
npx skills update jigx-performance
```

Remove installed skills:

```sh
npx skills remove jigx
npx skills remove jigx-acumatica
npx skills remove jigx-performance
```

## UX design and review

Install [jigx-ux](skills/jigx-ux/SKILL.md) alongside the core skill.

```sh
npx skills add jigx-com/skills --skill jigx --skill jigx-ux --agent claude-code --agent codex --global
```

Use `npx skills update jigx-ux` to update or `npx skills remove jigx-ux` to remove it.

Use `jigx-ux` together with `jigx` whenever a change affects what the user sees or
does: screens and home hubs, record workspaces, lists and tabular data, forms and
field choice, actions and labels, messages and confirmations, offline and sync state,
Save/Discard behaviour, colours, icons and accessibility. It includes domain
playbooks for field service, time tracking, sales and order entry, project hubs,
expenses and approvals, plus a UX review procedure for existing solutions.
Run `/jigx-ux` in Claude Code for a review with proposals to approve. `skills/jigx-ux/USAGE.md` covers the
prerequisites (Node 18+, the icon-migration skill for the icon check, Xcode and `idb`
for the simulator walkthrough).

## Install Locations

Global installs are written to the agent's global skill directory:

- Claude Code: `~/.claude/skills/`
- Codex: `~/.codex/skills/`

Project-local installs are written under the current repository:

- Claude Code: `.claude/skills/`
- Codex: `.agents/skills/`

## Choosing a reference

| Question | Start with |
| --- | --- |
| What can trigger another write after reconnect? | [Offline sync](skills/jigx/references/offline-sync.md) |
| How should a queued function build JSON? | [REST execution](skills/jigx/references/rest-execution.md) |
| Why does a list time out or open empty offline? | [Datasources](skills/jigx/references/datasources.md) |
| Which Acumatica details belong in a PUT? | [Detail writes](skills/jigx-acumatica/references/acumatica-writes.md) |
| When should a mobile batch release a licensed session? | [Acumatica sync](skills/jigx-acumatica/references/acumatica-sync.md#session-release) |

## Usage Guidance

Use `jigx` for all generic Jigx app work: screens, forms, datasources, navigation,
tabs, media, PDFs, local data, validation, generated YAML, and build/deploy workflows.

Use `jigx-acumatica` together with `jigx` when the app integrates with Acumatica:
REST/OData functions, `acuerp` tokens, `acumaticaURL` casing, lookup expands,
local-first sync, command queue retry, file upload, PDF attachment, service order
submission patterns, and the read-only probe of a customer's test environment.

Use `jigx-performance` when a Jigx app is slow, and before merging changes to a
solution. It loads on its own when you write queries, indexes or lists.

## Check a solution's performance

Open the solution in Claude Code (a YAML folder with `index.jigx`, or a TypeScript SDK
project) and type one of these:

| Type | What happens | Needs |
| --- | --- | --- |
| `/jigx-performance audit` | **Code check**: what is wrong, where and the fix, by priority, in seconds; then it stops | Node 18+, Python 3 and Ruby for YAML |
| `/jigx-performance` | **Review**: the code check, then: **time it and fix it** (sync, queries, actions and screens timed in the iOS Simulator and on Android, fixes you approve, timed again and compared), **fix the high findings now**, or **stop** | for timing, a simulator or emulator; Claude helps set it up |

Keep reports outside the solution. Agree on a branch, worktree or test copy before applying fixes.

Before a PR into the solution's main branch, check the branch adds no new high
findings (run it from anywhere in the solution repo):

```sh
node ~/.claude/skills/jigx-performance/scripts/pr-check.mjs --base origin/main --report ../perf-check.md
```

[`skills/jigx-performance/USAGE.md`](skills/jigx-performance/USAGE.md) has the rest:
the pre-PR steps and a CI job, how to read the report, findings you can accept, what
each check and timing measures, and every script.

## Verify generated solutions

### UX checks

For UX, run the heuristic lint over the solution source (the folder containing
`index.jigx`):

```sh
node skills/jigx-ux/scripts/ux-lint.mjs /path/to/solution --text
node --test skills/jigx-ux/scripts/ux-lint.test.mjs
```

Check icon names against the current Tabler outline set. The check reuses the
[icon-migration](https://github.com/jigx-com/icon-migration) skill, which must be
installed, and writes nothing:

```sh
node skills/jigx-ux/scripts/check-icons.mjs /path/to/solution
node --test skills/jigx-ux/scripts/check-icons.test.mjs
```

When it reports old Streamline names, run `/icon-migration` in the solution folder
(or ask your agent to migrate the icons), review the picks on the page it opens,
verify the selected icons and follow the project’s publish authorization.

For a UX review, draft a list of proposed changes for the solution owner to
approve before anything is implemented:

```sh
node skills/jigx-ux/scripts/propose.mjs /path/to/solution   # writes ~/jigx-ux-reviews/<solution>/<branch>/ux-proposals.md
```

The owner ticks **Approve** under each proposal (or replies with IDs such as
"approve P1, P3-P5"). Only approved proposals are implemented, and each one gets a
status (done, rejected, needs decision, owner action).

The UX lint flags review prompts such as destructive swipes without a confirm, screens
without titles, discard warnings switched off, "waiting to sync" coloured as an
error, generic error copy and hard-coded date formats. Findings are prompts for
review, not proof of a defect.

### Runtime checks

The Jigx skill includes a dependency-free checker for known mobile runtime
contracts. Run it against the generated application before publishing:

```sh
node skills/jigx/scripts/check-runtime.mjs /path/to/solution/build/output.json
node --test skills/jigx/scripts/check-runtime.test.mjs
```

The checker exits nonzero on errors and reports warnings separately. It catches
undeclared state, hidden action groups, SQL binding mistakes, and local REST
context/pagination errors. It does not validate live business data or prove that
a device submission succeeded.

The Acumatica skill includes a read-only probe of a customer's test environment
(`skills/jigx-acumatica/scripts/probe/`). The owner runs it with their own
credentials; it sends only GETs plus login and logout, and stops after one failed
login. Its self-test runs against a local fake instance:

```sh
node skills/jigx-acumatica/scripts/probe/selftest.mjs
```

For Acumatica integrations, combine the
[screen KB and its companion skill](https://github.com/jigx-com/acumatica-kb-mcp)
with actual app-populated lookup
values, the generated request, authorized test writes and remote readback. The
verification references explain what evidence is needed and how to preserve draft
selections when a lookup source changes.
