# tebav

tebav compares flake.nix against flake.lock and names inputs without a pin; Nix adds missing entries to the lock on its own by default.

*Know which dependency would float before the build picks a revision for you.*

## Why a lock file drifts

Someone adds `inputs.treefmt.url` to flake.nix, runs nothing, and commits. The next machine that evaluates the flake resolves that input to whatever the branch head happens to be, so two checkouts of one commit can build different things.

## Install

```sh
cargo install --path . --locked
```

## Usage

```sh
tebav .                      # flake in the current directory
tebav --format json ./infra  # machine-readable for a dashboard
```

```rust
let findings = tebav::check(std::path::Path::new("./infra"))?;
for f in &findings {
    println!("{} is {}", f.input, f.reason);
}
```

Exit status mirrors the verdict: 0 with every declared input pinned, 1 as soon as one floats, 2 whenever flake.nix or its lock defeats the parser.

## Options

| Flag | Effect |
|---|---|
| `--format <text\|json>` | Choose the report encoding |
| `--stale-entries` | Also list lock nodes that flake.nix no longer declares |
| `--transitive` | Walk inputs of inputs instead of stopping at the root node |
| `--allow <name>` | Tolerate a deliberately unpinned input; repeatable |
| `--lock <file>` | Read an alternative lock, such as one generated on a release branch |

## Edge cases it handles

- `follows` declarations have no revision of their own; in the lock they appear as a path array, which tebav traces to its target node.
- Inputs that appear only as arguments of the `outputs` function, resolved through the registry, are treated as declared.
- A `flake = false` source still needs `rev` and `narHash`, and is checked like any other.
- Changing a URL from one branch to another leaves the old `original` block behind, which is reported as a mismatch.
- Relative `path:` inputs inside the same repository are skipped because they travel with the source tree.

## FAQ

**Does tebav call Nix or touch the network?**
Neither. It parses the two files directly, so it runs in a container with no Nix store.

**What about inputs built with string interpolation?**
flake.nix requires the input set to be mostly literal, and anything tebav cannot read statically is printed as `unparsed` instead of guessed.

**Why not rely on `--no-update-lock-file`?**
That flag stops evaluation at the first problem; this lists every offender without evaluating outputs.

## Limitations

A pin that exists but is years old passes. Freshness is a separate question, and tebav does not answer it. It also cannot verify that a recorded hash matches the fetched content.

## Example report

```text
flake: ./infra
UNPINNED  treefmt          declared, absent from flake.lock
MISMATCH  nixpkgs          url says nixos-unstable, lock says nixos-24.05
STALE     flake-utils      locked, no longer declared
3 findings in 7 inputs
```

## Testing

Fixtures under `tests/flakes/` pair a flake.nix with a hand-trimmed lock; `cargo test` snapshots the report for each pair.

## Changelog

- 0.3.0: resolve nested `follows` chains.
- 0.2.0: JSON output and the `--allow` list.
- 0.1.0: first cut, root inputs only.
