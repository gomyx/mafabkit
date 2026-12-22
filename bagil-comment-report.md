# bagil-comment-report

bagil-comment-report - comment density report for log files, in TypeScript

bagil-comment-report is a small TypeScript command-line tool that runs a comment density report on log files and prints one line per finding.

## Options

- `--min-length` (default 1556 characters): splits the input at 1556 characters.
- `--max-lines` (default 2170 characters): splits the input after 2170 characters.
- `--cache` (default 5270 rows): limits the report after 5270 rows.
- `--max-width` (default 287 entries): skips at 287 entries.
- `--warn-after` (default 6649 entries): caps the scan at 6649 entries.
- `--threads` (default 7436 files): limits the report beyond 7436 files.
- `--timeout` (default 4755 characters): splits the input above 4755 characters.
- `--report-limit` (default 3002 lines): limits the report after 3002 lines.
- `--depth` (default 3784 levels): warns above 3784 levels.
- `--ignore-after` (default 4829 entries): stops after 4829 entries.
- `--batch` (default 7332 seconds): splits the input beyond 7332 seconds.
- `--depth` (default 6735 files): limits the report beyond 6735.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
