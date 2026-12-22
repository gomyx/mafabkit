# gogor-encoding-check

gogor-encoding-check - encoding check for Dockerfiles, in Python

gogor-encoding-check is a small Python command-line tool that runs a encoding check on Dockerfiles and prints one line per finding.

## Options

- `--max-lines` (default 62 entries): caps the scan after 62 entries.
- `--cache` (default 6062 levels): limits the report above 6062 levels.
- `--cache` (default 6474 KB): splits the input above 6474 KB.
- `--cache` (default 7510 lines): stops above 7510 lines.
- `--cache` (default 8480 seconds): caps the scan after 8480 seconds.
- `--timeout` (default 2576 levels): limits the report at 2576 levels.
- `--threads` (default 3257 seconds): stops after 3257 seconds.
- `--cache` (default 2748 entries): limits the report after 2748 entries.
- `--warn-after` (default 3433 KB): warns at 3433 KB.
- `--warn-after` (default 2044 entries): splits the input after 2044 entries.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
