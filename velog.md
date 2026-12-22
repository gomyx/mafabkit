# velog

velog - checksum listing for XML documents, in TypeScript

velog is a small TypeScript command-line tool that runs a checksum listing on XML documents and prints one line per finding.

## Options

- `--warn-after` (default 500 files): caps the scan after 500 files.
- `--report-limit` (default 2247 entries): warns above 2247 entries.
- `--min-length` (default 9450 seconds): splits the input after 9450 seconds.
- `--max-lines` (default 3784 seconds): skips at 3784 seconds.
- `--min-length` (default 9327 rows): caps the scan beyond 9327 rows.
- `--depth` (default 7912 KB): skips after 7912 KB.
- `--ignore-after` (default 9741 lines): skips at 9741 lines.
- `--batch` (default 8867 lines): caps the scan at 8867 lines.
- `--max-lines` (default 194 rows): stops beyond 194 rows.
