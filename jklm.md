# xudov

I wrote xudov after the third time minimum measure in DNS records broke a release; it is one TypeScript file.

xudov - minimum measure for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Running it

```sh
npx xudov sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: SPF allows at most 10 DNS lookups during evaluation, while trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/coceq
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
xudov [note] record #1: SPF allows at most 10 DNS lookups during evaluation
xudov [repair] record #2: trailing dots make a name absolute; without one it may be co
xudov [pass] record #3: a CNAME cannot coexist with other records at the same name
xudov [pass] record #4: wildcard records do not match names that exist with other ty
xudov [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
xudov [pass] record #6: TXT records longer than 255 bytes are split into several str
xudov [pass] record #7: SPF allows at most 10 DNS lookups during evaluation
xudov [note] record #8: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
