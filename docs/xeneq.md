# xeneq

xeneq reads Alertmanager configuration and flags routes no alert can reach, such as a child contradicting its parent's matcher.

Routing trees, minus the branches that only look alive.

## Why
The tree is evaluated depth first, and a sibling without `continue: true` swallows everything it matches. A narrow route written below a broad one is therefore decoration: the YAML loads cleanly, yet the pager it names never rings.

## Install
```sh
cargo install --path . --locked
```

## Usage
```sh
xeneq alertmanager.yml
xeneq --explain 3 alertmanager.yml
```
```rust
let tree = xeneq::Route::from_path("alertmanager.yml")?;
for dead in xeneq::unreachable(&tree) {
    println!("{} hidden by {}", dead.path, dead.cause);
}
```
Exit 0: every route is reachable. Exit 1: dead routes were listed. Exit 2: the configuration did not load.

A CI job usually needs nothing more than the plain invocation against the same file that gets mounted into the Alertmanager container, after any templating step has run.

## Options
| Flag | Meaning |
|---|---|
| `--explain N` | show the proof for finding number N |
| `--labels FILE` | declare which values a label can take |
| `--strict-regex` | report regex pairs it cannot decide, instead of skipping them |
| `--receivers` | add receivers that only dead routes mention |
| `--json` | machine-readable findings |

Start with the first finding in file order when several appear. Moving one broad sibling lower, or giving it `continue: true`, often revives a whole group of routes at once.

## Edge cases it handles
- Both the newer `matchers` list and the deprecated `match` / `match_re` maps, even mixed within one route.
- Regular expressions are fully anchored, so `db` does not cover `db-replica`.
- A missing label compares as the empty string, which makes `env!="prod"` accept alerts that have no `env` at all.
- Inherited matchers accumulate down the tree before any contradiction is tested.

## FAQ
**Why is a route with `continue: true` above mine not blamed?** Matching carries on past it, so it cannot hide later siblings.

**Can it tell that `severity` is only ever `page` or `warn`?** Only if you say so through `--labels`. Without that hint a label may hold any string.

**Are inhibition rules or silences considered?** Neither one changes routing, so both are ignored.

## Limitations
Regex overlap is decided only when both patterns are literals or plain alternations. Label values produced by relabeling in Prometheus are unknown to the tool.

## Example report
```
route.routes[2]        DEAD  shadowed by routes[0] (team="core")
route.routes[3].routes[0]  DEAD  env="dev" conflicts with parent env="prod"
route.routes[5]        DEAD  regex has no value left after routes[4]
receivers only on dead paths: core-phone
3 unreachable of 14 routes
```

## Testing
Run `cargo test`. One property test generates random label sets and confirms that none ever lands on a route reported as dead.

Treat a clean run as proof about reachability alone; whether the receiver actually delivers a notification is a separate question.

## Changelog
- 1.2: `--labels` value domains
- 1.1: understands the `matchers` syntax
- 1.0: first tagged build
