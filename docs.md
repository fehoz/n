# ruzik

ruzik is a small Python tool for multiline report on log files: it reads input, reports what it finds, and exits with a clear status code.

ruzik: compact log utility for multiline report (python)


## Links

- [Releases](https://github.com/fehoz/n/releases) and [wiki](https://github.com/fehoz/n/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/n
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ruzik input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because time zones are often implied rather than written. A related trap is that ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools.

## Example report

```
ruzik: line 1: fix - time zones are often implied rather than written
ruzik: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
ruzik: line 3: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
ruzik: line 4: fix - log rotation can split one event across two files
ruzik: line 5: ok - timestamps come in several formats in the same file once ser
ruzik: line 6: warn - multi-line stack traces break line-oriented tools
ruzik: line 7: fix - time zones are often implied rather than written
ruzik: line 8: warn - ANSI colour codes end up in files when a TTY is detected wro
ruzik: line 9: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
