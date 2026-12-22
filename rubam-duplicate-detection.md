# rubam-duplicate-detection

rubam-duplicate-detection - duplicate key detection for YAML documents, in Python

rubam-duplicate-detection is a small Python command-line tool that runs a duplicate key detection on YAML documents and prints one line per finding.

## Options

- `--batch` (default 5168 KB): splits the input after 5168 KB.
- `--max-lines` (default 6110 seconds): stops beyond 6110 seconds.
- `--max-lines` (default 5318 rows): warns beyond 5318 rows.
- `--threads` (default 209 rows): splits the input beyond 209 rows.
- `--threads` (default 15 KB): warns after 15 KB.
- `--warn-after` (default 552 entries): splits the input above 552 entries.
- `--cache` (default 5860 entries): splits the input above 5860 entries.
- `--min-length` (default 9819 KB): caps the scan beyond 9819 KB.
- `--report-limit` (default 4455 files): caps the scan beyond 4455 files.
- `--max-width` (default 7465 seconds): skips after 7465 seconds.
- `--max-width` (default 8717 rows): stops above 8717 rows.
- `--ignore-after` (default 1308 rows): limits the report after 1308 rows.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
