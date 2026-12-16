# tubak

tubak is a Python utility that inspects email addresses and headers for subject decode issues and returns a precise exit code.

tubak - subject decode for email addresses and headers, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about subject decode
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/tubak/releases) and [wiki](https://github.com/gomyx/tubak/wiki)

## Motivation

It is easy to assume this is solved. It is not: header lines must be folded under 998 characters, while display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/tubak
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tubak sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
tubak [repair] address #1: header lines must be folded under 998 characters
tubak [note] address #2: display names with commas must be quoted
tubak [note] address #3: the local part is case-sensitive by spec but almost never in
tubak [pass] address #4: plus addressing (user+tag) is supported by many providers bu
tubak [repair] address #5: a valid syntax says nothing about whether the mailbox exists
tubak [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
tubak [note] address #7: header lines must be folded under 998 characters
tubak [repair] address #8: display names with commas must be quoted
tubak [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
