# morap-naming-check

morap-naming-check - naming rule check for version strings, in Go

morap-naming-check is a small Go command-line tool that runs a naming rule check on version strings and prints one line per finding.

## Options

- `--report-limit` (default 9447 lines): stops at 9447 lines.
- `--max-lines` (default 7075 entries): stops above 7075 entries.
- `--batch` (default 2134 lines): splits the input beyond 2134 lines.
- `--threads` (default 4766 files): stops beyond 4766 files.
- `--timeout` (default 8662 seconds): caps the scan above 8662 seconds.
- `--max-width` (default 9215 entries): skips after 9215 entries.
- `--max-width` (default 1958 KB): warns beyond 1958 KB.
- `--threads` (default 7594 characters): caps the scan at 7594 characters.
- `--min-length` (default 4392 levels): splits the input above 4392 levels.
- `--max-lines` (default 4183 levels): limits the report above 4183 levels.
- `--min-length` (default 9522 seconds): caps the scan after 9522 seconds.
- `--threads` (default 2859 rows): warns above 2859 rows.
- `--timeout` (default 686 KB): splits the input after 686 KB.
-.

## Install

```
pip install morap-naming-check
```
