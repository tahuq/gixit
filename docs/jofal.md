# jofal

jofal flags Prometheus alerting rules with no `for` clause, which fire on the very first evaluation where the expression returns a result.

*Decide how long trouble must last before it pages someone.*

## Why one bad scrape wakes people

A momentary spike, a restarting target, or a single slow sample is enough for an alert without a pending period. It resolves a minute later, and after a few such nights the on-call engineer starts ignoring the channel.

## Install

```sh
pnpm add -g jofal
```

## Usage

```sh
jofal rules/*.yml
jofal --min 2m --severity page monitoring/
```

```typescript
import { auditRules } from "jofal";

const offenders = auditRules(["rules/api.yml"], { minimum: "2m" });
for (const { group, alert } of offenders) console.log(`${group}/${alert}`);
```

jofal exits 0 if all alerts wait long enough, 1 if any would fire instantly or too soon, and 2 on YAML it cannot make sense of.

## Options

| Flag | Policy it sets |
|---|---|
| `--min <duration>` | Reject `for` values shorter than this |
| `--severity <value>` | Only enforce on rules carrying that `severity` label |
| `--immediate <alert>` | Name an alert that is meant to fire at once |
| `--helm` | Read `PrometheusRule` manifests, taking groups from `spec` |

## Edge cases it handles

- Recording rules have `record` instead of `alert` and never take `for`, so they are passed over.
- `for: 0s` is written out but behaves like omission, and is reported too.
- Compound durations such as `1h30m` are converted before comparison.
- `keep_firing_for` delays resolution, not activation, and does not count.
- Files with several YAML documents are read in full.

- Alerts sharing a name across different groups are listed separately, each with its own file and group.

## FAQ

**Some alerts should be instant. How?**
List each with `--immediate`; a dead man's switch is the typical example.

**Does an expression using `avg_over_time` still need it?**
Often not, because the window already smooths. jofal cannot judge that, so exempt the rule by name.

**Is this a replacement for `promtool check rules`?**
No. promtool validates syntax and PromQL; this enforces one house policy it accepts.

**Can different teams hold different minimums?**
Invoke it once per rules directory with its own `--min` value.

## Limitations

PromQL is not parsed, so range windows never offset a missing clause. Go-templated chart sources must be rendered first. Whether five minutes is right for your service is a judgement the tool leaves to you.

## Example report

```text
rules/api.yml   api-latency   HighErrorRate    no for
rules/api.yml   api-latency   SlowRequests     for: 0s
rules/db.yml    postgres      ReplicaLagging   for: 30s < 2m
3 alerts too eager
```

## Testing

Run `pnpm test`; the duration parser gets its own exhaustive table because off-by-a-unit mistakes there would be silent.

## Changelog

- 0.6.0 reads Kubernetes rule manifests.
- 0.5.0 adds severity scoping.
- 0.4.0 compares minimum durations.
