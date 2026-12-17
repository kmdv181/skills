# kmdv181-skills — a marketplace for Claude Code and Codex

A personal marketplace: `kmdv181-skills`. Add it once, then install anything from it.

Claude Code:

```
/plugin marketplace add kmdv181/skills
/plugin install lang@kmdv181-skills
```

Codex:

```
codex plugin marketplace add kmdv181/skills
codex plugin add lang@kmdv181-skills
```

Both CLIs read the same `.claude-plugin/marketplace.json`. Codex needs no marketplace file of its own — the name is a historical accident, not a scope.

Refresh after pushing changes here:

```
/plugin marketplace update kmdv181-skills     # Claude Code
codex plugin marketplace upgrade       # Codex
```

`kmdv181/skills` is the GitHub path: owner and repository. If the repo is renamed, update this line here and in each plugin's README. `kmdv181-skills` in `@kmdv181-skills` is the marketplace name. It comes from `.claude-plugin/marketplace.json` and does not depend on the owner or the repo name.

## Plugins

| Plugin | Claude Code | Codex | What it is |
|---|---|---|---|
| [`lang`](plugins/lang) | yes | untested | Three language rules in one plugin: keep every artifact in English, write English prose at CEFR B2 level, and never hard-wrap a paragraph. |
| [`ghostty-config`](plugins/ghostty-config) | yes | yes | Conversational editing of the Ghostty terminal config, with validation before write and rollback. |
| [`mods`](plugins/mods) | yes | no | Claude Code mods. `mod-beads-tree` shows the open beads (`bd`) issues as a tree in a pane, and `/mod-beads-tree` toggles it. |
| [`translate-rs`](plugins/translate-rs) | untested | untested | Serbian ↔ Russian / English translation with contextual glossaries and current-file scoping. |

Codex needs no Codex-specific manifest: it discovers plugins through `.claude-plugin/marketplace.json` and loads their components from the default paths.

These columns record runs, not expectations, and the `yes`es were not all earned the same way. `ghostty-config`'s Codex run (2026-08-09) is described below. `lang` says `untested` for Codex because the bundle has not been run there. Its artifact-language rule did run under Codex as the separate plugin `always-english-artifacts`, but the other two rules never did. None has a reason not to work, but reasons don't earn a `yes`. If you try `lang` under Codex, note that it ships hooks. A hook contributes nothing until you approve it once per machine (see *Codex hook trust* below).

`ghostty-config` now says `yes` for Codex because the whole cycle was run there, not because the install succeeded. Against a fixture config under a redirected `HOME`, on codex-cli 0.147.0 and Ghostty 1.3.1: Codex loaded the `edit` skill, ran the plugin's own `ghostty-env.sh`, checked the key against the installed binary, offered a diff and waited, wrote on confirmation with a timestamped backup — then the `undo` skill listed that backup, showed its diff, waited again, and restored a file that `+validate-config` accepts.

One thing that run is worth remembering for: with the sandbox denying writes outside the workspace, `ghostty-apply.sh` failed to stage its candidate, and the agent said so and handed back the exact command rather than reporting success it hadn't achieved. Under Codex the sandbox is a real participant in this plugin — give it a session that can write where the config lives.

## Layout

```
.claude-plugin/marketplace.json   # the catalog — one entry per plugin, read by both CLIs
plugins/<name>/
├── .claude-plugin/plugin.json    # the plugin's manifest, read by both CLIs
└── skills/  agents/  hooks/  scripts/
```

Only the marketplace root carries `marketplace.json`. Individual plugins must *not* have one — a second marketplace file would register a second, redundant marketplace under that plugin's name.

A `.codex-plugin/plugin.json` was tried and removed: with it absent from both the marketplace snapshot and the install cache, Codex still loaded the plugin's hook. It buys nothing and would add a second `version` field to keep in step.

## The repo's own instructions reach the two CLIs differently

Working rules live in `AGENTS.md`, one copy. Accumulated facts are not in the repo at all: they live in the beads memory store (`bd memories`, keys prefixed `facts/`), synced between the maintainer's machines over a private remote, because this is a public repository and its working notes are not part of the product. What ships is recorded in `CHANGELOG.md`.

- **Claude Code** reads `CLAUDE.md` only, which imports `AGENTS.md` by name. Imports must stay first-level — a nested one silently resolved to nothing here.
- **Codex** reads the working directory's `AGENTS.md` into context by itself, and resolves no imports at all.

`AGENTS.md` opens by pointing at the facts store and saying to read it. That pointer sentence is measured as load-bearing: when the facts lived in a checked-in `MEMORY.md`, Codex opened it first thing in 3 of 3 runs with the sentence present, 0 of 2 with it deleted. The probes and their negative controls are kept under the `facts/two-clis-one-manifest` memory key.

## Adding a plugin

1. `mkdir -p plugins/<name>/.claude-plugin` and write its `plugin.json` (`name` and `description` are the whole required contract).
2. Keep components at their default paths (`skills/`, `hooks/hooks.json`, …) so both CLIs find them without a manifest override.
3. Add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`. The short `metadata.pluginRoot` form is not accepted by the validator — use the full relative path.
4. `claude plugin validate . --strict` and `claude plugin validate ./plugins/<name> --strict`.
5. Commit, push, then refresh the marketplace in each CLI.
6. Verify it behaves — see below. Steps 1–5 can all pass on a plugin that does nothing.

## Verifying

`claude plugin validate` checks schemas and YAML frontmatter. It does not check that the plugin loads, that component names do not collide, or that a hook or script does what it claims. `CLAUDE.md` in this repo makes a working feedback loop a precondition for starting; these are the loops that exist here.

| What you changed | How to actually verify it |
|---|---|
| Manifests, catalog | `claude plugin validate` — schema only |
| Anything that ships | Install it, then `claude plugin details <name>@kmdv181-skills`. The component inventory is the only thing that catches duplicate component names. |
| Shell scripts | Fixtures and a fake binary; assert exit codes and file contents. `ghostty-config` stubs `ghostty` and `uname`; `lang` runs `scripts/test.sh`, and also scores model output with `tests/probe.sh`. |
| Anything that changes agent behaviour | Run the same prompt with the plugin enabled and disabled. A probe that passes in both arms proves nothing — pick one where the baseline plausibly fails. |

## Codex hook trust

Installing or enabling a plugin does not trust its hooks. Codex skips plugin-bundled hooks until you review and approve the hook definition, once per machine, and it does so **silently** — the plugin reports as `installed, enabled` while contributing nothing. Start Codex interactively once after installing to approve.

The trust hash covers the hook definition, so editing `hooks/hooks.json` forces a re-approval everywhere. Prefer keeping the changeable part — prompt text, payloads — in a separate file the hook reads.

Claude Code has no equivalent gate.

## Do you actually need this?

Not always. A skill only you use, only on one machine, needs none of this:

| What you want | What's enough |
|---|---|
| A skill for yourself, everywhere | `~/.claude/skills/<name>/SKILL.md` |
| A skill scoped to one project | `.claude/skills/<name>/SKILL.md` in that repo |
| Sync across machines, versioning, sharing, both CLIs, or bundling hooks/MCP with skills | this marketplace |

`/plugin install` only accepts `name@marketplace`, so there's no marketplace-less install path — but there's also no rule that every skill has to become a plugin. Start a skill in `~/.claude/skills/`, and move it here when it earns the trip.

## Validation

```sh
claude plugin validate . --strict                                  # the catalog
claude plugin validate ./plugins/lang --strict  # one plugin
```

Validating the repo root checks `marketplace.json` only. Point the validator at a plugin directory to get its `plugin.json` plus the YAML frontmatter of every skill, command and agent file.

## License

MIT
