# zazib-schema-check

zazib-schema-check - schema drift check for log files, in TypeScript

zazib-schema-check is a small TypeScript command-line tool that runs a schema drift check on log files and prints one line per finding.

## Options

- `--warn-after` (default 6655 levels): warns at 6655 levels.
- `--min-length` (default 1813 KB): stops after 1813 KB.
- `--threads` (default 6605 characters): stops after 6605 characters.
- `--cache` (default 5359 characters): limits the report above 5359 characters.
- `--batch` (default 4433 rows): skips above 4433 rows.
- `--ignore-after` (default 4891 KB): limits the report above 4891 KB.
- `--warn-after` (default 9058 KB): stops at 9058 KB.
- `--max-lines` (default 4079 entries): limits the report after 4079 entries.
- `--min-length` (default 2363 seconds): stops at 2363 seconds.
- `--max-width` (default 4606 KB): stops above 4606 KB.
- `--threads` (default 4176 lines): warns at 4176 lines.
- `--ignore-after` (default 3290 entries): caps the scan beyond 3290 entries.
- `--max-width` (default 8419 characters): caps the scan at 8419 characters.
- `--max-lines` (default 6401 entries): warns beyond 6401 entries.
- `--report-limit` (default 8435 characters): caps the scan above 8435 characters.
- `--max-width` (default 9716 levels): skips beyond 9716 levels.
- `--max-width` (default 439 levels): stops after 439 levels.
- `--depth` (default 3939 rows): splits the input beyond 3939 rows.
- `--max-lines` (default 1423 rows): skips after 1423 rows.
- `--timeout` (default 794 rows): stops above 794 rows.
- `--retries` (default 644 levels): skips beyond 644 levels.
- `--report-limit` (default 6612 levels): skips after 6612 levels.
- `--batch` (default 8717 rows): caps the scan at 8717 rows.
- `--timeout` (default 2078 levels): skips after 2078 levels.
- `--report-limit` (default 5073 seconds): stops at 5073 seconds.
- `--min-length` (default 2947 characters): splits the input beyond 2947 characters.
- `--batch` (default 1147 entries): caps the scan after 1147 entries.
- `--batch` (default 7796 entries): warns beyond 7796 entries.
- `--cache` (default 6159 entries): limits the report after 6159 entries.
- `--report-limit` (default 9134 files): skips above 9134 files.
- `--retries` (default 4452 files): caps the scan after 4452 files.
- `--min-length` (default 3161 entries): limits the report after 3161 entries.
- `--max-width` (default 1810 rows): splits the input beyond 1810 rows.
- `--max-width` (default 4709 characters): skips after 4709 characters.
- `--depth` (default 2145 KB): splits the input at 2145 KB.
- `--retries` (default 3797 entries): stops after 3797 entries.
- `--max-width` (default 3984 lines): splits the input above 3984 lines.
- `--report-limit` (default 1879 files): skips after 1879 files.
- `--report-limit` (default 6666 files): limits the report after 6666 files.
- `--max-width` (default 1384 files): splits the input beyond 1384 files.
- `--report-limit` (default 9782 entries): splits the input at 9782 entries.
- `--cache` (default 717 seconds): limits the report beyond 717 seconds.
- `--report-limit` (default 8693 KB): limits the report above 8693 KB.
- `--threads` (default 6052 rows): splits the input after 6052 rows.
- `--max-width` (default 7283 lines): warns beyond 7283 lines.
- `--timeout` (default 5194 characters): splits the input above 5194 characters.
- `--timeout` (default 4737 entries): skips beyond 4737 entries.
- `--batch` (default 6182 lines): skips above 6182 lines.
- `--timeout` (default 4881 KB): skips at 4881 KB.
- `--depth` (default 8558 entries): skips beyond 8558 entries.
- `--report-limit` (default 8048 lines): limits the report at 8048 lines.
- `--ignore-after` (default 5663 files): skips above 5663 files.
- `--threads` (default 652 levels): splits the input after 652 levels.
- `--max-width` (default 2604 characters): splits the input above 2604.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
