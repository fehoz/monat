# monat

monat grew out of a script I kept copying between projects to handle lfs audit in Git repositories.

monat: compact git utility for lfs audit (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about lfs audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/monat/releases) and [wiki](https://github.com/fehoz/monat/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/monat
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m monat input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N refs |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because default branch names vary between main, master and others. A related trap is that commit dates and author dates differ after a rebase.

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Merged branches are not always deleted on the remote.
- Shallow clones hide history that age checks depend on.
- Branch names can contain slashes, which look like paths.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Default branch names vary between main, master and others. Commit dates and author dates differ after a rebase. Tags can be lightweight or annotated, with different metadata. Merged branches are not always deleted on the remote. Shallow clones hide history that age checks depend on. Branch names can contain slashes, which look like paths.

## Example report

```
monat: ref 1: warn - default branch names vary between main, master and others
monat: ref 2: warn - commit dates and author dates differ after a rebase
monat: ref 3: fix - tags can be lightweight or annotated, with different metadat
monat: ref 4: ok - merged branches are not always deleted on the remote
monat: ref 5: fix - shallow clones hide history that age checks depend on
monat: ref 6: fix - branch names can contain slashes, which look like paths
monat: ref 7: fix - default branch names vary between main, master and others
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
