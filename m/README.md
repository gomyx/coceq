# rowuf

rowuf checks TOML files for redefine layout problems and prints a short, stable report you can diff in CI.

rowuf - redefine layout for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rowuf sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, a table cannot be defined twice, even with the same keys.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings.

## Sample output

```
rowuf [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
rowuf [pass] table #2: a table cannot be defined twice, even with the same keys
rowuf [pass] table #3: dotted keys and table headers can define the same table in c
rowuf [note] table #4: local date-times carry no offset and are easy to misread as 
rowuf [repair] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
rowuf [note] table #6: integers are 64-bit, so larger values must be strings
rowuf [repair] table #7: inline tables cannot span multiple lines in TOML 1.0
rowuf [note] table #8: a table cannot be defined twice, even with the same keys
rowuf [pass] table #9: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rowuf only handles redefine layout for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
