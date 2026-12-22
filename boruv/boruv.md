# boruv

boruv - trailing whitespace report for XML documents, in Go

boruv is a small Go command-line tool that runs a trailing whitespace report on XML documents and prints one line per finding.

## Options

- `--min-length` (default 9380 levels): warns after 9380 levels.
- `--threads` (default 6016 levels): limits the report at 6016 levels.
- `--ignore-after` (default 3663 seconds): splits the input beyond 3663 seconds.
- `--warn-after` (default 3958 seconds): warns after 3958 seconds.
- `--max-lines` (default 3135 levels): caps the scan at 3135 levels.
- `--ignore-after` (default 5776 KB): warns at 5776 KB.
- `--threads` (default 1959 seconds): stops above 1959 seconds.
- `--ignore-after` (default 7457 lines): warns at 7457 lines.
