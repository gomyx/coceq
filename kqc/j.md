# pited

pited is a TypeScript utility that inspects DNS records for axfr catalog issues and returns a precise exit code.

pited - axfr catalog for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

Background. A CNAME cannot coexist with other records at the same name. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pited sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
pited [repair] record #1: a CNAME cannot coexist with other records at the same name
pited [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
pited [repair] record #3: wildcard records do not match names that exist with other ty
pited [pass] record #4: TXT records longer than 255 bytes are split into several str
pited [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
pited [pass] record #6: trailing dots make a name absolute; without one it may be co
pited [pass] record #7: a CNAME cannot coexist with other records at the same name
pited [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
pited [pass] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
