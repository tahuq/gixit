# fumuw

fumuw finds Bazel targets that never say who may depend on them, where the fallback without any package default is private visibility.

*Make access rules something you wrote down, not something you inherited.*

## Why silence is risky

A `go_library` with no `visibility` attribute quietly takes the package's `default_visibility`, and if a teammate later sets that default to public, dozens of internal libraries open up in a one-line diff. Reviewers rarely notice, because the targets themselves did not change.

## Install

```sh
go install ./cmd/fumuw
```

## Usage

```sh
fumuw ./...                          # every BUILD and BUILD.bazel below here
fumuw --kinds go_library,py_library services/
```

```go
rep, err := fumuw.Scan(ctx, "services", fumuw.Options{HonorPackageDefault: true})
if err != nil {
    log.Fatal(err)
}
fmt.Println(len(rep.Targets))
```

Status 0 means nothing was flagged. Status 1 signals bare targets. A BUILD file with a syntax error yields status 3, so CI can tell a broken parse from a policy failure.

## Options

| Name | Purpose |
|---|---|
| `--kinds` | Comma-separated rule names to inspect; others are ignored |
| `--honor-package-default` | Accept a target when `package(default_visibility=...)` covers it |
| `--skip-tests` | Leave out rules whose names end in `_test` |
| `--baseline <file>` | Suppress labels recorded in an earlier run |
| `--write-baseline` | Save today's findings so only new ones fail |

## Edge cases it handles

- Macro invocations look like rules; fumuw reports them only when the call carries a `name` argument, and tags them `macro?`.
- `exports_files` has its own visibility parameter and is inspected separately from ordinary targets.
- Targets generated inside a list comprehension are reported once, at the line of the comprehension.
- When a directory holds both `BUILD` and `BUILD.bazel`, only the latter is read, matching Bazel's precedence.

## FAQ

**Is this the same as `bazel query`?**
No. Query needs a loadable workspace and shows effective visibility, which hides whether an author typed it.

**Can generated targets from `.bzl` files be seen?**
Only their call sites. Macro bodies are not expanded.

**How do we adopt it in a large monorepo?**
Record a baseline on the main branch, commit it, and let pull requests fail on additions alone.

**Does `select()` confuse it?**
Visibility is not configurable, so a `select` there is already an error that Bazel itself will raise.

## Limitations

The parser reads Starlark syntax without executing it. A visibility list assembled by a helper counts as present, whatever it contains. Package groups are not resolved, and fumuw offers no opinion on whether a public target ought to be public.

## Example report

```text
services/auth/BUILD:14   //services/auth:token      go_library   no visibility
services/auth/BUILD:31   //services/auth:fixtures   filegroup    no visibility
tools/BUILD.bazel:3      //tools:lint               sh_binary    no visibility
3 targets flagged, 2 packages
```

## Testing

`go test ./...` walks a miniature workspace in `testdata/` and diffs output against golden files; pass `-update` to regenerate them after an intended change.

## Changelog

- v1.2: baseline files.
- v1.1: `exports_files` inspection; faster directory walk.
- v1.0: initial tagged release.
