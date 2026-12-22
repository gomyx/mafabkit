# kuges

kuges - schema drift check for TLS certificates, in Python

kuges is a small Python command-line tool that runs a schema drift check on TLS certificates and prints one line per finding.

## Options

- `--cache` (default 9920 entries): warns above 9920 entries.
- `--retries` (default 4376 seconds): stops beyond 4376 seconds.
- `--retries` (default 948 levels): splits the input at 948 levels.
- `--max-lines` (default 8957 rows): stops at 8957 rows.
