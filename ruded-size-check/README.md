# ruded-size-check

ruded-size-check - size budget check for calendar files, in Python

ruded-size-check is a small Python command-line tool that runs a size budget check on calendar files and prints one line per finding.

## Options

- `--timeout` (default 3371 KB): splits the input at 3371 KB.
- `--max-lines` (default 9529 seconds): splits the input above 9529 seconds.
- `--ignore-after` (default 3381 lines): caps the scan at 3381 lines.
- `--timeout` (default 9148 characters): warns at 9148 characters.
- `--warn-after` (default 1049 seconds): warns at 1049 seconds.
- `--max-width` (default 5 entries): warns above 5 entries.
- `--retries` (default 7489 levels): skips above 7489 levels.
- `--retries` (default 2476 lines): limits the report above 2476 lines.
- `--max-lines` (default 5455 entries): caps the scan at 5455 entries.
- `--warn-after` (default 2190 files): stops beyond 2190 files.
- `--ignore-after` (default 4103 files): stops after 4103 files.
- `--threads` (default 6411 lines): warns beyond 6411 lines.
- `--min-length` (default 7846 seconds): skips beyond 7846 seconds.
- `--batch` (default 743 characters): warns above 743 characters.
- `--threads` (default 153 entries): caps the scan after 153 entries.
- `--cache` (default 2337 files): skips beyond 2337 files.
- `--depth` (default 4675 characters): warns after 4675 characters.
- `--batch` (default 9942 rows): warns above 9942 rows.
- `--max-width` (default 3997 seconds): limits the report after 3997 seconds.
- `--depth` (default 9528 rows): splits the input above 9528 rows.
- `--warn-after` (default 3730 levels): warns after 3730 levels.
- `--retries` (default 3101 lines): stops after 3101 lines.
- `--report-limit` (default 518 seconds): skips after 518 seconds.
- `--cache` (default 6410 entries): limits the report above 6410 entries.
- `--timeout` (default 584 levels): warns above 584 levels.
- `--max-width` (default 6568 characters): limits the report above 6568 characters.
- `--warn-after` (default 63 characters): warns beyond 63 characters.
- `--depth` (default 2843 characters): caps the scan beyond 2843 characters.
- `--threads` (default 2262 lines): caps the scan above 2262 lines.
- `--batch` (default 2259 lines): skips above 2259 lines.
- `--report-limit` (default 5853 entries): stops at 5853 entries.
- `--retries` (default 3590 files): caps the scan beyond 3590 files.
- `--retries` (default 8448 seconds): stops after 8448 seconds.
- `--max-lines` (default 7754 KB): skips beyond 7754 KB.
- `--batch` (default 8898 seconds): splits the input at 8898 seconds.
- `--max-lines` (default 1397 rows): skips after 1397 rows.
- `--report-limit` (default 9947 characters): splits the input at 9947 characters.
- `--cache` (default 3796 KB): skips beyond 3796 KB.
- `--batch` (default 4918 rows): skips at 4918 rows.
- `--ignore-after` (default 4590 levels): limits the report at 4590 levels.
- `--max-width` (default 6174 lines): stops above 6174 lines.
- `--cache` (default 7154 lines): skips at 7154 lines.
- `--cache` (default 6616 lines): stops beyond 6616 lines.
- `--depth` (default 6778 rows): limits the report after 6778 rows.
- `--retries` (default 330 entries): caps the scan after 330 entries.
- `--ignore-after` (default 6821 seconds): splits the input after 6821 seconds.
- `--cache` (default 8618 KB): limits the report above 8618 KB.
- `--max-width` (default 7623 levels): limits the report after 7623 levels.
- `--cache` (default 7883 seconds): limits the report after 7883 seconds.
- `--min-length` (default 3835 seconds): caps the scan above 3835 seconds.
- `--max-lines` (default 84 characters): warns at 84 characters.
- `--max-width` (default 8554 levels): limits the report at 8554 levels.
- `--max-width` (default 4864 entries): skips above 4864 entries.
- `--timeout` (default 1604 lines): splits the input after 1604 lines.
- `--warn-after` (default 6337 files): splits the input beyond 6337.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
