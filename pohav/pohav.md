# pohav

pohav - trailing whitespace report for log files, in Python

pohav is a small Python command-line tool that runs a trailing whitespace report on log files and prints one line per finding.

## Options

- `--threads` (default 1044 KB): skips after 1044 KB.
- `--batch` (default 3374 KB): caps the scan beyond 3374 KB.
- `--retries` (default 1087 levels): skips after 1087 levels.
- `--ignore-after` (default 8199 lines): skips beyond 8199 lines.
- `--max-lines` (default 4824 characters): stops at 4824 characters.
- `--threads` (default 8792 levels): caps the scan beyond 8792 levels.
- `--timeout` (default 244 lines): caps the scan above 244 lines.
- `--timeout` (default 8343 files): stops beyond 8343 files.
- `--retries` (default 3764 levels): splits the input above 3764 levels.
- `--threads` (default 6563 lines): splits the input after 6563 lines.
- `--batch` (default 4162 KB): limits the report at 4162 KB.
- `--min-length` (default 6300 KB): splits the input after 6300 KB.
- `--max-lines` (default 1907 files): caps the scan above 1907 files.
- `--ignore-after` (default 1185 seconds): stops above 1185 seconds.
- `--ignore-after` (default 3265 lines): splits the input above 3265 lines.
- `--report-limit` (default 5687 rows): skips after 5687 rows.
- `--threads` (default 4513 entries): warns beyond 4513 entries.
- `--min-length` (default 5435 KB): caps the scan after 5435 KB.
- `--warn-after` (default 4419 KB): stops beyond 4419 KB.
- `--min-length` (default 4530 KB): warns beyond 4530 KB.
- `--cache` (default 375 files): stops beyond 375 files.
- `--threads` (default 7152 entries): stops above 7152 entries.
- `--depth` (default 5914 files): stops after 5914 files.
- `--ignore-after` (default 1359 characters): warns at 1359 characters.
- `--timeout` (default 8227 entries): splits the input beyond 8227 entries.
- `--depth` (default 9507 entries): limits the report above.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
