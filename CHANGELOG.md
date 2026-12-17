# 📜 Changelog

All notable changes to **Weld** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Changed

- Removed PyInstaller builds and legacy Nuitka options. Installs always prepare executable Python scripts and copy libraries as-is; old compiler settings are ignored.

### Added

- `weld --new` includes all supported package options in the generated `config.json`, with behavior-preserving defaults.
- `docs/` with focused guides, linked from the README:
  `project.md` (manual project layout, `config.json`, `bin/libs/`, building and
  zipping an archive, common mistakes), `weld.md` (every command, build/install/
  run, registry installs, `~/.weld` state, error logs, self-upgrade),
  `config.md` (`config.json`, `~/.weld/config.toml`, registry `list.json`,
  `packages.json`), `plugins.md` (hook reference and examples) and
  `templates.md` (built-in and user templates).

---

## [0.6.4] - 2026-11-22

### Added

- `config.json` now accepts optional package options, validated once by
  `_normalize_config()` for both projects and archives:
  - `entry` — the script in `bin/` that becomes the command (default
    `main.py`). Used by `--install`, `--build` and `--template`; directories
    and missing files are rejected.
  - `aliases` — extra command names, installed as tiny `sh` launchers that
    run the real command (so they inherit its shebang, GIL flag and env).
    Aliases never overwrite files owned by another package.
  - `env` — `NAME: value` pairs applied **only** to the package's command via
    `NAME='value'` words in its `env -S` shebang; quotes/newlines/NUL are
    rejected. Helper scripts and the caller's environment are untouched.
  - `auto_pip_install` — per-package override of the global setting.
  - `min_weld_version` — refuse to install on an older Weld.
  - `python_requires` — specifier check (`>=3.11,<3.16`, `==3.12.*`,
    `~=3.11`, ...) with the running interpreter's version in the error.
  - `requires` — external tools that must be on `PATH`; each is reported as
    `found` / `missing` and installation stops before any change until they
    are installed. `--doctor` lists these tools per package (the global tool
    table itself is unchanged).
- Unknown `config.json` keys now print a warning instead of being ignored
  silently, catching typos such as `"dependancies"`.
- `--info` shows `Entry`, `Aliases`, `Requires`, `Python`, `Weld` and `Env`
  for packages that use them; the applied options are stored in
  `packages.json`.

### Changed

- `-X gil=1` (free-threaded builds) and `env` assignments are now added only
  to the package's own command; helper scripts keep their own shebang.
- Both version values are now `0.6.4` so the self-updater can detect this
  release.

---

## [0.6.3] - 2026-11-22

### Changed

- **`bin/libs/` is now installed as-is instead of being compiled with
  Cython**, the same way executable script mode works. Every file in the
  archive's `bin/libs/` (`.py` modules, prebuilt `.so` extensions, packages
  and data) is copied unmodified into `~/.weld/bin/libs/` with its relative
  layout preserved. Fixes `weld --install clock` dying with a silent
  `SIGSEGV` (exit code `-11`) in the Cython/setuptools build subprocess on
  CPython 3.15 pre-releases, and removes the whole class of native-build
  failures (missing compiler, headers, unsupported Python).
- No Cython, setuptools, C compiler, or Python development headers are needed
  any more; they are no longer checked before installing libraries or probed
  as required tools by `--doctor` (`cc(python)` remains informational).
- Copied library files are tracked in `packages.json` under `_lib_files`, so
  `--verify`, `--remove`, `--clean`, `--addc`, `--update`, rollback of failed
  installs, and shared-library de-duplication between duplicated packages all
  work with them. Packages installed by earlier versions (tracked through the
  old `libs` list) keep working and are removed correctly.
- The legacy `libs_compiler = "cython"` setting is accepted and ignored; it
  no longer triggers a build. `--stats` reports
  `Library install: copy as-is (no compilation)`.
- Dependency lists no longer require Cython or setuptools.

### Fixed

- Installing a package whose `bin/libs/` contains nested directories, prebuilt
  extensions, or only non-`.py` files no longer fails or silently skips them.

---

## [0.6.2] - 2026-11-22

### Added

- Failed Weld commands now write private, uniquely named error reports under
  `~/.weld/logs` and print the saved path. Reports include full tracebacks,
  console output, subprocess commands/cwd/return codes and untruncated stdout
  and stderr, Python/ABI/GIL and toolchain details, build-package versions,
  Weld settings, and allowlisted build environment variables. Cython's
  generated setup script is retained in the report even after temporary build
  directories are removed. Individual `--update-all` failures are logged too.
- Successful commands do not leave error logs; `--clean` preserves all logs.
  Logging failures warn without hiding the original error.

### Fixed

- Cython failures now show stdout as well as stderr and include the process
  exit code (or an explicit message when both streams are empty). Failed builds
  no longer display a success checkmark, and the compiler/header hint no longer
  prints a literal `{_RESET}` placeholder.

### Changed

- Removed PyInstaller from `--doctor` output and tool probes, even when it is
  the configured compiler. PyInstaller installation support and its install-time
  availability check are unchanged.
- Bumped both version values to `0.6.2` so the self-updater can detect these
  changes once merged.

---

## [0.6.1] - 2026-11-22

### Fixed

- Executable Python scripts with Cython libraries now start with `-X gil=1`
  when installed using a free-threaded Python build. This prevents the runtime warning about
  enabling the GIL to load modules such as `libs._clock`, without disabling
  the GIL or incorrectly claiming arbitrary Cython code is thread-safe.
  Interpreter paths, other options, source encodings, and script bodies
  are preserved. Pure-Python apps and regular GIL builds are unchanged, and
  unrelated runtime warnings are not suppressed.
- Both version values are now `0.6.1` so the fix can be detected by the
  self-updater once merged. Reinstall existing affected applications after
  updating Weld to regenerate their executable shebangs.

---

## [0.6.0] - 2026-11-22

### Changed

- Version bumped from `0.5.1` to **`0.6.0`** in both `weld.py` and the
  repository `version` file, so existing users can detect it with
  `weld --check-update` and install it with `weld --self-upgrade`.
- The legacy `compiler = "nuitka"` mode now installs executable Python
  scripts instead of invoking Nuitka: it removes the final `.py` extension,
  preserves an existing shebang or adds `#!/usr/bin/env python3`, and adds
  execute permissions without changing the other permission bits. The
  source is removed only after preparation succeeds, and existing output
  files are never overwritten. Python and the application's dependencies
  must remain available at runtime.
- Nuitka is no longer a dependency or a `--doctor` requirement. Existing
  `nuitka_opts` and `-Wnuitka` / `-Enuitka` flags are retained for compatibility
  but explicitly ignored. PyInstaller and Cython builds are unchanged.
- Installation no longer strips `.bin` extensions from unrelated data files.

---

## [0.5.1] - 2026-10-26

### Fixed

- **Missing C compiler now fails fast with a helpful message.** Installing a
  package whose archive contains `libs/*.py` (e.g. `weld --install clock`)
  used to die with the raw setuptools error
  `error: [Errno 2] No such file or directory: 'gcc-13'` when the C
  compiler Python was built with was not installed. Weld now pre-checks the
  compiler (`sysconfig` `CC`, e.g. `gcc-13` or `x86_64-linux-gnu-gcc`)
  before compiling libs and prints
  `C compiler 'gcc-13' not found. ... Install it with: sudo apt install
  gcc-13 (or build-essential)` instead. A hint (C compiler + `python3-dev`
  headers) is also printed after any other Cython failure.

### Added

- **`--doctor` now reports manually installed CLI tools** in addition to the
  Python toolchain: `git` (marked required — registry installs and
  self-upgrade depend on it), `gcc` (marked required when
  `libs_compiler = "cython"`), `make`, `curl`, `wget`, `pip` and `gh`.
  A dedicated `cc(python)` row shows whether the C compiler Python itself
  was built with is available, surfacing cases like "plain gcc installed
  but Python expects gcc-13".

### Changed

- Version bumped from `0.5.0` to **`0.5.1`** (`VERSION` in `weld.py` and the
  repo `version` file are kept in sync).

---

## [0.5.0] - 2026-10-26

### Added

- **Remote installs from the `Weld_tools` registry** — `weld --install
  <name>` and `weld --update <name>` now accept a bare package name. weld
  clones `https://github.com/MrNotInk/Weld_tools.git`, reads `list.json`
  (each entry has a `version` and a download `link`), and installs the
  archive from that link. A name that is not in `list.json` prints
  `package not found`.
- **Local path installs** — arguments that start with `./` (or that are
  existing files/directories) look for the `.wld` archive on disk:
  `weld --install ./clock` installs `clock.wld` from the current directory;
  a directory argument looks for `<name>.wld` inside itself.
- **`--update-all`** — updates every installed package from the registry.
  Pinned packages, packages missing from the registry, and packages that are
  already on the registry version are skipped, and a summary
  (`N updated, M up to date, ...`) is printed at the end.
- **Registry-aware `--update`** — a registry update only downloads when the
  registry `version` is newer than the installed one (prints `Already up to
  date` otherwise); local archives keep the old always-reinstall behaviour.
- **Self-upgrade refreshes weld's own Readme/Changelog** — after
  `weld --self-upgrade` the new `README.md` / `CHANGELOG.md` are stored in
  `~/.weld/Readme/` as `weld-Readme` / `weld-Changelog`, so `weld --edit
  weld` works with the upgraded version.
- Zsh completions updated for `--update-all` and the new registry
  arguments of `--install` / `--update`.

### Changed

- Version bumped from `0.4.0` to **`0.5.0`** (`VERSION` in `weld.py` and the
  repo `version` file are kept in sync).
- `--help` now documents the registry behaviour and the `./path` local
  lookup.

---

## [0.4.0] - 2026-10-25

### Added

- **Saved tool options for Nuitka and Ruff**, managed from the command line:
  - `-Wnuitka "<opt>"` — add option(s) that Weld passes to Nuitka on every
    `--install` / `--update`, e.g. `weld -Wnuitka "--standalone"`.
  - `-Enuitka "<opt>"` — remove a saved Nuitka option. Removing an option
    that is not saved prints a **warning** (`... not found, nothing to
    remove`) and changes nothing.
  - `-Wruff "<opt>"` — add option(s) that Weld passes to `ruff check` on
    every `--build`, e.g. `weld -Wruff "--ignore=F401"`.
  - `-Eruff "<opt>"` — remove a saved Ruff option (defaults such as
    `--no-cache` can be removed too); warns when the option is not found.
  - All four flags are **repeatable**, accept several space-separated
    options in one quoted string (split shell-style), and support both
    `-Wruff "--ignore=F401"` and `-Wruff=--ignore=F401` spellings.
  - The flags can be used on their own (they just update the config and
    show the resulting option list) **or combined** with `--build`,
    `--install` or `--update`, in which case they apply to that run
    immediately, e.g. `weld --build myapp -Wruff "--ignore=F401"`.
  - Adding an option that is already saved prints a warning instead of
    storing a duplicate.
- New `~/.weld/config.toml` keys backing the feature (also editable by
  hand; a single shell-style string is accepted instead of a list):
  ```toml
  [weld]
  nuitka_opts = []
  ruff_opts = ["--no-cache", "--output-format=concise"]
  ```
- `--build` and `--install` now print the effective Ruff / Nuitka options
  they are about to use; `--doctor` and `--stats` also list them.
- Zsh completions (`--completions zsh`) now include the four new flags.

### Changed

- Version bumped from `0.3.0` to **`0.4.0`** (`VERSION` in `weld.py` and
  the repo `version` file are kept in sync).
- Ruff is still invoked as `ruff check --no-cache --output-format=concise`
  by default, but those defaults now come from the saved `ruff_opts`
  setting instead of being hardcoded, so they can be changed or removed.

---

## [0.3.0] and earlier

Releases up to `0.3.0` predate this changelog; see the Git history and
GitHub releases for details.
