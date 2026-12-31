# xizip

I wrote xizip after the third time hlg baseline in color values broke a release; it is one Python file.

xizip - hlg baseline for color values, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m xizip sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while sRGB values are gamma-encoded, so averaging them darkens the result.

## What it catches

- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- WCAG contrast uses relative luminance, not perceived lightness.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
xizip [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
xizip [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
xizip [repair] color #3: named CSS colors differ slightly from X11 names with the sam
xizip [repair] color #4: hex colors come in 3, 4, 6 and 8 digit forms
xizip [repair] color #5: WCAG contrast uses relative luminance, not perceived lightne
xizip [repair] color #6: alpha may be written as 0-1 or as a percentage
xizip [repair] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xizip only handles hlg baseline for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
