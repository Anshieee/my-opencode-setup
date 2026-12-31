# Personal OpenCode Configuration

A personal configuration for OpenCode 2.x: agent definitions, skills, and local plugins for reviewing work, interviewing, hill-climbing, and a team TUI.

Replaced by [agent-skills](https://github.com/Anshieee/agent-skills).

This repository is archived and unfinished. It is a personal working setup with machine-specific paths and external dependencies, not a packaged release.

## What works

- All JSON files and local `.js` plugin files parse cleanly.
- `opencode debug config` loads `opencode.json` without errors, and `opencode plugin list` shows the six external plugins resolving.
- Under a mock OpenCode context, `app-council`, `app-workflow`, and `skill-isolation` register their tools, commands, and hooks; `council_ask` returns reviewer results when model replies are mocked.
- The 17 agent definitions and 12 skill folders are present in the repository.

## What does not work

- The local plugins in `plugins/` are not listed in `opencode.json`, so OpenCode does not load them from this checkout.
- `instructions` points to `/home/ansh/...`; `cli.json` and several MCP entries also contain personal paths and local secret-file references.
- `plugins/app-workflow-team` fails `npm install --dry-run` with an ERESOLVE peer conflict (`solid-js` 1.9.15 vs `@opentui/solid` 0.6.6 requiring 1.9.12). `npm install --legacy-peer-deps --dry-run` resolves, but `tsc --noEmit tui.tsx` fails on missing Node, Bun, Solid, and OpenCode types. It also needs Bun and an external `~/.local/bin/opencode-team-room` binary not in this repo, so the team TUI is untested.
- `plugins/app-workflow/SOURCE.md` cites `tests/test_bridge.mjs`, which is not here. There are no tests or build scripts.
- Live use of the configured providers and MCP servers needs API keys and secret files that are not included; that step is untested.

## How to run it

There is no build or test command. To look at the configuration with OpenCode 2.x:

```sh
git clone https://github.com/Anshieee/my-opencode-setup.git
cd my-opencode-setup
opencode debug config
opencode plugin list
```

The providers and MCP servers in `opencode.json` need API keys and secret files that are not
included, so they are untested.

## What is where

- `opencode.json`, `cli.json`, `council.json` — main settings, TUI preferences, and council roles and presets.
- `agents/` — 17 agent prompt files for primary and subagent roles.
- `skills/` — 12 skill folders, 11 with a `SKILL.md`; several include `SOURCE.md` attributions and MIT `LICENSE` files.
- `instructions/plain-language.md` — writing and explanation policy.
- `plugins/app-council/` — council review and hill-climb adapter, role lenses, model routing, and strict scoring modules.
- `plugins/app-workflow/` and `plugins/skill-isolation/` — command bridge and foreign-skill filter.
- `plugins/app-workflow-team/` — unfinished team TUI (`tui.tsx`) with `bun.lock` and an install manifest.

## If you pick it up

1. Replace the `/home/ansh` paths and `{file:...}` secret references with portable settings.
2. Add the local plugins to `opencode.json` (or document how to install them) and fix the `app-workflow-team` peer conflict, missing types, and missing team-room binary.
3. Add the missing `tests/test_bridge.mjs` and automated checks for the council and isolation plugins.

## Licence

No licence is included for the repository as a whole. Bundled third-party material keeps its own MIT licences and attributions in `LICENSE`, `SOURCE.md`, and `SUPERPOWERS-LICENSE` files inside `plugins/app-council/` and `skills/`.
