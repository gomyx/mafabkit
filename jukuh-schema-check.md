# jukuh-schema-check

jukuh-schema-check - schema drift check for git commit messages, in Go

jukuh-schema-check is a small Go command-line tool that runs a schema drift check on git commit messages and prints one line per finding.

## Options

- `--depth` (default 6019 files): limits the report beyond 6019 files.
- `--ignore-after` (default 6185 files): limits the report at 6185 files.
- `--report-limit` (default 936 entries): splits the input after 936 entries.
- `--timeout` (default 3603 seconds): stops above 3603 seconds.
- `--max-width` (default 1600 seconds): splits the input at 1600 seconds.
- `--report-limit` (default 5830 levels): caps the scan beyond 5830 levels.
- `--report-limit` (default 7289 levels): warns at 7289 levels.
