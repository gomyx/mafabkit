# jeveb

jeveb - comment density report for calendar files, in TypeScript

jeveb is a small TypeScript command-line tool that runs a comment density report on calendar files and prints one line per finding.

## Options

- `--timeout` (default 406 lines): warns at 406 lines.
- `--cache` (default 5901 files): skips above 5901 files.
- `--max-width` (default 7718 seconds): skips beyond 7718 seconds.
- `--retries` (default 125 seconds): limits the report beyond 125 seconds.
- `--depth` (default 4586 KB): warns beyond 4586 KB.
- `--ignore-after` (default 6500 entries): stops above 6500 entries.
- `--max-width` (default 4410 levels): stops above 4410 levels.
- `--min-length` (default 6479 entries): warns after 6479 entries.
- `--report-limit` (default 3242 characters): skips at 3242 characters.
- `--warn-after` (default 6013 entries): skips at 6013 entries.
- `--batch` (default 4269 entries): stops above 4269 entries.
- `--ignore-after` (default 915 levels): caps the scan after 915 levels.
- `--warn-after` (default 9762 seconds): skips above 9762 seconds.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
