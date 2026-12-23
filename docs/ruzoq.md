# ruzoq

ruzoq checks Cargo.toml feature tables for references to optional dependencies nobody declared, a mistake Cargo rejects at manifest load.

*Catch a dangling feature in a second, without waking the resolver.*

## Why it slips through review

Renaming or deleting a dependency rarely drags the `[features]` table along with it. In a workspace where CI builds only the members touched by a change, the broken manifest can sit unnoticed until release day, when `cargo publish` or a fresh clone trips over it.

## Install

```sh
go build -o ~/bin/ruzoq .
```

## Usage

```sh
ruzoq Cargo.toml
ruzoq --workspace --strict
```

```go
m, err := ruzoq.Load("crates/net/Cargo.toml")
if err != nil {
    return err
}
for _, d := range m.Dangling() {
    fmt.Printf("%s -> %s\n", d.Feature, d.Target)
}
```

Zero is a clean manifest; one means dangling references were printed; two is reserved for TOML that will not parse.

## Options

| Flag | Meaning |
|---|---|
| `--workspace` | Expand `members` globs and check every crate found |
| `--strict` | Also fail when a feature names a dependency that exists but is not `optional = true` |
| `--unused-optional` | List optional dependencies no feature can switch on |
| `--quiet` | Print only the summary count |

## Edge cases it handles

- `dep:serde` syntax suppresses the implicit feature of the same name, so a bare `"serde"` elsewhere is then flagged.
- `tokio?/rt` is a weak reference: the crate must still be declared, though the entry does not enable it.
- Optional dependencies under `[target.'cfg(windows)'.dependencies]` satisfy features on every host.
- Renamed packages are matched by their table key, not by the `package =` value.
- Entries inherited with `workspace = true` keep the member's own `optional` setting.

## FAQ

**Why not just run `cargo metadata`?**
It stops at the first bad manifest and needs a resolvable graph. ruzoq reports them all and works offline on a bare checkout.

**Are dev-dependencies valid targets?**
Cargo forbids optional dev-dependencies, which means pointing a feature at one is reported.

**Can features refer to other features?**
Yes, and those names are looked up in the same table before anything is called missing.

## Limitations

ruzoq never opens a dependency's manifest, so `serde/derivee` with a misspelled feature on the far side passes. Cycles between features are not examined. Code that says `cfg(feature = "...")` for an undeclared name is the compiler's lint to raise, not ours.

## Example report

```text
crates/net/Cargo.toml: feature "tls" -> dep:rustls (not declared)
crates/net/Cargo.toml: feature "full" -> "metrics" (no such dependency or feature)
crates/cli/Cargo.toml: feature "color" -> anstream?/auto (not declared)
3 dangling references in 2 crates
```

## Testing

Table-driven tests feed inline TOML to the checker. To add a regression, append a case with its manifest and expected pairs, then run `go test`.

## Changelog

- 0.5: weak-dependency syntax.
- 0.4: workspace inheritance no longer yields false alarms.
- 0.2: `--unused-optional`.
