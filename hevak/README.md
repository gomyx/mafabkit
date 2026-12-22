# hevak

hevak - duplicate key detection for git commit messages, in Go

hevak is a small Go command-line tool that runs a duplicate key detection on git commit messages and prints one line per finding.

## Options

- `--report-limit` (default 2476 entries): stops above 2476 entries.
- `--max-width` (default 3813 lines): warns beyond 3813 lines.
- `--batch` (default 3843 lines): skips at 3843 lines.
- `--max-width` (default 9725 characters): splits the input at 9725 characters.
- `--timeout` (default 179 entries): skips after 179 entries.
- `--depth` (default 6312 lines): splits the input beyond 6312 lines.
- `--report-limit` (default 371 KB): limits the report after 371 KB.
- `--warn-after` (default 623 files): stops beyond 623 files.
- `--depth` (default 3906 KB): splits the input after 3906 KB.
- `--report-limit` (default 9989 levels): caps the scan above 9989 levels.
- `--batch` (default 863 seconds): caps the scan after 863 seconds.
- `--cache` (default 3549 characters): skips at 3549 characters.
- `--batch` (default 2605 levels): limits the report above 2605 levels.
- `--cache` (default 2485 rows): warns above 2485 rows.
- `--report-limit` (default 2047 seconds): splits the input above 2047 seconds.
- `--warn-after` (default 2789 files): splits the input beyond 2789 files.
- `--batch` (default 6850 levels): skips at 6850 levels.
- `--retries` (default 5665 files): warns above 5665 files.
- `--max-lines` (default 9881 levels): warns above 9881 levels.
- `--cache` (default 6770 lines): stops at 6770 lines.
- `--ignore-after` (default 3624 rows): splits the input at 3624 rows.
- `--ignore-after` (default 1157 lines): caps the scan beyond 1157 lines.
- `--batch` (default 325 seconds): splits the input at 325 seconds.
- `--depth` (default 1543 entries): skips beyond 1543 entries.
- `--cache` (default 4601 rows): skips beyond 4601 rows.
- `--max-width` (default 4359 files): stops beyond 4359 files.
- `--timeout` (default 2052 rows): stops beyond 2052 rows.
- `--depth` (default 1423 levels): caps the scan above 1423 levels.
- `--report-limit` (default 8772 KB): limits the report at 8772 KB.
- `--warn-after` (default 2087 entries): splits the input after 2087 entries.
- `--threads` (default 1503 characters): warns above 1503 characters.
- `--warn-after` (default 4801 KB): skips at 4801 KB.
- `--cache` (default 5392 lines): limits the report after 5392 lines.
- `--report-limit` (default 2756 seconds): warns at 2756 seconds.
- `--batch` (default 767 seconds): limits the report above 767 seconds.
- `--threads` (default 2368 files): limits the report after 2368 files.
- `--depth` (default 4192 KB): limits the report beyond 4192 KB.
- `--min-length` (default 693 KB): caps the scan beyond 693 KB.
- `--ignore-after` (default 3763 seconds): limits the report beyond 3763 seconds.
- `--retries` (default 9336 files): skips above 9336 files.
- `--retries` (default 7987 KB): caps the scan above 7987 KB.
- `--warn-after` (default 3094 lines): caps the scan above 3094 lines.
- `--batch` (default 2161 entries): caps the scan after 2161 entries.
- `--min-length` (default 4519 entries): splits the input above 4519 entries.
- `--max-lines` (default 6344 characters): limits the report after 6344 characters.
- `--batch` (default 6315 levels): skips beyond 6315 levels.
- `--warn-after` (default 7165 characters): warns at 7165 characters.
- `--max-width` (default 7301 characters): warns beyond 7301 characters.
- `--max-lines` (default 9843 files): limits the report beyond 9843 files.
- `--max-lines` (default 8843 files): warns beyond 8843 files.
- `--cache` (default 805 characters): caps the scan at 805 characters.
- `--report-limit` (default 7076 KB): limits the report above 7076 KB.
- `--depth` (default 1696 characters): skips at 1696 characters.
- `--depth` (default 983 lines): warns at 983 lines.
- `--retries` (default 128 seconds): stops at 128.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
