# openHAB DDWRT Binding Workspace Agent Context

Context for [`~/git/dotfiles/vscode/workspaces/org.openhab.binding.ddwrt.code-workspace`](../../vscode/workspaces/org.openhab.binding.ddwrt.code-workspace).

Status: verified 2026-11-17. The toolchain and the build both work on this host: JDK 21,
both Maven wrappers, a full `install` with spotless + static analysis + Karaf feature
verification, and 105 passing unit tests for the DD-WRT binding. The facts below were
observed on this machine, not inferred from the workspace file.

## Included Projects (multi-root)

- `~/git/openhab-addons/bundles/org.openhab.binding.ddwrt` - binding source, workspace
  folder `addons-ddwrt`
- `~/git/openhab-distro/launch/app` - openHAB distro app used to run and debug the
  binding, workspace folder `distro-app`
- `~/git/dotfiles/agents/org.openhab.binding.ddwrt` - this folder, workspace folder
  `agents-ddwrt`; durable context plus handoffs

The workspace paths are relative (`../../../openhab-addons/...`,
`../../../openhab-distro/...`), so they only resolve when `openhab-addons`,
`openhab-distro`, and `dotfiles` are siblings under `~/git/`.

Access to those roots comes from `.opencode/opencode.json` in this folder:
`external_directory`, `read`, and `edit` rules for `~/git/openhab-addons/*` and
`~/git/openhab-distro/*` (whole repos, chosen deliberately), plus `references` for
`addons-ddwrt`, `openhab-addons`, `openhab-distro`, and `distro-app`. The file is
tracked because it holds only paths and permission rules - no credentials. Keep it that
way:

- secrets belong in provider auth (`opencode auth login`) or the global config
  `~/.config/opencode/opencode.json`, never in this repo;
- when a value must come from outside, use `{env:NAME}` or `{file:~/path}` rather than
  a literal;
- other host-only files under `.opencode/` stay untracked, and `.opencode/plans/` is
  gitignored (per-session scratch).

Config changes reload on save; use `/reload` to force a full reload instead of
restarting opencode.

## Host Environment (verified 2026-11-17)

- Ubuntu 26.04.1 LTS (Resolute) on WSL2 - kernel `6.18.58.1-microsoft-standard-wsl2`.
- JDK: `openjdk-21-jdk-headless` 21.0.13.0.3, `/usr/lib/jvm/java-21-openjdk-amd64`.
  `unzip` is installed too; both are required (see the wrapper gotcha below).
- `JAVA_HOME` and the JDK on `PATH` come from the gitignored
  `shell/bashrc.d/99-local.sh`, so they are only set in interactive shells. `bash -lc`
  does not load them - export `JAVA_HOME` explicitly in non-interactive scripts.
- Maven wrappers: `openhab-addons` 3.10.1, `openhab-distro` 3.9.13.
- `openhab-addons`: `main` in sync with `origin/main` at `9d886285ce`, clean tree.
  Fast-forwarded on 2026-11-17 from `7a3c4c9fe6` (2026-09-23, 439 commits behind);
  `asm.version` is now 9.10.1 and `oh.java.version` is 21 (`j17` profile for 17).
- `openhab-distro`: `main` at `c34a7f8`, one local modification -
  `M launch/app/.project` (IDE metadata, not a functional change).
- Resources: 7.8 GB RAM total with ~1.7 GB available, 935 GB free on `/`, `~/.m2` at
  617 MB. RAM is the limit that matters - see the `-T` gotcha.
- `nc` is available at `/usr/bin/nc` (required by the `Maven app debug` task).
- `handoffs/` still has no files and no `README.md`.

Re-run these read-only checks after installing a JDK or updating a checkout:

```bash
java -version
~/git/openhab-addons/mvnw -v
git -C ~/git/openhab-addons status -sb
git -C ~/git/openhab-distro status -sb
command -v nc            # required by the `Maven app debug` task
ls ~/git/openhab-addons/bundles/org.openhab.binding.ddwrt
```

Note the branch and whether the checkout has local changes before reporting a build
result.

## Building the Binding (openhab-addons)

Every build task runs `./mvnw` with cwd `~/git/openhab-addons` (the bundle's `../..`),
targeting `-pl :org.openhab.binding.ddwrt`. Needs JDK 21.

- `Maven Install` - default build task: `install -fae
  -Dmaven.compiler.failOnError=false`
- `Maven Install kar` - `install karaf:kar -DskipTests -DskipChecks`
- `Maven clean install` - `clean install -fae -Dmaven.compiler.failOnError=false`
- `Maven clean install (with updates)` - `clean install -U`
- `Maven skip checks install` - see the gotcha about `-f ../../pom.xml`
- `mvn Spotless (Fix codestyle)` - `spotless:apply`
- `Maven CI Verify` - `clean verify -B -T 1.5C -U -am -amd` with the `-pl` list that
  includes the BOM/index modules and excludes the features/karaf modules
- `Full github CI Build` - `./.github/scripts/maven-build`; slow, run only when asked

Output lands in the bundle's `target/`; `view code analysis report` opens
`target/code-analysis/report.html` with `xdg-open`.

Measured on this host, 2026-11-17, HEAD `9d886285ce`:

- `./mvnw -pl :org.openhab.binding.ddwrt install -DskipTests` - 1m26s, BUILD SUCCESS,
  with spotless, checkstyle, PMD, SpotBugs, license and Karaf feature verification all
  passing. This is the command to trust.
- `./mvnw -pl :org.openhab.binding.ddwrt test` - 105 tests, 0 failures, 24s.
- `./mvnw -o -pl :org.openhab.binding.ddwrt package -DskipChecks -DskipTests` - ~19s
  warm and offline, so `~/.m2` is complete for compile/test/package.
- `:org.openhab.binding.astro install -DskipTests -DskipChecks` - 39s, BUILD SUCCESS;
  other bindings build here too.

## Run and Debug (openhab-distro/launch/app)

These tasks invoke `~/git/openhab-distro/mvnw -f
~/git/openhab-distro/launch/app/pom.xml`:

- `Maven app resolve` - `bnd-resolver:resolve`; useful after a resolution failure
- `Maven app run` / `Maven app clean run` - `bnd-run:run` / `clean bnd-run:run`
- `Maven app debug` - background task: `-D-runjdb=10001 bnd-run:run`, waits for
  `localhost:10001` with `nc`, prints `OPENHAB_DEBUG_READY`; the `Attach to openHAB`
  launch configuration then attaches to `localhost:10001`
- `reset userdata` - `rm -rf ${workspaceFolder:distro-app}/runtime/userdata/*`;
  destructive, confirm you are on the dev distro before running it

`bnd-resolver:resolve` works on this host (373 bundles, 31s, BUILD SUCCESS) but the app
does **not** include the DD-WRT binding: `launch/app/pom.xml` and `app.bndrun` contain no
ddwrt entry - the pom only carries a commented-out template. Add the dependency and the
`-runrequires` entry before `bnd-run:run`, or openHAB starts without the binding. The
generated `-runbundles` block must not be hand-edited; re-resolve instead. As of
2026-11-17 the resolved set pins `org.objectweb.asm [9.10.1,9.10.2)`.

## Gotchas / Tips

- **A missing `unzip` produces a fake security error.** Without it the Maven wrapper
  leaves a truncated archive and then fails with `Failed to validate Maven distribution
  SHA-256, your Maven distribution might be compromised`. Fix:
  `sudo apt-get install -y unzip`, delete the broken
  `~/.m2/wrapper/dists/apache-maven-*/` directory, re-run `./mvnw -v`.
- **Snapshot skew fails `karaf:verify`, and it is not your toolchain.** On 2026-11-17 the
  Sep-23 checkout pinned `asm.version=9.9.1` while the resolved core nightly imported
  `org.objectweb.asm;version="[9.10,10)"`, so every binding died at
  `karaf-maven-plugin:...:verify` with `Feature resolution failed for
  [openhab-binding-ddwrt/...]` - after spotless and SAT had already passed. Check
  `git rev-list --count HEAD..origin/main` before debugging the environment; a
  fast-forward to `9d886285ce` (asm 9.10.1) fixed it. `-DskipChecks` does not skip this
  gate and the plugin exposes no skip property.
- Only ~1.7 GB RAM is available here, so never run Maven in parallel. Prefer plain
  `-pl` builds over the `-T 1.5C` in `Maven CI Verify`, and do not run a build while
  another one is running.
- `Maven skip checks install` sets cwd to `~/git/openhab-addons` but passes
  `-f ../../pom.xml`, which resolves to `~/pom.xml`. Drop the `-f` or fix the path before
  trusting that task.
- `Export full git diff with timestamp` uses `git merge-base @{u} HEAD`, so the branch
  needs an upstream. It writes `full-diff-<mm-dd-yy_hh-mm-ss>.txt` into the task cwd
  (the openhab-addons root).
- `Version timestamp` is just `date +%Y%m%d%H%M`, handy for build labels.
- `git.alwaysSignOff` is enabled and the Java formatter comes from the openHAB code
  style URL in the workspace settings. Java stays at 4-space indent; do not turn on
  `detectIndentation`.
- Handoffs: `handoffs/YYYY-MM-DD-HHMM-<topic>.md`, for passing work to another assistant
  (devin, agy, grok, ...). They are **gitignored** - record branches, commands run, and
  failures there, then fold anything durable into this file; the handoff is scratch, this
  file is the record. The folder currently has no files.
- Don't commit secrets or keys. Follow `~/git/dotfiles/AGENTS.md`.

## Commits

- Applies to commits in any repo in this workspace, not just `~/git/dotfiles`.
- Lowercase imperative subject; body explains behavior or environment assumptions.
- Required trailers:
  `Assisted-by: <Tool>:<Model>` and `Signed-off-by: <Name> <email>`

## Quick Links

- Workspace: `~/git/dotfiles/vscode/workspaces/org.openhab.binding.ddwrt.code-workspace`
- Binding checkout: `~/git/openhab-addons/bundles/org.openhab.binding.ddwrt`
- openHAB command-line build:
  https://github.com/openhab/openhab-addons#command-line-build
- openHAB IDE setup:
  https://www.openhab.org/docs/developer/ide/generic.html#preparation
