# gunip

gunip verifies that each fstab entry names a directory that exists, since classic `mount` refuses a target that is not there.

Spot the typo while the machine is still up.

## Why
An fstab edit is rarely exercised until the next reboot, which may be months away. A line pointing at `/srv/dtaa` can then drop a server into emergency mode, or, under systemd, quietly create the wrong directory and mount your data where nothing looks for it.

## Install
```sh
uv tool install ./gunip
```

## Usage
```sh
gunip
gunip --root /mnt/image /mnt/image/etc/fstab
```
```python
from gunip import check_fstab

for entry in check_fstab("/etc/fstab"):
    print(f"line {entry.lineno}: {entry.mountpoint} {entry.problem}")
```
Exit 0 when every target exists; 1 when something is missing or is not a directory; 2 for a line with too few fields.

For image pipelines, execute the check once the root filesystem is fully populated, because a directory created by a later package would otherwise be reported too early.

## Options
| Flag | Role |
|---|---|
| `--root PATH` | look for mount points beneath another tree |
| `--skip-noauto` | disregard entries that are not mounted at boot |
| `--nofail-ok` | downgrade `nofail` lines to warnings |
| `--suggest` | propose the closest existing path |
| `--plain` | one finding per line, no summary |

Run it right after editing the table and before `mount -a`. The first catches a missing directory without touching anything; the second then proves that devices and options work.

## Edge cases it handles
- Octal escapes such as `\040` are decoded, so directories containing spaces resolve properly.
- Swap lines, whose target is `none` or `swap`, are left alone.
- A mount point nested under another fstab filesystem is marked unverifiable if the parent is not currently mounted.
- Entries with `x-systemd.automount` are noted, as systemd may create the directory itself.

## FAQ
**Does it verify the device or UUID column?** No, only the second field is examined.

**A target exists but is a regular file. Fine?** It is reported; bind mounting a file onto a file is the exception, and gunip allows that pairing.

**Can I run it on a developer laptop?** Yes, with `--root` aimed at an unpacked image, otherwise it judges the laptop's own directories.

## Limitations
Filesystem types and mount options are not validated. Network shares are checked only for their local directory, never for server reachability.

## Example report
```
line 7   /srv/dtaa          missing (did you mean /srv/data?)
line 9   /var/backups/nfs   missing, nofail set: warning
line 12  /opt/cache         exists but is a file
line 14  /data/sub          unverifiable: parent /data unmounted
2 errors, 1 warning, 1 unknown
```

## Testing
Tests build throwaway directory trees with `tmp_path` and write matching tables into them.

Provisioning scripts that append lines can gate on the exit status and roll their change back.

## Changelog
- 0.5.1: decode tab escapes too
- 0.5.0: `--suggest`
- 0.4.0: alternate root support
