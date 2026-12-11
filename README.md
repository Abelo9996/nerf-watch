# nerf-watch

English | [简体中文](README.zh-CN.md)


Session log analyzer for Claude Code. Attribute startup context, preview cuts, and measure the change against your own sessions.

On the recorded 70-session sample, the median first turn already carried 35.5k tokens. Run `npx nerf-watch overhead` to see the breakdown for your own sessions.


Every request carries the context loaded before you type: the system prompt, your CLAUDE.md / AGENTS.md, MCP tool schemas, the listing of every skill and subagent, plugins, and context that hooks inject at session start. Install a few plugins and it grows quietly, and most of it is skills and agents you never call. How much that costs you depends on how you work: in short sessions it is most of every request, in long ones a smaller share (nerf-watch shows both from your logs, and most of it is usually served from the prompt cache, which is cheaper than fresh input). nerf-watch attributes it to real sources straight from your logs (free, no config edited), applies reversible fixes you choose, and then compares your sessions before and after so you can see it worked. Everything runs locally. Nothing is uploaded.

## Quickstart

Requires Node.js 20 or newer. Run `npx nerf-watch overhead` for a local breakdown. Run `npx nerf-watch fix` to preview changes or `npx nerf-watch proof` to compare sessions around a change.

[Quickstart in the reference](docs/REFERENCE.md#quickstart).

<a id="reading-the-synthetic-recording"></a>
[Reading the synthetic recording](docs/REFERENCE.md#reading-the-synthetic-recording)

## It also catches silent regressions

[It also catches silent regressions in the reference](docs/REFERENCE.md#it-also-catches-silent-regressions).

<a id="honest-limits"></a>
[Honest limits](docs/REFERENCE.md#honest-limits)

## Install as a Claude Code plugin

[Install as a Claude Code plugin in the reference](docs/REFERENCE.md#install-as-a-claude-code-plugin).

## Install as a Codex plugin

```sh
codex plugin marketplace add Abelo9996/open-agent-lab
codex plugin add nerf-watch@open-agent-lab
```

This adds the nerf-watch skill to Codex, so asking "did Codex get worse after the last update?" runs nerf-watch and explains the result.

## Example

[Example in the reference](docs/REFERENCE.md#example).

## Menu bar app (macOS)

[Menu bar app (macOS) in the reference](docs/REFERENCE.md#menu-bar-app-macos).

## What it detects

[What it detects in the reference](docs/REFERENCE.md#what-it-detects).

## How it works

[How it works in the reference](docs/REFERENCE.md#how-it-works).

<a id="controls-for-false-positives"></a>
[Controls for false positives](docs/REFERENCE.md#controls-for-false-positives)

## Privacy

- Local only. nerf-watch reads files under your home directory and prints to your terminal. It makes no network requests and has no telemetry.
- `nerf-watch report` writes aggregate numbers only: token medians, rates, CLI versions, model ids, dates and counts. It contains no prompts, responses, tool output, file paths, project names or session ids. Model ids that look like account-specific deployments (ARNs, URLs, long numeric ids) are replaced with a hash. The test suite plants sentinel strings in synthetic logs and fails if any of them reach a report.
- Read the report before you share it. It is plain markdown or JSON.
- `nerf-watch share` builds an even smaller payload (see below), prints it in full, and only then prints a link. Opening that link and pressing submit is the only way anything leaves your machine.
- `nerf-watch card` draws an image from that same payload, after the same scan. Nothing on it can be a path, project name, user name or session id.
- `nerf-watch phantom` is for your eyes only. It prints the agent's own claim sentences and the local session file paths so you can check each example. It never reads your prompt text into its records or prints it, and its results are not part of `report`, `share` or `card`.

## Sharing with the regression watch

[Sharing with the regression watch in the reference](docs/REFERENCE.md#sharing-with-the-regression-watch).

## Share card

[Share card in the reference](docs/REFERENCE.md#share-card).

## Phantom edits

[Phantom edits in the reference](docs/REFERENCE.md#phantom-edits).

## Supported agents

| Agent | Default location | Override |
|---|---|---|
| Claude Code | `~/.claude/projects`, `~/.config/claude/projects` | `CLAUDE_CONFIG_DIR` (comma separated for several), or `--root claude=DIR` |
| Codex | `~/.codex/sessions`, `~/.codex/archived_sessions` | `CODEX_HOME`, or `--root codex=DIR` |

Paths resolve the same way on macOS, Linux and Windows (`%USERPROFILE%\.claude`, `%USERPROFILE%\.codex`). `--root` replaces the default folders for that agent and limits the run to the agents you name: `--root claude=DIR` on its own reads no Codex logs.

## Command reference

```text
nerf-watch scan    [--since WHEN] [--agent ID] [--root AGENT=DIR] [--json]
nerf-watch check   [--since WHEN] [--agent ID] [--root AGENT=DIR] [--json]
                   [--fail-on alert|warn|never] [--recent-days 7] [--baseline-days 28]
nerf-watch report  [--since WHEN] [--agent ID] [--root AGENT=DIR] [--json] [--out FILE.md|FILE.json] [--share [--open]]
nerf-watch share   [--since WHEN] [--agent ID] [--root AGENT=DIR] [--json] [--open]
nerf-watch card    [--since WHEN] [--agent ID] [--root AGENT=DIR] [--json] [--out FILE.svg]
                   [--recent-days 7] [--baseline-days 28]
nerf-watch phantom [--since WHEN] [--agent ID] [--root AGENT=DIR] [--json] [--limit 10]
```

`WHEN` is a date (`2026-09-01`) or a span (`12h`, `7d`, `4w`). Exit codes: 0 ok, 1 findings at or above `--fail-on`, 2 usage error or a share or card payload that failed the privacy scan.

## Agent skill

`skills/nerf-watch/SKILL.md` teaches coding agents when and how to run nerf-watch. Install it with:

```sh
npx skills add Abelo9996/nerf-watch
```

## Roadmap

[Roadmap in the reference](docs/REFERENCE.md#roadmap).

## Related projects

- [rerun-bench](https://github.com/Abelo9996/rerun-bench): measures how consistently a coding agent solves the same task across reruns.
- [snap-back](https://github.com/Abelo9996/snap-back): undo for any coding agent.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). New adapters and real-world false positives (with an anonymized report attached) are the most useful contributions.

## License

MIT. See [LICENSE](LICENSE).
