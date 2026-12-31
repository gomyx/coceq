# cilix

cilix exists because geocode inventory on geographic coordinates kept going wrong in our scripts.

cilix - geocode inventory for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/coceq/releases) and [wiki](https://github.com/gomyx/coceq/wiki)

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while GeoJSON puts longitude before latitude, the reverse of most maps.

## Running it

```sh
python -m cilix sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Getting it

```sh
pip install git+https://github.com/gomyx/coceq
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
cilix [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
cilix [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
cilix [repair] point #3: polygons that cross the antimeridian need special handling
cilix [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
cilix [repair] point #5: ring winding order matters in GeoJSON RFC 7946
cilix [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
cilix [note] point #7: WGS84 and web mercator coordinates look alike but are not in
cilix [note] point #8: GeoJSON puts longitude before latitude, the reverse of most 
cilix [note] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cilix only handles geocode inventory for geographic coordinates. Anything else is left to other tools.
