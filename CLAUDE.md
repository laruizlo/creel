# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`creel` is a single, dependency-free Python 3 script (stdlib only, no extension, `#!/usr/bin/env python3` shebang) that runs Claude Code or another coding agent inside a per-project Docker sandbox. There is no package, no build step, no test framework — the deliverable is the `creel` file itself, documented by `README.md`.

Install is just `install -m755 creel ~/.local/bin/creel`.

## Commands

```sh
CREEL_DRY_RUN=1 ./creel --rust --cpp   # print the docker build/run commands without executing — main dev loop
./creel --print-dockerfile              # render the resolved Dockerfile to stdout, no build
./creel --rust --gcc --test             # build, then run each selected toolchain's smoke test (exits non-zero on failure)
./creel --regen                         # overwrite a hand-edited .creel/Dockerfile with the template
CREEL_DRY_RUN=1 ./creel --auto </dev/null  # show what --auto would propose for the cwd (non-TTY accepts)
python3 -c 'import ast,sys; ast.parse(open("creel").read())'   # syntax check without docker
```

`--test` is the only test facility; there is no unit-test suite. To exercise a single toolchain, select only that flag: `./creel --lean --test`.

Note that `--test`, `--rebuild`, and any non-dry run require a working Docker daemon and will pull/build multi-GB images for the heavy toolchains (`latex`, `sage`, `isabelle`, `tamarin`, `cuda`).

## Architecture

The whole design is *one metadata table renders one Dockerfile*. Adding a capability means adding a table row, never editing a Dockerfile.

- **`Agent` dataclass + `AGENTS` list** — what creel knows about each coding agent: npm package, launch and login commands, `--yolo` arguments, login/data volumes, image `ENV`, forwarded host variables, firewall `sites`, and a system-wide `config` file. `--agent` (saved in `selection.json`) picks the row. Still Claude-specific outside the table: the domains in `FIREWALL_SH`, `--concise` and `--mic`.
- **One container and image per agent** — Claude keeps the unsuffixed names (`creel-<project>`, `creel/<project>`, `.creel/Dockerfile`); others get `creel-<project>.<agent>`, `creel/<project>:<agent>` and `Dockerfile.<agent>`. Every image starts with Claude's layers and other agents add theirs last, so toolchain layers are shared and Claude's Dockerfile does not change. Mount only the running agent's volumes: that is what keeps logins apart. Agent volumes are shared by all projects' containers, so an agent must not keep sockets or pid files there (hence `daemon_auto_start = false` for Codex).
- **`Toolchain` dataclass + `TOOLCHAINS` list** — the single source of truth. Each entry declares its `apt` packages, `npm` globals, `root_run`/`user_run` Dockerfile blocks, `path`/`env` additions, `gpu` flag, smoke `test`, and `detect` globs. Everything downstream is derived from this: the `--<name>` CLI flags and their help grouping (`build_parser`), the rendered image (`render_dockerfile`), the `--gpus` decision, the test table (`run_tests`), and the `--auto` proposal (`detect_toolchains` matches file basenames against `detect`, `propose_toolchains` prints the evidence and prompts accept/edit/abort; non-TTY accepts). Detection proposes minimal variants only (`gcc`, `latex`, `sage`); the `-complete`/`c` rows have no `detect`.
- **Install fragments** (`RUST_RUN`, `CUDA_RUN`, `ISABELLE_RUN`, …) are raw strings holding *complete* `RUN` instructions, so shell tokens (`$HOME`, `${ver}`, `$(...)`) reach the Dockerfile verbatim. Keep new ones raw.
- **`render_dockerfile`** sorts the selection by the table's canonical order (not flag order) so Docker's layer cache survives adding a toolchain — only layers at and after the new entry invalidate. It batches all apt packages into one root layer, all npm globals into the agent install layer, emits root runs, then `USER_BLOCK` (creates the host-UID-matched `dev` user), then user runs, then the optional `--provision` command (after the toolchains, so editing it never invalidates them), then the layers of a non-default agent, then `ENV`/`PATH`.
- **`guard_write` / `.creel/.dockerfile.sha256`** — the edit guard. `creel` rewrites `.creel/Dockerfile` only when its on-disk sha256 still matches what `creel` last wrote; a hand-edited file is kept with a warning unless `--regen`. Any change to the render logic therefore silently propagates to unedited projects on next run.
- **Firewall** — `FIREWALL_SH` + `FW_ENTRY_SH` are base64-embedded into *every* image (works on both the legacy builder and BuildKit, no heredocs), so the firewall is a pure run-time toggle needing no rebuild. It is **on by default** (`--no-firewall` opts out). When on, the run adds `NET_ADMIN`/`NET_RAW`/`SETUID`/`SETGID` (the last two solely for `gosu`), starts as root via the `creel-fw-entry` entrypoint, applies default-deny egress with an ipset allowlist (Anthropic/npm/GitHub plus common package registries), then `gosu`s down to `dev`. The script fails closed: if `example.com` is still reachable it aborts. In stateful mode, the entrypoint touches `/run/creel/fw-ready` (a tmpfs, so it cannot go stale across restarts) and `main` polls for it before exec'ing, so a session never starts ahead of the rules. Anything that runs as root in the container must use a system-only `PATH` or absolute paths: the image `PATH` starts with directories `dev` can write to.
- **`creel allow`** (`allow_main`, dispatched before argparse sees the flags) — saves extra domains per project and opens them in the running container via `docker exec -u root` (`FW_ALLOW_SH`, sent on the command line so it needs no rebuild). Stateful sessions re-apply the saved list plus `CREEL_FIREWALL_ALLOW` the same way at every start; stateless runs get both through the environment. The list lives on the host in `$XDG_STATE_HOME/creel/allow.json`, keyed by project path, and must never move into `.creel/`, which the container can write.
- **`creel login`** (`login_main`, dispatched like `creel allow`) — runs the agent's `login` command in a throwaway container that mounts only its volumes, with no firewall. Never mount the project there: the network is open. The image `creel-login:<agent>` is rendered with no toolchains and built from stdin, so nothing is written to the current folder.
- **Mic** — `--mic` (sticky in `selection.json`, off by default) follows the firewall pattern, not the toolchain pattern: the SoX recorder (`sox`, `libsox-fmt-pulse`) sits in `BASE_APT` so the flag is a pure run-time toggle. `find_pulse_socket` probes `CREEL_MIC_SOCKET`, then `$XDG_RUNTIME_DIR/pulse/native`, then the WSLg path; when found, `common` gains the socket bind mount at `MIC_MOUNT` plus `PULSE_SERVER` (no capabilities involved, the UID-matched `dev` user passes peer-credential auth), otherwise a note is printed and the run continues. In stateful mode the mount is creation-time; the container-inspect drift warning covers it like the image and firewall checks.
- **Sessions** — the mode is saved in `selection.json` next to the toolchains; `--stateful` (default) / `--stateless` update it, neither recalls it. Stateful runs a keep-alive container `creel-<project>` (`docker run -d --init ... sleep infinity`) and does one `docker exec` per session, keeping per-session choices (`--shell`, `--yolo`, `--concise`, env, passthrough) flexible; `--fresh` recreates the container (needed after toolchain/image changes, which only produce a warning), `--stop` stops it. Stateless is the old `docker run --rm` path.
- **`main`** ends in `os.execvp("docker", ...)` — the run (stateless) or exec (stateful) — so the TTY, signals, and exit code belong to docker.

## Conventions that matter

- **Stdlib only.** No third-party imports, ever. It must run from bash, zsh, or fish identically.
- **Selection semantics:** passing any toolchain flag *replaces* the saved set in `.creel/selection.json`; passing none recalls it. `--auto` replaces it with the confirmed proposal (explicit flags are merged in) and is itself never saved; declining or an empty proposal keeps the saved set (declining exits 1), and mode/provision/mic flags are recorded either way. All `--auto` output goes to stderr so `--print-dockerfile` stays pipeable. The session mode, the `--provision` command, and `--mic` are saved the same way but independently — a mode, provision, or mic flag alone never touches the toolchain set. Provision resolves flag > `CREEL_PROVISION` env > saved; `--provision ''` clears it. Flags are case-insensitive (`normalize_flags`). Dashed flag names (`--latex-complete`) map to their argparse attribute via `tc.name.replace("-", "_")`.
- **Per-project state** lives in `<project>/.creel/` (`Dockerfile`, `selection.json`, `.dockerfile.sha256`), except the firewall allowlist (see `creel allow`); cross-project state lives in the named volumes `creel-auth`, `creel-data` and `creel-auth-codex`.
- **Build-time provisioning only.** The runtime posture is `--cap-drop=ALL` + `--security-opt=no-new-privileges` (in both modes), so sudo/apt cannot install toolchains at run time. New capabilities belong in the image; user-level extras (cargo/pip/npm installs) belong in `--provision`, which bakes them into the image too. Stateful mode persists what the `dev` user can write (pip --user, cargo install, dotfiles), nothing more, and loses it on `--fresh`.
- **Never mount secrets.** `~/.gitconfig` is forwarded read-only; SSH keys and cloud credentials are deliberately excluded. Only the running agent's `pass_env` variables are passed through.
- **Configuration is env-var only** (`CREEL_*`, see the Readme table) — do not add config files or require editing the script.
- **Pinned versions** needing manual bumps: `ver="Isabelle2025-2"` in `ISABELLE_RUN`, `cuda-toolkit-12-8` in `CUDA_RUN`, and `BASE_IMAGE` (which also determines the CUDA repo path `debian12` and the distro versions of Go/Sage/JDK/TeX Live).
- Changes to toolchains or flags should be reflected in `README.md`, which documents the table field-by-field and lists every supported toolchain.
