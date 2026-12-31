# vugoj

vugoj exists because tint catalog on color values kept going wrong in our scripts.

vugoj - tint catalog for color values, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vugoj sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
vugoj [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
vugoj [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
vugoj [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
vugoj [repair] color #4: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vugoj only handles tint catalog for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
