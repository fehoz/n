# tadod

tadod is a small Python tool for dup trace on CSV files: it reads input, reports what it finds, and exits with a clear status code.

tadod: compact csv utility for dup trace (python)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Usage

```sh
python -m tadod input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.

## Install

```sh
pip install git+https://github.com/fehoz/n
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N rows |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row.

## Example report

```
tadod: row 1: fix - Excel adds a BOM and may use semicolons in some locales
tadod: row 2: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
tadod: row 3: warn - numeric-looking IDs lose leading zeros when opened in spread
tadod: row 4: warn - header names often differ only in case, spaces or punctuatio
tadod: row 5: warn - mixed line endings appear when files are concatenated
tadod: row 6: fix - empty trailing columns change the field count per row
tadod: row 7: warn - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

tadod only handles dup trace for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
