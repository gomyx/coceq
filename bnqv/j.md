# wubid

wubid exists because nocache baseline on Dockerfiles kept going wrong in our scripts.

wubid - nocache baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wubid sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, the latest tag is mutable and breaks reproducible builds.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
wubid [note] instruction #1: a .dockerignore file controls what reaches the build context
wubid [pass] instruction #2: the latest tag is mutable and breaks reproducible builds
wubid [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
wubid [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
wubid [repair] instruction #5: each RUN line creates a layer, so cleanup in a later line do
wubid [note] instruction #6: build arguments declared before FROM are only visible to FRO
wubid [note] instruction #7: a .dockerignore file controls what reaches the build context
wubid [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
