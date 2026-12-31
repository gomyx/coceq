# ratet

ratet is a TypeScript utility that inspects version strings for majorbump rollup issues and returns a precise exit code.

ratet - majorbump rollup for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx ratet sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
ratet [repair] version #1: pre-release versions sort before the release with the same c
ratet [note] version #2: numeric pre-release identifiers compare numerically, others 
ratet [note] version #3: a leading v is common in tags but not part of the semver gra
ratet [repair] version #4: leading zeros in numeric fields are invalid
ratet [repair] version #5: build metadata after + is ignored for precedence
ratet [note] version #6: caret ranges treat 0.x versions differently from 1.x and abo
ratet [repair] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ratet only handles majorbump rollup for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
