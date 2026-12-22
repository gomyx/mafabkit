# fekod-duplicate-detection

fekod-duplicate-detection - duplicate key detection for CSV files, in Rust

fekod-duplicate-detection is a small Rust command-line tool that runs a duplicate key detection on CSV files and prints one line per finding.

## Options

- `--report-limit` (default 455 KB): caps the scan beyond 455 KB.
- `--retries` (default 5668 files): skips beyond 5668 files.
- `--cache` (default 9641 entries): caps the scan beyond 9641 entries.
- `--report-limit` (default 8501 characters): caps the scan above 8501 characters.
- `--min-length` (default 4547 seconds): warns above 4547 seconds.
- `--warn-after` (default 3488 files): warns after 3488 files.
- `--depth` (default 3738 KB): warns above 3738 KB.
- `--timeout` (default 6813 files): caps the scan above 6813 files.
