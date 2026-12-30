# salak

salak, the jozavem release, is the bupukus release, is a tool for when you want invoice total on monetary amounts to fail loudly in CI instead of quietly in production.

Invoice total checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about invoice total
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dodul/releases) and [wiki](https://github.com/tahuq/dodul/wiki)

## Quick start

```sh
python -m salak sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/tahuq/dodul
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Splitting an amount three ways must place the leftover cent somewhere.
- ISO 4217 codes change when currencies are redenominated.
- Floating-point arithmetic cannot represent most decimal cents exactly.
- A symbol like $ is shared by many currencies.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Common questions

**Large inputs?**
It reads amounts incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Rounding rules (half-even vs half-up) change totals. Currencies have different minor units: JPY has none, KWD has three. Splitting an amount three ways must place the leftover cent somewhere. ISO 4217 codes change when currencies are redenominated. Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies.

## Example run

```
[FIXABLE] salak amount=1 rounding rules (half-even vs half-up) change totals
[FIXABLE] salak amount=2 currencies have different minor units: JPY has none, KWD has
[FIXABLE] salak amount=3 splitting an amount three ways must place the leftover cent 
[OK] salak amount=4 ISO 4217 codes change when currencies are redenominated
[OK] salak amount=5 floating-point arithmetic cannot represent most decimal cent
[WARN] salak amount=6 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
