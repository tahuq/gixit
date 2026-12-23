# hoduf

hoduf reads Gradle build scripts for one library requested at two versions; by default Gradle silently resolves such conflicts to the newest.

*The version you typed may not be the version on your classpath.*

## Why the second declaration hurts

One block asks for `okhttp:3.14.9` while another, two hundred lines down, asks for `4.12.0`. Gradle picks the higher one without complaint, and code written against the older API breaks at runtime, or the "downgrade" you made last sprint never took effect.

## Install

```sh
pipx install .
```

## Usage

```sh
hoduf build.gradle.kts app/build.gradle
hoduf --recursive . --across-modules
```

```python
from hoduf import scan

for clash in scan(["app/build.gradle"]):
    print(clash.coordinate, sorted(clash.versions))
```

Exit code `0`: every coordinate agrees with itself. Exit code `1`: at least one clash. Exit code `64`: an argument was some other kind of file.

## Options

| Option | What changes |
|---|---|
| `--recursive` | Discover `*.gradle` and `*.gradle.kts` beneath a folder |
| `--across-modules` | Compare declarations between subprojects, not only within one file |
| `--catalog PATH` | Resolve `libs.*` accessors using a version catalog TOML |
| `--configurations NAMES` | Restrict to, say, `implementation,api` |
| `--ignore GROUP:ARTIFACT` | Permit a known intentional split |

## Edge cases it handles

- Both notations count: `'g:a:1.0'` strings and the `group:`, `name:`, `version:` map form.
- `testImplementation` and `implementation` are compared, since the test classpath extends the main one.
- A `$kotlinVersion` placeholder is substituted from `gradle.properties` or a nearby `ext` assignment when the value is a literal.
- Entries inside `constraints { }` or wrapped in `platform()` are labelled as such, because they steer resolution rather than add a dependency.
- Commented-out lines, including block comments, are not treated as declarations.

## FAQ

**Would `./gradlew dependencies` show this?**
It shows the winner with an arrow, per configuration, and you have to go looking. hoduf points at the two source lines.

**Do you execute my build?**
Never. Scripts are read as text, so untrusted projects are safe to inspect.

**What if the duplicate has identical versions?**
That is clutter rather than conflict; it is mentioned only with `--verbose`.

## Limitations

Groovy and Kotlin are programming languages, and a dependency computed in a loop or injected by a convention plugin is invisible here. Transitive conflicts are out of scope. Treat a clean run as "no contradictions in what was written", nothing broader.

## Example report

```text
com.squareup.okhttp3:okhttp
  3.14.9   app/build.gradle:22   implementation
  4.12.0   app/build.gradle:231  testImplementation
org.slf4j:slf4j-api  1.7.36 vs 2.0.9  (core, web)
2 conflicting coordinates
```

## Testing

The suite runs under `pytest`. Each parser quirk has a tiny script in `tests/scripts/` beside the clashes it should yield.

## Changelog

- 2.0 — switched to a tokenizer; regex matching is gone.
- 1.4 — version catalog support.
- 1.0 — Groovy DSL only.
