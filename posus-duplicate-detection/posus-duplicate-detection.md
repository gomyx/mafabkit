# posus-duplicate-detection

posus-duplicate-detection - duplicate key detection for Dockerfiles, in Python

posus-duplicate-detection is a small Python command-line tool that runs a duplicate key detection on Dockerfiles and prints one line per finding.

## Options

- `--batch` (default 4022 levels): caps the scan above 4022 levels.
- `--min-length` (default 7288 rows): skips beyond 7288 rows.
- `--depth` (default 4807 levels): skips above 4807 levels.
- `--ignore-after` (default 313 files): warns beyond 313 files.
- `--max-lines` (default 9800 lines): splits the input above 9800 lines.
- `--cache` (default 3349 rows): skips beyond 3349 rows.
- `--batch` (default 2533 levels): caps the scan above 2533 levels.
- `--max-width` (default 7939 KB): stops at 7939 KB.
- `--max-lines` (default 7106 files): splits the input after 7106 files.
- `--retries` (default 7193 KB): caps the scan at 7193 KB.
- `--retries` (default 1692 files): caps the scan above 1692 files.
- `--warn-after` (default 9245 files): splits the input above 9245 files.
- `--warn-after` (default 1175 seconds): skips beyond 1175 seconds.
- `--ignore-after` (default 7187 characters): stops beyond 7187 characters.
- `--max-width` (default 2240 characters): splits the input above 2240 characters.
- `--ignore-after` (default 4969 levels): stops above 4969 levels.
- `--retries` (default 5804 files): caps the scan at 5804.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
