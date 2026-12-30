# Changelog

All notable changes to `creel` are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org). Each release notes what an upgrade
requires: nothing, `--regen` (hand-edited Dockerfiles), a rebuild (image
layers changed), or `--fresh` (stateful containers must be recreated).

## [Unreleased]

### Added

- `--agent codex` runs OpenAI's Codex instead of Claude Code. The choice is
  saved per project. Each agent has its own container, image and login, and
  existing Claude projects are unchanged.
- `creel login codex` logs in to Codex once for all projects.
- `creel login` logs in to Claude Code once for all projects, from any folder.
  It runs in a throwaway container with the firewall off and without the
  current folder, and replaces the `creel --no-firewall --shell` steps.

### Changed

- `creel --stop` and `creel allow` cover the containers of all the project's
  agents.

### Fixed

- The README's way to share the host's Claude login failed with "Duplicate
  mount point". Set `CREEL_AUTH_VOLUME="$HOME/.claude"` instead.

## [1.3.0] - 2026-12-29

### Added

- `creel allow <site>` opens a site in the firewall of the running session,
  with no restart, and remembers it for the project's later sessions.
  `creel allow` lists the saved sites and `--remove` forgets one. The list is
  kept on the host, outside the project, so the container cannot change it.

### Fixed

- `CREEL_FIREWALL_ALLOW` with more than one domain allowed none of them.
- `CREEL_FIREWALL_ALLOW` was ignored when a stateful container already
  existed; it now applies to every new session.

### Security

- When a stateful container restarted, the firewall setup ran as root with
  toolchain directories that the `dev` user can write to first in `PATH`
  (e.g. `~/.cargo/bin` with `--rust`). A program planted there could run as
  root and change the firewall. Root now uses system directories only.

### Upgrade notes

- Image layers changed, so the next run rebuilds. `creel allow` works with
  existing stateful containers; the security fix needs `creel --fresh`
  (and `--regen` if the Dockerfile was hand-edited).

## [1.2.0] - 2026-12-23

### Added

- `--auto` scans the project for marker files and source extensions, prints
  the proposed toolchain set with the evidence for each entry, and asks
  (accept, edit, abort) before anything builds. Explicit flags are merged in;
  without a terminal the proposal is accepted. Each table row declares its
  triggers in a new `detect` field. The scan prunes virtualenvs and build
  output, an empty proposal keeps the saved selection, declining exits 1 and
  still records mode/provision/mic flags, and all prompts go to stderr so
  `--print-dockerfile` output stays clean.

### Changed

- The README quick start recommends `creel --auto --mic` for any project.

### Upgrade notes

- No rebuild or `--fresh` needed; the image is unchanged.

## [1.1.0] - 2026-11-22

### Added

- `--valgrind` installs Valgrind on its own, for projects on `--gcc`, `--cpp`,
  or `--rust` that do not want the rest of `--c`. Both it and `--c` now also
  install `libc6-dbg`, which Valgrind needs on Debian to resolve glibc symbols
  and which `--no-install-recommends` otherwise leaves out.

### Upgrade notes

- Projects that select `--c` get a changed apt layer and rebuild on the next
  run; stateful containers need `creel --fresh` to pick the new image up.
  Other selections are unaffected.

## [1.0.0] - 2026-10-24

First tagged release. Summarizes what exists today rather than the commit
history that led here.

### Added

- Single-file, stdlib-only launcher that renders a per-project Dockerfile from
  the `TOOLCHAINS` table, builds a local image, and runs Claude Code inside it.
- Toolchain flags for languages (Rust, GCC, C, C++, Python, TypeScript, Go,
  Java, C#, Q#), CUDA, TeX Live (minimal and complete), and math/proof tools
  (Sage minimal and complete, Lean, Isabelle, Tamarin), each with an
  `apt`/`npm`/`RUN` definition and a smoke test (`--test`).
- Checksum-guarded `.creel/Dockerfile` with `--regen` to overwrite hand edits.
- Default-deny egress firewall with an ipset allowlist, on by default,
  `--no-firewall` to opt out, `CREEL_FIREWALL_ALLOW` for extra domains.
- Stateful sessions by default (persistent per-project container, one
  `docker exec` per session) with `--stateless`, `--fresh`, and `--stop`.
- `--provision` to bake extra user-level installs into the image as the last
  layer.
- `--concise` to load the concise-output skill for a session.
- `--mic` to forward the host PulseAudio/PipeWire socket for `/voice`
  dictation; SoX is part of the base image so the flag is a run-time toggle.
- `--version` flag; the generated Dockerfile header names the writing version.
- Interactive `install.sh` that offers writable `$PATH` directories and prints
  the installed version.

### Upgrade notes

- Stateful containers created before this release keep their original run
  settings and image. Run `creel --fresh` in each project to pick up the
  firewall, mic, and SoX changes.

[Unreleased]: https://github.com/laruizlo/creel/compare/v1.3.0...HEAD
[1.3.0]: https://github.com/laruizlo/creel/releases/tag/v1.3.0
[1.2.0]: https://github.com/laruizlo/creel/releases/tag/v1.2.0
[1.1.0]: https://github.com/laruizlo/creel/releases/tag/v1.1.0
[1.0.0]: https://github.com/laruizlo/creel/releases/tag/v1.0.0
