# qusol

qusol searches SELinux policy sources for permissive domains, where denials are logged but the access is still granted.

Debugging shortcuts have a habit of becoming policy.

## Why
`permissive myapp_t;` is a sensible line while writing a module and a silent hole once shipped. `getenforce` keeps answering `Enforcing`, because the exemption applies to a single domain and not to the whole system.

## Install
```sh
pip install ./qusol
```

## Usage
```sh
qusol policy/
semodule -c -E mymod && qusol mymod.cil
```
```python
from pathlib import Path
from qusol import find_permissive

hits = find_permissive(Path("policy"))
assert not hits, "\n".join(map(str, hits))
```
A status of 0 indicates no exemptions, 1 indicates some were found, and 2 indicates a path that could not be opened.

A practical pipeline runs the source scan on every commit and the CIL scan on release builds, which catches both a hand-typed statement and one produced by expansion.

## Options
| Flag | Use |
|---|---|
| `--expect TYPE` | tolerate a domain that is meant to be permissive for now |
| `--until DATE` | make those tolerances lapse after a day |
| `--cil-only` | ignore `.te` sources |
| `--blame` | show the version-control author of each line |
| `--format sarif` | output for code scanning viewers |

Before removing a statement, check the audit log for denials the domain has been collecting. Turning enforcement on without writing the matching allow rules will simply break the service at the next restart.

## Edge cases it handles
- Refpolicy `.te` statements and CIL `(typepermissive ...)` forms are both recognised.
- Text after `#` in `.te`, or after `;` in CIL, is treated as comment and not reported.
- Statements nested in `optional_policy` or `ifdef` blocks are reported with the enclosing condition.
- Modules named `permissive_<type>`, the kind `semanage permissive -a` creates, are identified when exported.

## FAQ
**Can it inspect the running kernel policy?** It reads text only. For a live host, `semanage permissive -l` answers that.

**What if a macro expands to a permissive statement?** Run the build and point qusol at the resulting CIL, where nothing is hidden.

**Does `--expect` silence the finding?** It is still printed, marked as expected, but no longer fails the job.

## Limitations
Binary `.pp` packages must be converted to CIL first. Global permissive mode set in `/etc/selinux/config` is a different problem and is not examined.

## Example report
```
policy/myapp.te:42      permissive myapp_t
policy/worker.te:17     permissive worker_t   (inside ifdef debug_build)
build/agent.cil:3       typepermissive agent_t  expected until 2027-03-01
2 unexpected, 1 expected
```

## Testing
`python -m pytest tests/` checks comment stripping and both syntaxes with tiny hand-written modules.

New syntax cases belong beside a negative twin that must stay silent.

## Changelog
- 0.6: expiry dates for exceptions
- 0.5: CIL input
- 0.4: conditional block context
