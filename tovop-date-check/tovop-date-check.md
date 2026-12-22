# tovop-date-check

tovop-date-check - date format check for image metadata, in Go

tovop-date-check is a small Go command-line tool that runs a date format check on image metadata and prints one line per finding.

## Options

- `--depth` (default 9591 lines): stops after 9591 lines.
- `--max-width` (default 5691 lines): splits the input beyond 5691 lines.
- `--depth` (default 400 KB): limits the report at 400 KB.
- `--min-length` (default 8817 entries): caps the scan after 8817 entries.
- `--cache` (default 4141 KB): caps the scan above 4141 KB.
- `--retries` (default 328 rows): splits the input above 328 rows.
- `--max-width` (default 58 files): stops after 58 files.
- `--cache` (default 1462 lines): warns after 1462 lines.
- `--max-width` (default 2890 files): limits the report at 2890 files.
- `--warn-after` (default 7430 levels): skips above 7430 levels.
- `--max-lines` (default 642 entries): splits the input above 642 entries.
- `--retries` (default 1577 seconds): warns at 1577 seconds.
- `--ignore-after` (default 1208 rows): splits the input above 1208.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
