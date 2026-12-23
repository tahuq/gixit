# tagof

tagof scans sudoers files for passwordless grants on wide-open commands, noting that a `NOPASSWD:` tag carries along a command list.

Know exactly who can become root without typing anything.

## Why
The tag is sticky: in `NOPASSWD: /usr/bin/id, /bin/bash`, both entries skip the prompt, although a reviewer may read it as covering only the first. An innocent-looking editor or interpreter in that list is a full shell in disguise.

## Install
```sh
python -m pip install --user .
```

## Usage
```sh
sudo tagof /etc/sudoers
```
```python
import tagof

for grant in tagof.audit("/etc/sudoers"):
    if grant.severity == "high":
        print(grant.who, grant.command, grant.why)
```
It exits 0 when nothing broad is found, 1 for findings, and 2 if a line defeats the parser.

Keep accepted exceptions in the job definition with a comment explaining each one, so the next audit does not have to rediscover why `ci` was allowed to restart its own runner.

## Options
| Flag | Behaviour |
|---|---|
| `--risky FILE` | replace the list of shell-capable programs |
| `--allow USER:CMD` | accept one documented exception |
| `--threshold low\|high` | minimum severity that affects the exit status |
| `--hostname NAME` | evaluate only rules applying to this host |
| `--show-aliases` | print how each alias expanded |

Treat high findings as questions for the rule's owner: which single action did they need? Replacing a shell or editor grant with an exact command line, or using `sudoedit` for file changes, usually answers it.

## Edge cases it handles
- `Cmnd_Alias`, `User_Alias` and nested aliases are expanded before judging breadth.
- A later `PASSWD:` in the same list ends the exemption for what follows.
- A command given without arguments permits any arguments, while a trailing `""` permits none.
- `@includedir` ignores backup-like filenames (a trailing `~`, or any dot) exactly as sudo does, and tagof tells you which ones.

## FAQ
**Is `systemctl restart nginx` flagged?** No, the arguments pin it to one action. Bare `systemctl` would be.

**Why are wildcards rated high?** A `*` in arguments can match spaces, so extra options slip through.

**Must it run as root?** Only to read the live files. A copy checked into a repository needs no privilege.

## Limitations
LDAP-stored rules are not fetched. Breadth is judged from a curated program list, so a custom script that spawns shells goes unnoticed unless you list it.

## Example report
```
HIGH  %ops     ALL                         via alias ADMIN_ALL
HIGH  deploy   /usr/bin/vim /etc/app.conf  editor allows shell escape
HIGH  ci       /bin/bash                   inherited NOPASSWD tag
LOW   backup   /usr/bin/rsync *            wildcard arguments
4 passwordless grants of concern
```

## Testing
The suite (`pytest`) feeds synthetic policy snippets through the parser and compares the severity of each grant.

Validate edited files with `visudo -cf` as a separate step; tagof assumes the syntax is already sound.

## Changelog
- 1.3: alias expansion report
- 1.2: argument-aware rating
- 1.1: include directory rules
