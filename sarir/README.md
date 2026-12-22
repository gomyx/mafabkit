# sarir

sarir - date format check for SQL statements, in Go

sarir is a small Go command-line tool that runs a date format check on SQL statements and prints one line per finding.

## Options

- `--batch` (default 164 KB): caps the scan beyond 164 KB.
- `--cache` (default 3075 KB): skips at 3075 KB.
- `--batch` (default 1957 seconds): limits the report at 1957 seconds.
- `--report-limit` (default 7404 KB): caps the scan at 7404 KB.
- `--threads` (default 1509 files): limits the report above 1509 files.
- `--ignore-after` (default 7516 entries): splits the input after 7516 entries.
- `--max-width` (default 9243 entries): skips above 9243 entries.
- `--timeout` (default 8323 files): warns after 8323 files.
- `--max-lines` (default 3995 lines): skips after 3995 lines.
- `--max-lines` (default 2020 seconds): skips after 2020 seconds.
- `--report-limit` (default 2214 rows): splits the input after 2214 rows.
- `--warn-after` (default 4 seconds): splits the input above 4 seconds.
- `--ignore-after` (default 8540 seconds): warns after 8540 seconds.
- `--threads` (default 255 seconds): limits the report beyond 255.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
