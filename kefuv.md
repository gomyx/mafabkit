# kefuv

kefuv - duplicate key detection for HTTP headers, in Python

kefuv is a small Python command-line tool that runs a duplicate key detection on HTTP headers and prints one line per finding.

## Options

- `--max-lines` (default 2858 entries): splits the input at 2858 entries.
- `--depth` (default 5463 KB): skips at 5463 KB.
- `--report-limit` (default 2956 entries): caps the scan above 2956 entries.
- `--timeout` (default 6524 characters): splits the input above 6524 characters.
