# zehis

zehis lists AppArmor profiles left in complain mode, a state where policy violations are recorded in the log rather than blocked.

Learning mode is for learning, not for production.

## Why
`aa-complain` is the usual first step when a service misbehaves, and the return trip with `aa-enforce` is the step people skip. Every allow rule in such a profile is still listed, which makes the file look protective while it merely observes.

## Install
```sh
CGO_ENABLED=0 go build -o zehis ./cmd/zehis
```

## Usage
```sh
zehis /etc/apparmor.d
```
```go
findings, err := zehis.Walk(os.DirFS("/etc/apparmor.d"))
if err != nil {
    panic(err)
}
for _, f := range findings {
    fmt.Println(f.Profile, f.Source)
}
```
Codes: 0 all enforcing, 1 complain-mode profiles present, 2 the directory could not be walked.

Configuration management can call it against the rendered directory on a build host, so a profile someone relaxed during a debugging session never reaches the next image.

## Options
| Flag | Result |
|---|---|
| `-expect name` | permit a named profile to stay in complain mode |
| `-hats=false` | report only top-level profiles |
| `-count-rules` | show how many rules each finding leaves unenforced |
| `-disabled` | also list entries under `disable/` |
| `-o json` | structured output |

Before switching a flagged profile to enforce, run `aa-logprof` to fold the recorded events into rules. Otherwise the first enforced start may fail on a path the service has been using all along.

## Edge cases it handles
- `complain` may sit among other items, as in `flags=(attach_disconnected, complain)`.
- A symlink under `force-complain/` downgrades a profile whose own text says nothing about it.
- Hats and child profiles carry their own flags and are listed as `parent//child`.
- Editor backups and package leftovers like `.dpkg-old` are skipped.

## FAQ
**Are individual rules ever in complain mode?** The mode belongs to a profile, so zehis reports profiles and can count the rules inside them.

**Do explicit `deny` rules still bite while complaining?** Yes, deny rules remain effective, so the count excludes them.

**Why does `aa-status` disagree?** It shows what is loaded in the kernel; zehis shows what is on disk and would load next.

## Limitations
Included abstractions are not expanded when counting rules. Profiles installed by snap or container runtimes elsewhere are missed unless you point the tool at those directories.

## Example report
```
usr.sbin.nginx            flags=(complain)
usr.sbin.sshd//EXEC       child profile, complain
usr.bin.mailer            via force-complain symlink
disabled: usr.sbin.cups-browsed
3 profiles observing only
```

## Testing
An in-memory filesystem drives `go test`, including symlink cases built in a temporary directory.

Contributions adding a flag spelling should include a profile that uses it and one that merely mentions it in a comment.

## Changelog
- 0.9: rule counting
- 0.8: child profile names
- 0.7: detects forced complain links
