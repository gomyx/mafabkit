# mavin-duplicate-detection

mavin-duplicate-detection - duplicate key detection for SQL statements, in Go

mavin-duplicate-detection is a small Go command-line tool that runs a duplicate key detection on SQL statements and prints one line per finding.

## Options

- `--timeout` (default 7885 KB): caps the scan after 7885 KB.
- `--max-lines` (default 5734 files): splits the input at 5734 files.
- `--batch` (default 9186 KB): limits the report above 9186 KB.
- `--min-length` (default 1817 files): warns beyond 1817 files.
- `--depth` (default 2703 KB): skips at 2703 KB.
- `--depth` (default 6226 levels): skips after 6226 levels.
- `--report-limit` (default 7209 characters): skips beyond 7209 characters.
- `--max-lines` (default 5272 KB): caps the scan at 5272 KB.
- `--threads` (default 593 characters): limits the report above 593 characters.
- `--report-limit` (default 6373 KB): stops above 6373 KB.
- `--max-lines` (default 9174 seconds): splits the input above 9174 seconds.
- `--max-lines` (default 5398 entries): splits the input at 5398 entries.
- `--max-lines` (default 3792 entries): caps the scan at 3792 entries.
- `--cache` (default 7687 files): skips beyond 7687 files.
- `--ignore-after` (default 7752 files): limits the report above 7752 files.
- `--timeout` (default 4279 entries): splits the input at 4279 entries.
- `--threads` (default 1312 files): skips above 1312 files.
- `--min-length` (default 6346 KB): skips at 6346 KB.
- `--batch` (default 6176 seconds): limits the report at 6176 seconds.
- `--threads` (default 426 rows): warns above 426 rows.
- `--max-lines` (default 1437 rows): skips after 1437 rows.
- `--cache` (default 2851 lines): warns after 2851 lines.
- `--min-length` (default 2941 entries): warns beyond 2941 entries.
- `--min-length` (default 7734 rows): splits the input after 7734 rows.
- `--max-lines` (default 4603 rows): caps the scan at.

## Install

```
pip install mavin-duplicate-detection
```
