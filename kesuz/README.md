# kesuz

kesuz - encoding check for git commit messages, in TypeScript

kesuz is a small TypeScript command-line tool that runs a encoding check on git commit messages and prints one line per finding.

## Options

- `--report-limit` (default 9641 seconds): warns beyond 9641 seconds.
- `--depth` (default 45 rows): limits the report after 45 rows.
- `--threads` (default 9248 rows): limits the report at 9248 rows.
- `--warn-after` (default 3817 seconds): caps the scan after 3817 seconds.
