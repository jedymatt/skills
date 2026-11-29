# jedymatt-skills

My personal [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills). This repo is the source of truth, published to GitHub as [`jedymatt/skills`](https://github.com/jedymatt/skills). Install them two ways: with the [`skills`](https://skills.sh) CLI (works across many agents, skills only), or as a Claude Code plugin (Claude Code only, can also bundle subagents and MCP servers).

## Skills

| Skill | What it does |
|-------|--------------|
| `architecting-principles` | Module-level defaults: one-way dependencies (no cycles), depend on abstractions, code lives with its data (no `utils` dumping ground), narrow contracts, wrap external systems behind ports, one-way data flow, and the server enforces every rule the UI shows (same PR, even when the plan said "no backend change"). One altitude above `coding-principles`. |
| `coding-principles` | Code-quality + low-cognitive-load defaults: Rule of Three, single responsibility, one level of abstraction, early return, no nested loops, no double negatives, named conditions, command–query separation, tight variable scope, one name per concept, obvious over clever, no boolean params, max 3 args, named constants, narrow coupling. |
| `detecting-code-smells` | Review-time detection: scan a file/diff/PR for design smells (god functions, feature envy, primitive obsession, …) and report a findings list. Complements `coding-principles`. |
| `explaining-prs` | Explain what a PR does for the people using the software: a numbered walk-through of the flow before and after, one per separate change, each step led by who acts, ending on what they see. Code names stay in a short list at the end, and every PR number is a link. |
| `pruning-comments` | Cleanup pass over comments that already exist: cut the ones that restate the code, echo a signature, banner a section, or preserve commented-out code and changelog notes — keep the why, the constraint, and the outside context, in one line. Leaves pragmas, TODOs, and licence headers alone. |
| `reviewing-for-risk` | Review a PR, diff, or stack for what could go wrong once it ships: follow every write past the diff (into approved parent PRs and the database client) to what gets stored and whether it reads back, and compare with sibling flows' safeguards. Findings go in strict tiers (stored data, security, broken on merge, everything else), each with its path, worst case (who, how many, can it be undone), and a blocker / follow-up / question verdict. |
| `spotting-product-decisions` | Before making a choice users would notice, or saying something "can't" be done: tell a technical limitation (the code decides — solve it) from a product decision (people decide — surface options with what the user sees, and who owns it). Catches "can't" that really means "costs X", and stops escalating questions the code can answer. |
| `splitting-prs` | Split an existing PR into a stack by kind of change, not by file or layer: structural changes (behaviour unchanged) go in pre-PRs, behaviour changes get their own layer, guards and cleanup go in post-PRs, and unrelated fixes become their own PR. New code rides with its first caller. Shows the before and after with a plan, waits for a pick, then builds with gh stack, Git Town, or plain git and checks that the top of the stack matches the original. Keeps a ticket's stack to the fix and what it needs: bugs found along the way get their own PR off the base, and follow-ups wait or get their own ticket. |
| `storyboarding-prs` | Draw a PR as an interactive local HTML page: Before and After on the same 3 to 5 steps, each drawn like a use case diagram (the step's actor joined to what they do inside the app's boundary, the rest of the cast dimmed) over what it does to the data, with colour only where the versions part ways. Copies a finished engine (`assets/template.html`), checks the page in a browser, then opens it. |
| `stacking-prs` | Stacked PRs with any tool (gh stack, Git Town, or plain git): when to stack vs open separate PRs, restacking after a lower branch changes, merging bottom-up (squash merges, PR bases), and fixes in the layer that owns them. One table maps each step to each tool. |
| `using-git-town` | How to use [Git Town](https://www.git-town.com/) for branch creation, syncing, switching, proposing, and shipping, including its stack commands (`append`, `prepend`, `sync --stack`, `propose --stack`). |
| `weighing-future-proofing` | When a choice turns on a need that might come later: weigh the cost of adding it later (stored data, outside contracts, callers) against the evidence the need is coming, and look for cheap insurance. Lopsided calls get a one-line decision; close calls get both sides with pros and cons, then wait for the user. |
| `writing-plain-english` | Write simple, natural English. Short sentences, plain words, no filler. |

## Auto-activation

Installed as a **Claude Code plugin**, a `PreToolUse` hook invokes skills for you, once per session and never blocking: the first time Claude edits a **code file**, it is reminded to invoke `coding-principles` (and `architecting-principles` for structural changes). Only code-file extensions count, not `.md`, docs, or config.

It requires [`jq`](https://jqlang.github.io/jq/).

The hook ships only with the plugin install path. With the [`skills`](https://skills.sh) CLI (or other agents), the skills' descriptions still prompt activation on their own — best-effort, since that path can't bundle hooks.

## Install with the skills CLI (any agent)

Install all skills for every project (user-level):

```bash
npx skills add jedymatt/skills -g
```

Or install into a single project only (this writes a `skills-lock.json` in that project):

```bash
npx skills add jedymatt/skills
```

The CLI pulls the skills from GitHub, not from a local clone. Add `--agent claude-code` to target Claude Code only. Run `npx skills add --help` for more flags (pick specific skills, choose agents, copy vs link).

## Install as a Claude Code plugin

This repo is also a Claude Code [plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). The plugin bundles the same skills, and can grow to include subagents, MCP servers, slash commands, and hooks (Claude Code only).

```text
/plugin marketplace add jedymatt/skills
/plugin install jedymatt-skills@jedymatt
```

`jedymatt-skills` is the plugin name; `jedymatt` is the marketplace name. The manifests live in `.claude-plugin/` (`plugin.json` and `marketplace.json`). To add a subagent, drop a `.md` file in `agents/`; for an MCP server, add `.mcp.json` at the repo root.

## Use in Cursor

This repo doubles as a **Cursor plugin**. Cursor reads the same `skills/<name>/SKILL.md`
format, so all 13 skills work there unchanged. It also adds a `sessionStart` hook that
reminds the agent to use `coding-principles` / `architecting-principles`.

- Cursor manifest: `.cursor-plugin/plugin.json`
- Cursor marketplace entry: `.cursor-plugin/marketplace.json`
- Cursor hooks: `hooks/hooks.cursor.json` → `hooks/remind-coding-skills.cursor.sh`

Install it from the Cursor marketplace, or point Cursor at this repo. The Claude Code
plugin still works the same way — this release only bumps its version. Both tools read
their own manifests from the same repo and share the `skills/` folder.

## Manage

```bash
npx skills ls -g                  # list installed skills (global)
npx skills update -g              # pull the latest versions from GitHub
npx skills remove                 # remove skills (interactive)
```

## Adding a skill

1. Make a folder under `skills/` named after the skill (kebab-case).
2. Put a `SKILL.md` inside with `name` and `description` frontmatter.
3. Add longer docs under a `reference/` subfolder if needed (see `using-git-town`).
4. Commit and push to GitHub.
5. Run `npx skills update -g` to pick up the change. (Plugin users: bump `version` in `.claude-plugin/plugin.json` too, so `/plugin marketplace update` sees it.)
