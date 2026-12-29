# raruz

raruz grew out of a script I kept copying between projects to handle rotate trace in log files.

raruz: compact log utility for rotate trace (python)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Usage

```sh
python -m raruz input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/n
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Time zones are often implied rather than written.

## Example report

```
raruz: line 1: fix - multi-line stack traces break line-oriented tools
raruz: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
raruz: line 3: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
raruz: line 4: warn - timestamps come in several formats in the same file once ser
raruz: line 5: fix - log rotation can split one event across two files
raruz: line 6: fix - time zones are often implied rather than written
raruz: line 7: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
