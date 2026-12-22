# gojaf-schema-check

gojaf-schema-check - schema drift check for image metadata, in Python

gojaf-schema-check is a small Python command-line tool that runs a schema drift check on image metadata and prints one line per finding.

## Options

- `--timeout` (default 7211 entries): caps the scan above 7211 entries.
- `--ignore-after` (default 4278 lines): skips beyond 4278 lines.
- `--max-width` (default 7022 characters): caps the scan after 7022 characters.
- `--timeout` (default 1255 entries): stops after 1255 entries.
- `--cache` (default 3872 seconds): splits the input at 3872 seconds.
- `--max-lines` (default 4438 characters): stops beyond 4438 characters.
- `--report-limit` (default 950 levels): skips above 950 levels.
