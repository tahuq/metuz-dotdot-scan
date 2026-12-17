# metuz-dotdot-scan

Lint-style dotdot scan checks for file paths, implemented in Python with zero dependencies.

Dotdot scan checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dotdot scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/metuz-dotdot-scan/releases) and [wiki](https://github.com/tahuq/metuz-dotdot-scan/wiki)

## The problem

Path length limits differ between systems and APIs. That alone justifies a check. Add the fact that symlinks can make two different paths point to one file.

## Quick start

```sh
python -m metuz-dotdot-scan sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/metuz-dotdot-scan
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Case-insensitive file systems make Readme.md and README.md collide.

## Example run

```
[FIXABLE] metuz-dotdot-scan path=1 path length limits differ between systems and APIs
[FIXABLE] metuz-dotdot-scan path=2 symlinks can make two different paths point to one file
[WARN] metuz-dotdot-scan path=3 reserved names like CON and NUL cannot be files on Windows
[OK] metuz-dotdot-scan path=4 Windows accepts both slashes but some APIs only one
[WARN] metuz-dotdot-scan path=5 Unicode file names may be stored in NFC or NFD depending on 
[OK] metuz-dotdot-scan path=6 case-insensitive file systems make Readme.md and README.md c
[WARN] metuz-dotdot-scan path=7 path length limits differ between systems and APIs
[FIXABLE] metuz-dotdot-scan path=8 symlinks can make two different paths point to one file
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
