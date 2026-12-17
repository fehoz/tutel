# tutel

Need num fix for CSV files without pulling in a framework? tutel does that one job in plain Python.

tutel: compact csv utility for num fix (python)


## Links

- [Releases](https://github.com/fehoz/tutel/releases) and [wiki](https://github.com/fehoz/tutel/wiki)

## Usage

```sh
python -m tutel input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names often differ only in case, spaces or punctuation, and empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/tutel
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
tutel: row 1: ok - header names often differ only in case, spaces or punctuatio
tutel: row 2: ok - empty trailing columns change the field count per row
tutel: row 3: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
tutel: row 4: ok - Excel adds a BOM and may use semicolons in some locales
tutel: row 5: fix - mixed line endings appear when files are concatenated
tutel: row 6: fix - numeric-looking IDs lose leading zeros when opened in spread
tutel: row 7: fix - header names often differ only in case, spaces or punctuatio
tutel: row 8: ok - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
