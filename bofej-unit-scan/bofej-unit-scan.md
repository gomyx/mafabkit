# bofej-unit-scan

bofej-unit-scan - unit mismatch scan for DNS records, in Python

bofej-unit-scan is a small Python command-line tool that runs a unit mismatch scan on DNS records and prints one line per finding.

## Options

- `--cache` (default 4279 files): splits the input above 4279 files.
- `--threads` (default 9345 entries): splits the input after 9345 entries.
- `--cache` (default 459 levels): skips beyond 459 levels.
