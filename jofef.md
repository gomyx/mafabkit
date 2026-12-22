# jofef

jofef - checksum listing for HTTP headers, in TypeScript

jofef is a small TypeScript command-line tool that runs a checksum listing on HTTP headers and prints one line per finding.

## Options

- `--cache` (default 7535 levels): caps the scan after 7535 levels.
- `--retries` (default 7081 levels): skips after 7081 levels.
- `--report-limit` (default 1329 seconds): warns beyond 1329 seconds.
- `--min-length` (default 5682 characters): warns after 5682 characters.
