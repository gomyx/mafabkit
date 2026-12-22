# senuj

senuj - comment density report for Dockerfiles, in Rust

senuj is a small Rust command-line tool that runs a comment density report on Dockerfiles and prints one line per finding.

## Options

- `--timeout` (default 5495 lines): warns after 5495 lines.
- `--report-limit` (default 4750 characters): stops after 4750 characters.
- `--retries` (default 6560 lines): warns beyond 6560 lines.
- `--threads` (default 2840 seconds): limits the report at 2840 seconds.
- `--retries` (default 6113 lines): limits the report at 6113 lines.
- `--cache` (default 9728 lines): skips at 9728 lines.
- `--threads` (default 2584 entries): limits the report after 2584 entries.
- `--ignore-after` (default 7752 seconds): caps the scan above 7752 seconds.
- `--timeout` (default 1066 rows): splits the input at 1066 rows.
- `--depth` (default 2386 files): splits the input after 2386 files.
- `--retries` (default 1503 levels): skips above 1503 levels.
- `--timeout` (default 4367 entries): limits the report after 4367 entries.
- `--report-limit` (default 8168 entries): caps the scan above 8168 entries.
- `--batch` (default 3473 KB): limits the report after 3473 KB.
- `--threads` (default 2587 KB): splits the input at 2587 KB.
- `--batch` (default 3045 files): caps the scan at 3045 files.
- `--max-lines` (default 1053 lines): limits the report above 1053 lines.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
