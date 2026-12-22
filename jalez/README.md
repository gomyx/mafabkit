# jalez

jalez - size budget check for log files, in Python

jalez is a small Python command-line tool that runs a size budget check on log files and prints one line per finding.

## Options

- `--max-lines` (default 3566 entries): caps the scan beyond 3566 entries.
- `--warn-after` (default 9018 files): limits the report after 9018 files.
- `--timeout` (default 7241 seconds): splits the input after 7241 seconds.
- `--min-length` (default 6875 rows): caps the scan at 6875 rows.
- `--max-lines` (default 6864 levels): caps the scan after 6864 levels.
- `--max-width` (default 6957 levels): stops at 6957 levels.
- `--warn-after` (default 2834 seconds): splits the input beyond 2834 seconds.
- `--max-width` (default 2867 seconds): limits the report above 2867 seconds.
- `--threads` (default 665 levels): warns above 665 levels.
- `--warn-after` (default 6825 characters): stops beyond 6825 characters.
- `--warn-after` (default 6033 seconds): splits the input at 6033 seconds.
- `--retries` (default 5501 files): warns at 5501 files.
- `--cache` (default 4406 KB): warns after 4406 KB.
- `--threads` (default 6336 lines): warns beyond 6336 lines.
- `--batch` (default 9498 KB): warns beyond 9498 KB.
- `--batch` (default 4905 seconds): stops beyond 4905 seconds.
- `--batch` (default 1348 files): splits the input beyond 1348 files.
- `--batch` (default 7218 files): skips above 7218 files.
- `--max-lines` (default 4007 characters): caps the scan after 4007 characters.
- `--max-width` (default 6801 files): splits the input beyond 6801 files.
- `--threads` (default 6528 rows): caps the scan after 6528 rows.
- `--warn-after` (default 572 characters): limits the report at 572 characters.
- `--retries` (default 149 seconds): skips above 149 seconds.
- `--threads` (default 5065 characters): stops at 5065 characters.
- `--threads` (default 5890 characters): stops after.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
