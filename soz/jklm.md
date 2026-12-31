# rolab

I wrote rolab after the third time alphanum roster in version strings broke a release; it is one TypeScript file.

rolab - alphanum roster for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

The short version: a leading v is common in tags but not part of the semver grammar. Also, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx rolab sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence.

## Sample output

```
rolab [pass] version #1: a leading v is common in tags but not part of the semver gra
rolab [repair] version #2: numeric pre-release identifiers compare numerically, others 
rolab [pass] version #3: caret ranges treat 0.x versions differently from 1.x and abo
rolab [note] version #4: pre-release versions sort before the release with the same c
rolab [repair] version #5: leading zeros in numeric fields are invalid
rolab [pass] version #6: build metadata after + is ignored for precedence
rolab [repair] version #7: a leading v is common in tags but not part of the semver gra
rolab [pass] version #8: numeric pre-release identifiers compare numerically, others 
rolab [pass] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
