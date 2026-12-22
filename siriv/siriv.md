# siriv

siriv - comment density report for HTTP headers, in Rust

siriv is a small Rust command-line tool that runs a comment density report on HTTP headers and prints one line per finding.

## Options

- `--max-lines` (default 7265 entries): caps the scan beyond 7265 entries.
- `--timeout` (default 6338 KB): splits the input beyond 6338 KB.
- `--timeout` (default 1357 lines): stops after 1357 lines.
- `--cache` (default 252 seconds): skips after 252 seconds.
- `--cache` (default 5734 seconds): warns beyond 5734 seconds.
- `--report-limit` (default 6302 lines): skips above 6302 lines.
- `--min-length` (default 7698 entries): stops beyond 7698 entries.
- `--ignore-after` (default 3345 lines): warns after 3345 lines.
- `--max-lines` (default 3132 entries): caps the scan above 3132 entries.
