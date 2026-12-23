# xegob

xegob locates package.json folders that no pattern in pnpm-workspace.yaml matches; pnpm leaves such folders out of workspace installs.

*A directory in the repo is not automatically a member of the workspace.*

## Why orphans appear

A new service lands in `tools/seeder/` while the globs only cover `apps/*` and `packages/*`. Root installs skip it, filtered commands never reach it, and its tests can go unrun for months with every pipeline green.

## Install

```sh
python -m pip install .
```

## Usage

```sh
xegob                          # run from the repository root
xegob --root ../mono --suggest
```

```python
import xegob

result = xegob.audit(root="../mono")
orphans = [str(p) for p in result.orphans]
```

You get 0 if every package is claimed by some glob, 1 if orphans exist, and 2 when the workspace file is absent or malformed.

## Options

| Flag | Behaviour |
|---|---|
| `--root DIR` | Folder holding `pnpm-workspace.yaml` |
| `--suggest` | Propose the smallest glob that would adopt each orphan |
| `--exempt PATTERN` | Ignore fixtures or examples that are meant to stand alone |
| `--explain PATH` | Show which include or exclude rule decided one directory's fate |
| `--empty-globs` | Additionally report patterns that match nothing |

## Edge cases it handles

- Negated entries such as `!**/test/**` are applied, and an orphan caused by one is labelled `excluded` with the responsible line.
- `*` spans a single path segment while `**` crosses many, so `packages/*` does not claim `packages/ui/icons`.
- Anything under `node_modules` is never considered.
- The root package is always part of a pnpm workspace and is therefore exempt.
- Nested directories with their own `pnpm-workspace.yaml` are treated as separate workspaces.

- Quoted and unquoted YAML list items are read alike, and a trailing slash on a pattern changes nothing.

## FAQ

**My example app is intentionally separate. Now what?**
Add it with `--exempt 'examples/**'`, ideally in the CI step where reviewers can see it.

**Does it care about `package.json` "workspaces"?**
No; pnpm takes membership from the YAML file, so that field is not consulted.

**Why did a folder match two globs?**
Overlap is harmless. Membership is a yes or no, and `--explain` prints each rule that fired.

## Limitations

Only membership is examined. xegob says nothing about whether `workspace:*` ranges are satisfiable or the lockfile is current. Settings that redirect or disable shared lockfiles are not interpreted.

## Example report

```text
orphan    tools/seeder            matched by no pattern
excluded  packages/legacy/test    removed by !**/test/** (line 5)
suggest   add 'tools/*'
2 of 31 packages outside the workspace
```

## Testing

Each test builds a throwaway tree in `tmp_path`, writes a YAML file, and asserts on the orphan set. Run them with `pytest -q`.

## Changelog

- 0.9.1 fixes negation order.
- 0.9.0 introduces `--explain`.
- 0.8.0 is where glob suggestions first shipped.
