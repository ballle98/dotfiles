# AqualinkD Workspace Agent Context

Context for [`~/git/dotfiles/vscode/workspaces/AqualinkD.code-workspace`](../../../vscode/workspaces/AqualinkD.code-workspace).

## Included Projects (multi-root)

- `~/git/AqualinkD` - upstream core checkout
- `~/git/aqualinkd-validator` - validator package (`ballle98/aqualinkd-validator`)
- `~/git/AqualinkD.wiki`, `~/git/aqualinkd-validator.wiki` - cloned wikis
- `~/git/dotfiles` - this repo (scripts, workspaces, agent context)
- `~/mnt/pi-tmp` - rclone mount of `pi:/tmp` from `systemd/user/rclone-pi-tmp.service`;
  that unit is **not installed on this host** and `~/mnt` does not exist, so this root
  folder is dead until you install and start it
- `agents/aqualinkd` - this folder (durable context plus handoffs)

## Host Environment (verified 2026-11-13)

- Ubuntu 26.04.1 LTS (Resolute, x86_64), bash, Python 3.14.4, Docker 29.8.2
- Passwordless `sudo` confirmed; `jq` is **not** installed, use `python3` instead
- Present: `wine 11.0` (`winehq-stable`), `gcc-mingw-w64-i686`, `socat`, `xvfb`, `xauth`,
  `rsync`
- Dotfiles helpers: `~/git/dotfiles/bin/run-aqualinkd-*`, `sync-pi-sysroot`,
  `deploy-aqualinkd-pi`

## AqualinkD (core)

- Native build: `make -C ~/git/AqualinkD -j$(nproc) amd64` -> `release/aqualinkd-amd64`
- ARM64 build needs the synced Pi sysroot (see `bin/sync-pi-sysroot`) plus explicit
  `CC_ARM64`/`LIBS`; the workspace `make arm64` task carries the exact flags
- Web assets live in `~/git/AqualinkD/web/`

## aqualinkd-validator

- Python package; the venv already exists at `~/git/aqualinkd-validator/.venv`
  (rebuild with `python3 -m venv .venv && .venv/bin/pip install -e .`)
- CLI subcommands: `doctor`, `compare`, `validate-testcase`, `run-panel-free`, `run`
- `doctor` reports capabilities without touching hardware - cheapest first check
- Container flow: `sudo docker build --tag aqualinkd-validator:dev .` then run it;
  `bin/run-aqualinkd-validator-pi` builds and runs the image on the Pi
- Site profiles: `examples/aqualinkd-validator.yaml`, and
  `examples/aqualinkd-validator-wsl.yaml` for the Wine/WSL path; Power Center model is
  `B29231 (16 Combo)`

## Jandy Power Center / Wine (Ubuntu 26.04)

Verified host state - do not reuse 24.04 recipes from the validator wiki.

- WineHQ repo is configured: `/etc/apt/sources.list.d/winehq-resolute.sources`
  (`Suites: resolute`, `Architectures: amd64`) with the key at
  `/etc/apt/keyrings/winehq-archive.key`. **The key must be dearmored**: WineHQ serves
  it ASCII-armored (3212 B) and apt 3.2 rejects it with "unsupported filetype" /
  `NO_PUBKEY 76F1A20FF987672F`. `gpg --dearmor` to a 2313 B keyring; renaming to `.asc`
  also works but then `Signed-By` in the upstream `.sources` must be edited too.
- Installed: `winehq-stable 11.0.0.0~resolute-1`, payload `/opt/wine-stable`;
  `wine --version` reports `wine-11.0`.
- **No i386**: `dpkg --print-foreign-architectures` is empty. Never add i386 or install
  `wine32:i386`; WineHQ for `resolute` is amd64-only and Wine 11 uses WoW64.
- A single `wine` binary exists; there is no `wine64`.
- Prefix `~/.wine-aqualink` exists and is `#arch=win64` (WoW64), created without
  `WINEARCH=win32`. The validator never sets `WINEARCH`; it only exports `WINEPREFIX`
  (`src/aqualinkd_validator/adapters/power_center.py`, `power_center_session.py`).
- Simulator installed at **`drive_c/Program Files (x86)/Alwin32`** - the Wise installer
  is 32-bit, so WoW64 redirects it; `Pwrcntr.exe` and `Simio.exe` are both there. The
  validator used to hard-code `Program Files/Alwin32`; issue #22 / PR #23 probe `(x86)`
  first, then `Program Files` (PR still open on `fix/power-center-wow64-install-path`).
- Silent install (verified): `wine ~/Downloads/AquaLink_RS_Simulator.EXE /s` completes in
  ~7 s with no prompts and registers `btn32a20.ocx`. It still needs a display - with
  `DISPLAY` unset it exits **0 and installs nothing**; use
  `xvfb-run -a wine ... /s` on a headless host.
- The helper is already built: `contrib/power-center-helper/build/pwrcntr-control.exe`
  (plus `.sha256`); rebuild with `make` in that directory.
- Runner: `bin/run-aqualinkd-validator-power-center <suite> [aqualinkd_dir]
  [validator_dir] [wine_prefix]`, suites `pda-power-center-fast|pda-power-center-full|
  rs-fast|rs-full`. It requires `awk readlink socat sudo wine`, rewrites
  `~/.wine-aqualink/dosdevices/com3`, renders configs to `/tmp/aqualinkd-wsl.conf` and
  `/tmp/aqualinkd-validator.yaml`, runs the validator through `sudo -n` (as root), and
  restores the original COM3 link in its EXIT trap.
- The runner runs `wineserver -k` first (`e3f5daa`). Without it, `wine reg add` can
  leave a wineserver that is already shutting down; the session then loses its window
  (`X Error ... BadWindow ... X_UnmapWindow`, Pwrcntr exits 1).
- `pda-power-center-fast` passes on this host: `result: passed (scenario_completed)`,
  41.8 s, artifact `artifacts/20261113T045311Z-vscode-pda-power-center-fast`.
- `gh` is authenticated as `ballle98` (scopes include `repo`); both clones use the `gh`
  credential helper. The validator repo's `AGENTS.md` requires `Assisted-by:` and
  `Signed-off-by:` trailers.

## Gotchas / Tips

- The validator wiki (`Jandy-Windows-Panel-Simulator.md`) now covers both the 24.04
  i386 path and the 26.04/resolute WoW64 path (wiki commit `e116c79`, issue #24).
- Cross/remote builds: `bin/sync-pi-sysroot [pi@host] [sysroot]` recreates
  `~/sysroots/pi-arm64` with `rsync --delete`, then use the workspace `make arm64` task.
- Deploy before debug: `deploy-aqualinkd-pi` stages `/tmp/aqualinkd` on the Pi, and
  `run-aqualinkd-debug-pi` runs that staged binary, refusing a second copy.
- Handoffs: `handoffs/YYYY-MM-DD-HHMM-<topic>.md`, for passing work to another assistant
  (devin, agy, grok, ...). They are **gitignored** - record branches, commands run, and
  failures there, then fold anything durable into this file.
- Don't commit secrets or keys. Follow `~/git/dotfiles/AGENTS.md`.

## Commits

- Applies to commits in any repo in this workspace, not just `~/git/dotfiles`.
- Lowercase imperative subject; body explains behavior or environment assumptions.
- Required trailers:
  `Assisted-by: <Tool>:<Model>` and `Signed-off-by: <Name> <email>`

## Virtual RS485 Bus (added 2026-12-11)

The validator now includes a Linux virtual RS485 bus simulator for multi-node
validation. It replaces the `socat` PTY pair with an N-node fanout hub.

### Topology

```text
Wine prefix A: Pwrcntr.exe + Simio.exe  -> bus node "panel" (COM3)
Wine prefix B: PDA.exe (AquaPalm)       -> bus node "handheld" (COM3)
AqualinkD under validator supervision   -> bus node "aqd-1"
...additional AqualinkD instances        -> bus nodes "aqd-2", "aqd-N"
```

### New components

- **CLI**: `aqualinkd-rs485-bus` (entry point in `pyproject.toml`, impl in
  `src/aqualinkd_validator/rs485_bus/`). Creates one PTY per node, fans out
  bytes to all other nodes (no local echo), publishes stable symlinks under
  `<run-dir>/nodes/<name>` and a `ready.json` map.
- **Runner**: `bin/run-aqualinkd-rs485-bus` (dotfiles). Starts the bus, maps
  Wine COM3 for panel and handheld prefixes to the bus PTYs, renders configs,
  runs validator with `--mode jandy-rs485-bus`. Restores COM state on exit.
- **Site config**: `handheld_pda` section in `aqualinkd-validator-rs485-bus.yaml`
  specifies the handheld Wine prefix and COM port.
- **Handheld session**: `ManagedWineHandheldSession` in
  `adapters/handheld_pda_session.py` - isolated Wine prefix, Xvfb display,
  prefix lock, `power_on()` via `xdotool` (Alt+S).
- **Contention test**: `rs485-handheld-contention-repro` suite reproduces
  AqualinkD#566 by injecting simulated handheld ACKs onto the bus while
  AqualinkD is awake, triggering `Serial read bad Jandy checksum` / `BAD PACKET`.

### Verified on this host

- `pda-power-center-fast` passes through the 3-node bus (panel + aqd-1 + handheld).
- `rs485-handheld-contention-repro` passes, reproduces #566 signature.
- All 230 unit tests pass (`ruff`, `mypy --strict` clean).

### Key files

- `src/aqualinkd_validator/rs485_bus/bus.py` - core fanout logic
- `src/aqualinkd_validator/rs485_bus/cli.py` - CLI entry point
- `src/aqualinkd_validator/adapters/handheld_pda_session.py` - PDA.exe Wine session
- `src/aqualinkd_validator/site_config.py` - `HandheldPdaSiteConfig`
- `src/aqualinkd_validator/run_targets.py` - `jandy-rs485-bus` mode, contention target
- `src/aqualinkd_validator/pda_scenario.py` - `_test_handheld_contention`, simulated ACK injection
- `examples/aqualinkd-validator-rs485-bus.yaml` - site profile template
- `bin/run-aqualinkd-rs485-bus` - dotfiles runner (headless/desktop)
- `bin/run-aqualinkd-rs485-bus-vnc` - dotfiles runner with VNC-accessible virtual display

### Display modes

| Runner | Mode | Use case |
|--------|------|----------|
| `run-aqualinkd-rs485-bus` | `--power-center-display headless` (default) | CI, automated runs |
| `run-aqualinkd-rs485-bus` | `--power-center-display desktop` / `DISPLAY_MODE=desktop` | Local debugging with real X11 display (requires `DISPLAY` and `XAUTHORITY`) |
| `run-aqualinkd-rs485-bus-vnc` | VNC virtual display (always) | Headless debugging, remote viewing via `vncviewer localhost:5901` (pass: `aqualinkd`) |

The VNC runner starts Xvfb + x11vnc on `:1` (port 5901), so Power Center and PDA.exe windows are viewable remotely without a physical display.

## Quick Links

- Handoff (Wine setup, local and untracked): `handoffs/HANDOFF-wine11-ubuntu2604-setup.md`
- Validator README / CONTRIBUTING: `~/git/aqualinkd-validator/{README,CONTRIBUTING}.md`
- Wikis (local): `~/git/aqualinkd-validator.wiki/`, `~/git/AqualinkD.wiki/`
- Workspace tasks: `~/git/dotfiles/vscode/workspaces/AqualinkD.code-workspace`
