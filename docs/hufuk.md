# hufuk

hufuk cross-checks Fluent Bit configs for parser names that are used but never declared by any loaded `[PARSER]` block.

One misspelled name, caught before the agent ships.

## Why
The reference and the definition usually live in different files, joined only by a `Parsers_File` line under `[SERVICE]`. Drop that line, or add a parser to a file nobody loads, and the pipeline configuration no longer means what it appears to say.

## Install
```sh
pipx install ./hufuk
```

## Usage
```sh
hufuk /etc/fluent-bit/fluent-bit.conf
```
```python
from hufuk import load, undefined_parsers

config = load("fluent-bit.conf")
for ref in undefined_parsers(config):
    print(ref.file, ref.line, ref.name)
```
Returns 0 if each reference has a definition, 1 if any dangles, 3 if an included file is absent.

In a repository that renders configs from a Helm chart or similar template, render first and run the check on the result, since placeholders are not valid parser names.

## Options
| Flag | What it changes |
|---|---|
| `--parsers PATH` | load an extra parser file, as `-R` would on the agent |
| `--root DIR` | resolve absolute paths inside a copied filesystem tree |
| `--unused` | additionally list definitions nobody references |
| `--builtin NAME` | treat a name as provided by the runtime |
| `--quiet` | print the summary line only |

Point it at the same top-level file the service unit passes with `-c`. Auditing a lone fragment hides the `[SERVICE]` section and makes nearly every reference look broken.

## Edge cases it handles
- `@INCLUDE` directives are followed, including wildcard patterns, relative to the including file.
- A parser filter may list `Parser` several times to try formats in order; every entry is verified.
- `multiline.parser` takes a comma-separated list and looks in `[MULTILINE_PARSER]` blocks plus the built-ins such as `docker` and `cri`.
- Capitalisation of section headers and keys is ignored, so `[parser]` still defines one.

## FAQ
**Why did a parser I can see get flagged?** Most often its file is not named by any `Parsers_File`, so the agent would not read it either.

**What about names supplied by pod annotations?** Those arrive at runtime through the Kubernetes filter and cannot be checked statically.

**Does `--unused` affect the exit status?** No. Spare definitions are informational.

## Limitations
The classic syntax is supported; YAML-format configuration is not parsed yet. Regular expressions within a parser are not compiled or tested against sample lines.

## Example report
```
fluent-bit.conf:14  INPUT tail    Parser nginx_json     undefined
filters.conf:6      FILTER parser Parser app-logfmt     undefined
filters.conf:22     FILTER parser Parser syslog-rfc3164 ok, file not loaded
parsers loaded: 5, references: 9, dangling: 3
```

## Testing
Execute `pytest -q`. Fixtures are whole config directories, so include resolution is exercised against real paths.

A regression for a new syntax quirk should land together with the smallest directory that reproduces it.

## Changelog
- 0.4: multiline references
- 0.3: `--root` for container image audits
- 0.2: follows includes
