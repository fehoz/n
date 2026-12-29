# xufig

This repository holds xufig, a dependency-free Python helper that makes seq lint on SQL statements predictable.

xufig: compact sql utility for seq lint (python)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Why

Two details cause most bugs here. First, comments can hide parts of a statement from naive splitters. Second, NULL comparisons need IS NULL, not =.

## Usage

```sh
python -m xufig input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Keywords are case-insensitive but identifiers may not be.
- String literals may contain semicolons.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- A trailing semicolon is optional in some clients and required in others.

## Install

```sh
pip install git+https://github.com/fehoz/n
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed statement; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. Keywords are case-insensitive but identifiers may not be. String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). A trailing semicolon is optional in some clients and required in others.

## Example report

```
xufig: statement 1: fix - comments can hide parts of a statement from naive splitters
xufig: statement 2: fix - NULL comparisons need IS NULL, not =
xufig: statement 3: warn - keywords are case-insensitive but identifiers may not be
xufig: statement 4: fix - string literals may contain semicolons
xufig: statement 5: ok - identifier quoting differs between dialects (double quotes, 
xufig: statement 6: fix - a trailing semicolon is optional in some clients and require
xufig: statement 7: fix - comments can hide parts of a statement from naive splitters
xufig: statement 8: warn - NULL comparisons need IS NULL, not =
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

xufig only handles seq lint for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
