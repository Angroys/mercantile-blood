# mercantile-blood: a port of the Python library mercantile in Blood

mercantile-blood is an independent port of part of the Python library [mercantile](https://github.com/mapbox/mercantile) 1.2.1 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: web map tiles, their bounds and quadkeys. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`tile`, `tiles`, `bounds`, `ul`, `xy`, `xy_bounds`, `lnglat`, `quadkey`, `quadkey_to_tile`, `parent`, `children`, `neighbors`, `bounding_tile` and `simplify`

**Limits:** No GeoJSON functions and no command line. Zoom 0 to 30 (28 for `simplify`). Tile numbers are exact, and coordinates are equal within a relative difference of 1e-12. `simplify` gains from a better method, and `parent` is plain Python.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/mercantile-blood.git
cd mercantile-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("mercantile")
```

## Tests

3 tests in Blood, and 3228 cases with the same result as the original. The port refused 55 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Tile for each of 500 places | 0.759 | 1.25 | 1.6 times slower |
| Bounds of 500 tiles | 0.935 | 1.68 | 1.8 times slower |
| All 1,190 tiles in a box | 0.545 | 0.341 | 1.6 times faster |
| Simplify 1,190 tiles | 71.9 | 0.945 | 76 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can mercantile-blood replace the Python library mercantile?

Only for the part it covers: `tile`, `tiles`, `bounds`, `ul`, `xy`, `xy_bounds`, `lnglat`, `quadkey`, `quadkey_to_tile`, `parent`, `children`, `neighbors`, `bounding_tile` and `simplify`. No GeoJSON functions and no command line. Zoom 0 to 30 (28 for `simplify`). Tile numbers are exact, and coordinates are equal within a relative difference of 1e-12. `simplify` gains from a better method, and `parent` is plain Python. For input it does not cover it stops with an error. You build it yourself, and importing mercantile still loads the original.

### Is mercantile-blood faster than mercantile?

In the main task (Tile for each of 500 places) this project measured 0.759 ms for the original and 1.25 ms for the Blood version, which is 1.6 times slower. 2 of the 4 measured tasks were slower.

### Does mercantile-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
