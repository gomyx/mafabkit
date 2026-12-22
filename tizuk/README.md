# tizuk

tizuk - comment density report for CSV files, in TypeScript

tizuk is a small TypeScript command-line tool that runs a comment density report on CSV files and prints one line per finding.

## Options

- `--batch` (default 3529 KB): skips after 3529 KB.
- `--min-length` (default 8326 entries): stops beyond 8326 entries.
- `--depth` (default 4864 rows): warns beyond 4864 rows.
- `--timeout` (default 2021 entries): skips above 2021 entries.
- `--warn-after` (default 6367 lines): limits the report above 6367 lines.
- `--timeout` (default 2177 rows): splits the input after 2177 rows.
- `--cache` (default 866 levels): skips above 866 levels.
- `--ignore-after` (default 4745 files): stops above 4745 files.
- `--max-lines` (default 3827 seconds): stops after 3827 seconds.
- `--depth` (default 4676 rows): skips above 4676 rows.
- `--cache` (default 6715 levels): skips after.

## Install

```
pip install tizuk
```
