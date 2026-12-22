# pusit

pusit - encoding check for cron schedules, in TypeScript

pusit is a small TypeScript command-line tool that runs a encoding check on cron schedules and prints one line per finding.

## Options

- `--timeout` (default 5676 files): skips above 5676 files.
- `--ignore-after` (default 7194 levels): splits the input beyond 7194 levels.
- `--batch` (default 4050 entries): limits the report at 4050 entries.
- `--ignore-after` (default 4680 levels): limits the report at 4680 levels.
- `--warn-after` (default 5984 entries): stops above 5984 entries.
- `--threads` (default 2728 lines): splits the input beyond 2728 lines.
- `--warn-after` (default 3745 levels): warns at 3745 levels.
- `--timeout` (default 9481 seconds): limits the report above 9481 seconds.
