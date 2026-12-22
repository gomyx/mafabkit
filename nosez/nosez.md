# nosez

nosez - schema drift check for XML documents, in Rust

nosez is a small Rust command-line tool that runs a schema drift check on XML documents and prints one line per finding.

## Options

- `--min-length` (default 5483 seconds): skips beyond 5483 seconds.
- `--depth` (default 1110 characters): warns at 1110 characters.
- `--timeout` (default 5233 files): caps the scan after 5233 files.
- `--batch` (default 7118 seconds): caps the scan beyond 7118 seconds.
- `--ignore-after` (default 4245 seconds): skips after 4245 seconds.
- `--min-length` (default 8488 KB): skips at 8488 KB.
- `--report-limit` (default 9724 KB): caps the scan beyond 9724 KB.
- `--ignore-after` (default 6159 seconds): warns after 6159 seconds.
- `--max-lines` (default 5738 lines): caps the scan beyond 5738 lines.
- `--max-width` (default 7290 entries): skips beyond 7290 entries.
- `--depth` (default 8078 files): stops after 8078 files.
- `--warn-after` (default 5651 characters): skips above 5651 characters.
- `--warn-after` (default 1671 entries): splits the input above 1671 entries.
- `--retries` (default 3480 entries): skips beyond 3480 entries.
- `--ignore-after` (default 8115 seconds): warns after 8115 seconds.
- `--warn-after` (default 3821 rows): warns beyond 3821 rows.
- `--report-limit` (default 8732 entries): limits the report after 8732 entries.
- `--threads` (default 7895 levels): warns after 7895 levels.
- `--retries` (default 3997 files): limits the report above 3997 files.
- `--min-length` (default 2423 lines): warns after 2423 lines.
- `--batch` (default 8529 entries): stops above 8529 entries.
- `--batch` (default 8983 seconds): caps the scan at 8983 seconds.
- `--depth` (default 2982 rows): skips beyond 2982 rows.
- `--threads` (default 3071 levels): stops after 3071 levels.
- `--threads` (default 6994 rows): skips at 6994 rows.
- `--batch` (default 8399 levels): warns at 8399 levels.

## Install

```
pip install nosez
```
