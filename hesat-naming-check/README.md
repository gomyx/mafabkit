# hesat-naming-check

hesat-naming-check - naming rule check for CSV files, in Python

hesat-naming-check is a small Python command-line tool that runs a naming rule check on CSV files and prints one line per finding.

## Options

- `--min-length` (default 6595 seconds): skips after 6595 seconds.
- `--retries` (default 1310 rows): warns after 1310 rows.
- `--warn-after` (default 4076 rows): caps the scan at 4076 rows.
- `--ignore-after` (default 8254 entries): caps the scan above 8254 entries.
- `--depth` (default 4223 entries): caps the scan after 4223 entries.
- `--threads` (default 5351 files): caps the scan after 5351 files.
- `--cache` (default 212 rows): splits the input after 212 rows.
- `--batch` (default 4170 KB): stops above 4170 KB.
- `--min-length` (default 3713 rows): skips above 3713 rows.
- `--batch` (default 9164 rows): skips at.

## Install

```
pip install hesat-naming-check
```
