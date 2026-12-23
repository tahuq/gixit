# kesas

kesas lints udev rules for misspelled match keys such as `SUBSYTEM==`, which udev rejects with little more than a journal message.

Why did my device rule do nothing? Often it is one letter.

## Why
A faulty line in a `.rules` file is skipped at load time while the rest of the file keeps working. Nobody sees an error on the terminal, so the symlink or permission you expected simply never appears when the hardware is plugged in.

## Install
```sh
pnpm add -D kesas
```

## Usage
```sh
pnpm exec kesas rules.d/
```
```typescript
import { lint, type Finding } from "kesas";

const findings: Finding[] = lint('SUBSYTEM=="usb", MODE="0660"');
findings.forEach(f => console.log(f.column, f.key, f.hint));
```
Clean rules give status 0, an unknown or misused key gives 1, and an unreadable rules path gives 2.

After fixing a file, reload with `udevadm control --reload` and replay events using `udevadm trigger`, since a corrected rule does not apply itself to devices already plugged in.

## Options
| Switch | Effect |
|---|---|
| `--systemd <version>` | use the key set of a given release |
| `--fix` | rewrite keys with exactly one plausible correction |
| `--dry-run` | with `--fix`, print the diff only |
| `--labels` | also report `GOTO` targets lacking a `LABEL` |
| `--max-distance <n>` | how far a suggestion may stray |

Wire it into the packaging step of any project that ships rules. A typo found there costs a rebuild, while the same typo found by a user costs a bug report about hardware that "is not detected".

## Edge cases it handles
- Lines continued with a trailing backslash are joined, and columns map back to the original line.
- Braced keys such as `ATTR{idVendor}` or `ENV{ID_MODEL}` are split so only the key name is judged.
- Commas inside quoted values do not break tokenising.
- An assignment used where a comparison was meant, like `KERNEL="sd*"`, is reported separately from spelling.

## FAQ
**Is the attribute name inside the braces validated?** It is not; sysfs attributes differ per device and cannot be known from the file.

**Does `--fix` ever guess between two keys?** No. `ATTR` versus `ATTRS` changes which devices are searched, so ambiguous cases are left to you.

**Can it replace `udevadm test`?** No. It tells you a rule is well spelled, not that it matches your device.

## Limitations
Shell commands in `RUN` and `PROGRAM` are not analysed. Glob patterns inside values are accepted as written.

## Example report
```
rules.d/99-usb.rules:3:1   unknown key SUBSYTEM, meant SUBSYSTEM?
rules.d/99-usb.rules:5:18  KERNEL assigned with "=", expected "=="
rules.d/70-tty.rules:2:9   unknown key ATRR{serial}, meant ATTR or ATTRS
3 problems in 2 files
```

## Testing
Vitest snapshots cover each valid key with every operator it accepts: `pnpm test`.

When a newer systemd introduces a key, the table and its snapshot are updated together.

## Changelog
- 0.8: `GOTO` label check
- 0.7: column-accurate reporting across continuations
- 0.6: autofix
