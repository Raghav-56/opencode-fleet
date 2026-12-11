# AGENTS.md

`opencode-fleet` is a Python CLI, `fleet`, that spawns and messages OpenCode agents. The README covers the user-facing commands and design notes. This file covers what an agent working on the code needs.

## Layout

- `src/fleet/`: the package. It imports only the standard library: keep `dependencies = []` in `pyproject.toml`.
  - `cli.py`: argument parsing and the entry point. `commands.py`: one function per subcommand.
  - `api.py`: shells out to `opencode api`. `messaging.py`: decides busy or settled from the message log. `herdr.py`: pane mode.
  - `registry.py`: the agent registry and its per-operation lock. `install.py`: writes the profiles and records their hashes.
  - `templates/`: the agent profiles and `/orchestrate` command that `fleet install` writes. They ship in the wheel.
- `tests/`: pytest, run against `tests/stub_opencode`, a fake `opencode` binary. No test calls a model.

## Test

```sh
uv run --extra dev pytest                  # 116 tests, about 10 s
uv run --python 3.9 --extra dev pytest     # the declared floor; CI also runs 3.12 and 3.13
uv build                                   # CI checks that the wheel contains templates/
```

`tests/conftest.py` points `FLEET_STATE_DIR`, `FLEET_CONFIG_DIR` and `FLEET_OPENCODE_CONFIG_DIR` at a temporary directory for every test and unsets `FLEET_OPENCODE_BIN`, so tests that use the `stub_on_path` fixture reach the stub rather than the real `opencode`. Keep new tests behind those fixtures.

## Run a development copy without touching the real setup

This machine has a released `fleet` installed as a uv tool (`~/.local/bin/fleet`). Its live state is `~/.config/fleet/`, `~/.local/state/fleet/registry.json` and the profiles in `~/.config/opencode/agents/`. Point a development copy at a scratch directory:

```sh
S=$(mktemp -d)
export FLEET_STATE_DIR=$S/state FLEET_CONFIG_DIR=$S/config FLEET_OPENCODE_CONFIG_DIR=$S/opencode
uv run fleet install && uv run fleet list
rm -rf "$S"    # when done
```

Those variables isolate fleet's own files only. Without them, `fleet install`, `upgrade`, `uninstall`, `kill` and `prune` change the user's real OpenCode profiles and agents. Even with them, these commands talk to the user's real OpenCode service:

- `fleet doctor` calls the service's `/api/info` (read-only).
- `fleet spawn` creates a real session (idle until it gets a message) or, with `--pane`, a Herdr pane.
- `fleet ask`, `send` and `broadcast` send messages that make agents run turns, which calls a model.

## Do not

- Do not run `uv tool install` or `pipx install` from this checkout: it replaces the user's installed `fleet`.
- Do not publish a GitHub release or run the `Publish to PyPI` workflow. A release uploads to PyPI through trusted publishing.
- Do not add `effect: ask` to a bundled profile. Unattended agents block forever on it (see the README's design notes).
- Do not read session status from `Session.Info.time.idle`. The server leaves it empty; `messaging.py` uses the message log.

Another of the user's projects, Raghav-56/fleet (`~/.ssh/fleet`), is a Rust tool that also builds a binary named `fleet`. It is unrelated to this one.
