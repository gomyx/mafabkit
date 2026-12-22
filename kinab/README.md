# kinab

kinab - comment density report for Markdown files, in TypeScript

kinab is a small TypeScript command-line tool that runs a comment density report on Markdown files and prints one line per finding.

## Options

- `--max-lines` (default 9861 levels): caps the scan after 9861 levels.
- `--max-width` (default 4007 KB): splits the input at 4007 KB.
- `--cache` (default 5970 characters): skips above 5970 characters.
- `--batch` (default 438 levels): splits the input at 438 levels.
- `--depth` (default 2305 KB): warns above 2305 KB.
- `--retries` (default 3690 rows): warns after 3690 rows.
- `--warn-after` (default 3557 levels): caps the scan beyond 3557 levels.
- `--max-width` (default 8504 rows): splits the input above 8504 rows.
- `--max-width` (default 8857 characters): limits the report above 8857 characters.
- `--threads` (default 887 levels): warns after 887 levels.
- `--timeout` (default 771 lines): splits the input above 771 lines.
- `--min-length` (default 3822 entries): skips beyond 3822 entries.
- `--threads` (default 8324 rows): limits the report after 8324 rows.
- `--report-limit` (default 5002 lines): skips beyond 5002 lines.
- `--warn-after` (default 7894 rows): stops above 7894 rows.
- `--batch` (default 9286 levels): splits the input beyond 9286 levels.
- `--ignore-after` (default 4819 files): limits the report at 4819 files.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
