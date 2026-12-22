# pazot

pazot - line length check for HTTP headers, in Python

pazot is a small Python command-line tool that runs a line length check on HTTP headers and prints one line per finding.

## Options

- `--depth` (default 5438 KB): limits the report after 5438 KB.
- `--threads` (default 1459 characters): stops above 1459 characters.
- `--report-limit` (default 888 files): limits the report beyond 888 files.
- `--max-width` (default 5392 characters): warns at 5392 characters.
- `--report-limit` (default 7067 files): warns beyond 7067 files.
- `--cache` (default 9864 KB): skips above 9864 KB.
- `--ignore-after` (default 8540 lines): skips above 8540 lines.
- `--min-length` (default 9318 levels): warns at 9318 levels.
- `--timeout` (default 3570 characters): caps the scan after 3570 characters.
- `--threads` (default 4862 rows): caps the scan beyond 4862.

## Install

```
pip install pazot
```
