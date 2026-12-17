# dukof

dukof grew out of a script I kept copying between projects to handle burst score in log files.

dukof: compact log utility for burst score (python)


## Links

- [Releases](https://github.com/fehoz/dukof/releases) and [wiki](https://github.com/fehoz/dukof/wiki)

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m dukof input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/dukof
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
dukof: line 1: fix - timestamps come in several formats in the same file once ser
dukof: line 2: ok - multi-line stack traces break line-oriented tools
dukof: line 3: fix - time zones are often implied rather than written
dukof: line 4: ok - log rotation can split one event across two files
dukof: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
dukof: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
dukof: line 7: fix - timestamps come in several formats in the same file once ser
dukof: line 8: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

dukof only handles burst score for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
