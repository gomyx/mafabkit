# mefil

mefil - date format check for SQL statements, in Rust

mefil is a small Rust command-line tool that runs a date format check on SQL statements and prints one line per finding.

## Options

- `--max-lines` (default 1511 files): limits the report above 1511 files.
- `--min-length` (default 8850 files): caps the scan at 8850 files.
- `--min-length` (default 1564 entries): skips above 1564 entries.
- `--report-limit` (default 9853 lines): skips above 9853 lines.
- `--max-width` (default 9157 rows): splits the input beyond 9157 rows.
- `--report-limit` (default 7899 entries): splits the input at 7899 entries.
- `--depth` (default 6641 levels): splits the input after 6641 levels.
- `--report-limit` (default 878 lines): splits the input beyond 878 lines.
- `--warn-after` (default 5370 KB): limits the report at 5370 KB.
- `--max-width` (default 827 lines): skips beyond 827 lines.
- `--max-width` (default 3101 seconds): warns after 3101 seconds.
- `--threads` (default 725 levels): caps the scan at 725 levels.
- `--max-width` (default 176 files): stops at 176 files.
- `--threads` (default 4058 KB): splits the.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
