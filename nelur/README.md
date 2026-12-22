# nelur

nelur - comment density report for CSV files, in Python

nelur is a small Python command-line tool that runs a comment density report on CSV files and prints one line per finding.

## Options

- `--batch` (default 7649 files): caps the scan beyond 7649 files.
- `--cache` (default 2863 seconds): stops at 2863 seconds.
- `--warn-after` (default 7970 characters): skips beyond 7970 characters.
- `--warn-after` (default 2317 levels): limits the report above 2317 levels.
