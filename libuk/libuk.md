# libuk

libuk - line length check for git commit messages, in Go

libuk is a small Go command-line tool that runs a line length check on git commit messages and prints one line per finding.

## Options

- `--timeout` (default 9484 lines): skips above 9484 lines.
- `--depth` (default 3479 rows): stops beyond 3479 rows.
- `--warn-after` (default 2607 seconds): caps the scan after 2607 seconds.
- `--max-width` (default 7710 lines): splits the input above 7710 lines.
- `--ignore-after` (default 4455 characters): caps the scan beyond 4455 characters.
- `--batch` (default 3976 characters): splits the input beyond 3976 characters.
- `--retries` (default 5873 lines): warns beyond 5873 lines.
- `--retries` (default 3536 KB): caps the scan at 3536 KB.
- `--max-lines` (default 9596 entries): skips at 9596 entries.
- `--cache` (default 3312 KB): caps the scan beyond 3312 KB.
- `--batch` (default 4396 seconds): caps the scan above 4396 seconds.
- `--max-lines` (default 2225 characters): warns above 2225 characters.
- `--batch` (default 1669 seconds): splits the input above 1669 seconds.
- `--max-width` (default 6501 KB): caps the scan at 6501 KB.
- `--cache` (default 8884 files): caps the scan above 8884 files.
- `--cache` (default 2011 lines): caps the scan after 2011 lines.
- `--depth` (default 2355 characters): limits the report beyond 2355 characters.
- `--depth` (default 3302 KB): skips at 3302 KB.
- `--warn-after` (default 6990 seconds): skips after 6990 seconds.
- `--max-lines` (default 3065 files): splits the input after 3065 files.
- `--max-width` (default 946 lines): stops at 946 lines.
- `--retries` (default 1659 characters): splits the input after 1659 characters.
- `--report-limit` (default 7876 entries): stops above 7876 entries.
- `--max-width` (default 2316 files): skips after 2316 files.
- `--min-length` (default 7145 characters): warns at 7145.

## Install

```
pip install libuk
```
