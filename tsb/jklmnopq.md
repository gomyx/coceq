# ricic

I wrote ricic after the third time harmony baseline in color values broke a release; it is one Python file.

ricic - harmony baseline for color values, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: sRGB values are gamma-encoded, so averaging them darkens the result. Also, alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m ricic sample.color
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms.

## Sample output

```
ricic [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
ricic [note] color #2: alpha may be written as 0-1 or as a percentage
ricic [note] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
ricic [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
ricic [pass] color #5: named CSS colors differ slightly from X11 names with the sam
ricic [note] color #6: hex colors come in 3, 4, 6 and 8 digit forms
ricic [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
ricic [repair] color #8: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
