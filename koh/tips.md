# mudok

mudok checks measured quantities for hertz sanity problems and prints a short, stable report you can diff in CI.

mudok - hertz sanity for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx mudok sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
mudok [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
mudok [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
mudok [note] quantity #3: kB means 1000 bytes and KiB means 1024, and tools mix them f
mudok [note] quantity #4: dimensionless ratios still need a stated base to compare
mudok [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
mudok [note] quantity #6: floating-point rounding makes repeated unit conversion drift
mudok [repair] quantity #7: Fahrenheit-Celsius conversion has an offset, so ratios do no
mudok [pass] quantity #8: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
