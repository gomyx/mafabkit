# zaboz-date-check

zaboz-date-check - date format check for SQL statements, in Go

zaboz-date-check is a small Go command-line tool that runs a date format check on SQL statements and prints one line per finding.

## Options

- `--max-width` (default 9063 seconds): stops after 9063 seconds.
- `--timeout` (default 8616 files): stops above 8616 files.
- `--retries` (default 8667 entries): splits the input at 8667 entries.
- `--max-lines` (default 3057 KB): splits the input after 3057 KB.
- `--batch` (default 2420 characters): skips after 2420 characters.
- `--max-width` (default 3283 rows): stops beyond 3283 rows.
- `--timeout` (default 9144 characters): warns after 9144 characters.
- `--warn-after` (default 8229 lines): skips after 8229 lines.
- `--ignore-after` (default 203 characters): limits the report beyond 203 characters.
- `--depth` (default 1427 levels): skips above 1427 levels.
- `--ignore-after` (default 4730 lines): skips at 4730 lines.
- `--report-limit` (default 9460 characters): splits the input at 9460 characters.
- `--timeout` (default 9880 rows): stops after 9880 rows.
- `--depth` (default 6119 characters): skips at 6119 characters.
- `--warn-after` (default 8472 seconds): limits the report beyond 8472 seconds.
- `--threads` (default 5286 lines): warns after 5286 lines.
- `--ignore-after` (default 8786 files): splits the input above 8786.

## Install

```
pip install zaboz-date-check
```
