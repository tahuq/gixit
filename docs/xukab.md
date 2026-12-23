# xukab

xukab spots `[tool.*]` tables in pyproject.toml whose tool is absent from the environment; an uninstalled tool reads none of its settings.

*Configuration that nobody loads is only a comment with brackets.*

## Why leftover tables mislead

A project migrates from one formatter to another and keeps the old `[tool.black]` section. New contributors edit it, see no effect, and assume the line length is being enforced somewhere.

## Install

```sh
cargo install xukab
```

## Usage

```sh
xukab pyproject.toml
xukab --venv .venv --also-declared
```

```rust
use xukab::{Environment, Project};

let env = Environment::from_venv(".venv")?;
let orphaned = Project::open("pyproject.toml")?.unbacked_tables(&env);
println!("{}", orphaned.len());
```

`0` means each table has an owner. `1` signals an orphan. `2` covers unreadable input, including a virtualenv path with no `site-packages`.

## Options

| Flag | Description |
|---|---|
| `--venv <dir>` | Environment whose installed distributions are consulted |
| `--also-declared` | Count packages listed in dependencies, extras or groups as present |
| `--map <table=dist>` | Teach xukab that a table belongs to a differently named package |
| `--keep <table>` | Silence one table permanently |

## Edge cases it handles

- `[tool.pytest.ini_options]` belongs to `pytest`; only the first key after `tool` identifies the owner.
- Distribution names are normalised, so `Ruff`, `ruff` and hyphen or underscore variants compare equal.
- Build backends named in `[build-system].requires` are installed into isolated environments, so their tables are not flagged.
- Some tables differ from their package name (`tool.coverage` is shipped by `coverage`, `tool.setuptools_scm` by `setuptools-scm`), and a built-in map covers common ones.
- Plugin tables are attributed to the parent tool's table and follow its verdict.

## FAQ

**I install linters globally with pipx. Will everything be flagged?**
It will, if they are not in the inspected environment. List them with `--keep`, or declare them in a dev group and use `--also-declared`.

**Does it import any Python?**
No. Installed packages are discovered from `*.dist-info` directory metadata.

**What about a tool that is not a Python package?**
Tables read by editors or external binaries have no distribution, so mark them with `--keep`.

## Limitations

Presence is judged from one environment at one moment. xukab cannot know that a hosted checker reads your table, nor whether the keys inside are spelled correctly.

## Example report

```text
pyproject.toml
orphan  tool.black    no distribution "black" in .venv
orphan  tool.isort    no distribution "isort" in .venv
ok      5 other tool tables
2 unused sections
```

## Testing

Integration tests synthesize fake `dist-info` folders instead of installing anything, which keeps `cargo test` offline and quick.

## Changelog

- 0.6.0: dependency groups are recognised.
- 0.5.0: `--map` for unusual names.
- 0.4.1: Windows virtualenv layout.
