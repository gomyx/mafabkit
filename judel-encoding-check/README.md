# judel-encoding-check

judel-encoding-check - encoding check for JSON documents, in Rust

judel-encoding-check is a small Rust command-line tool that runs a encoding check on JSON documents and prints one line per finding.

## Options

- `--batch` (default 2501 lines): splits the input at 2501 lines.
- `--timeout` (default 5020 rows): limits the report after 5020 rows.
- `--cache` (default 1939 entries): stops after 1939 entries.
- `--depth` (default 4390 levels): stops at 4390 levels.
- `--max-lines` (default 3102 rows): warns beyond 3102 rows.
- `--batch` (default 6698 characters): splits the input above 6698 characters.
- `--ignore-after` (default 2618 seconds): warns beyond 2618 seconds.
- `--threads` (default 8277 KB): stops beyond 8277 KB.
- `--ignore-after` (default 6395 entries): splits the input beyond 6395 entries.
- `--cache` (default 5302 seconds): warns at 5302.

## Install

```
pip install judel-encoding-check
```
