# behil

behil examines Vector pipeline configs for sinks that receive nothing, for instance a wildcard input that matches zero components.

A sink that is never fed looks exactly like a quiet one.

## Why
Renaming a transform is easy to do in one place and forget in another. When inputs are written as globs, an outdated pattern can expand to an empty set, and the destination then sits idle until someone notices missing data during an incident.

## Install
```sh
npm install --save-dev behil
```

## Usage
```sh
npx behil vector.yaml conf.d/
```
```typescript
import { loadTopology, starvedSinks } from "behil";

const topology = await loadTopology(["vector.yaml"]);
for (const sink of starvedSinks(topology)) {
  console.log(sink.id, sink.reason);
}
```
The process returns 0 when all sinks are fed, 1 when any is starved, and 64 for unreadable input.

For pre-commit use, point it at the whole configuration directory; a typical rename then fails locally, with the outdated pattern printed beside the sink that carries it.

## Options
| Option | Purpose |
|---|---|
| `--format yaml\|toml\|json` | override detection by file extension |
| `--transitive` | also flag sinks whose upstream chain has no source |
| `--skip <id>` | exempt a placeholder sink |
| `--env-file <path>` | supply values for `${VAR}` interpolation |
| `--graph` | emit the topology in DOT form |

Run it on the same file list that production passes to the agent. Checking one fragment at a time produces false alarms, because an upstream component may be declared in a neighbouring file.

## Edge cases it handles
- Several files are merged into one namespace before inputs are resolved, matching how multiple config files are combined.
- Named outputs of a `route` transform, written as `splitter.errors`, are checked against the declared routes.
- `splitter._unmatched` is recognised as a legitimate upstream.
- An `inputs: []` list and an omitted `inputs` key are reported with different reasons.

## FAQ
**Doesn't `vector validate` already cover this?** It is the authority on whether a config is acceptable. behil is for CI images that lack the Vector binary, and it can trace starvation several hops back.

**A variable appears inside `inputs`. What happens?** It is substituted from `--env-file` or the environment; if unset, the finding says so by name.

**Are disabled sinks a thing?** Not as a config key, so use `--skip` for stubs.

## Limitations
Conditions inside filters and VRL programs are not evaluated. A sink wired to a filter that drops every event still counts as connected.

## Example report
```
sink "s3_archive"   glob "parse_*" matched 0 components
sink "loki_out"     input "enrich_v1" is not defined
sink "debug"        inputs list is empty
sink "metrics_out"  chain ends at "dedupe", which has no source
4 starved sinks / 9 total
```

## Testing
`npm test` runs table-driven specs, one directory of configs per wiring mistake.

When adding a case to the specs, include both the broken wiring and its corrected twin, so a fix that silences everything cannot slip through.

## Changelog
- 2.1.0: `--transitive` tracing
- 2.0.0: TOML and YAML now share one loader
- 1.0.0: YAML only
