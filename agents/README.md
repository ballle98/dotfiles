# Workspace Agent Context

This directory holds durable agent/environment context and session handoffs for VS Code workspaces stored in `~/git/dotfiles/vscode/workspaces/`.

## Workspaces

| Workspace | Folder | Purpose |
|---|---|---|
| [AqualinkD.code-workspace](../vscode/workspaces/AqualinkD.code-workspace) | [`aqualinkd/`](aqualinkd/) | AqualinkD, aqualinkd-validator, AqualinkD.wiki, aqualinkd-validator.wiki, and related tooling/dotfiles context. |
| [org.openhab.binding.ddwrt.code-workspace](../vscode/workspaces/org.openhab.binding.ddwrt.code-workspace) | [`org.openhab.binding.ddwrt/`](org.openhab.binding.ddwrt/) | openHAB DDWRT binding plus the openHAB distro app used to run and debug it. |

## Usage

- Point agents to `agents/<workspace>/AGENTS.md` for long-lived environment info.
- Use `agents/<workspace>/handoffs/` for timestamped cross-tool handoff notes when passing
  work to another assistant (devin, agy, grok, opencode). Handoffs are gitignored: fold
  anything durable into the workspace's `AGENTS.md` rather than relying on the file.
- Each workspace folder also carries an `.opencode/opencode.json` with the permission
  rules and `references` for that workspace's multi-root folders.
- Keep secrets out of these files. Follow the rules in the root `~/git/dotfiles/AGENTS.md`.
