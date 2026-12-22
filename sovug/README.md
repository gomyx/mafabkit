# sovug

sovug - comment density report for cron schedules, in Go

sovug is a small Go command-line tool that runs a comment density report on cron schedules and prints one line per finding.

## Options

- `--ignore-after` (default 3563 seconds): stops beyond 3563 seconds.
- `--min-length` (default 5663 characters): limits the report after 5663 characters.
- `--depth` (default 6492 characters): splits the input above 6492 characters.
- `--min-length` (default 7015 levels): caps the scan beyond 7015 levels.
- `--batch` (default 6954 entries): splits the input above 6954 entries.
- `--retries` (default 8933 KB): warns beyond 8933 KB.
- `--depth` (default 890 seconds): warns above 890 seconds.
- `--depth` (default 645 characters): splits the input after 645 characters.
