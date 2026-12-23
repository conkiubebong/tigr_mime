# Development

Paths on this page are relative to the repository root. `tests/` is in the repository, not in the installed package.

## Design

- Strings are code points, not bytes. RFC 2231 percent-escapes are decoded to bytes and read as UTF-8; invalid bytes become U+FFFD.
- Parameters are an ordered list (Go returns an unordered map); `format_media_type` sorts like Go.
- The extension table is data in `mime/_table.tg`, parsed on first lookup.

The [module map](../MODULE_MAP.md) lists the source files.

## Tests

```sh
powershell -NoProfile -ExecutionPolicy Bypass -File tests/run_tests.ps1 -Daomai path\to\daomai.exe
```

The suite runs the interpreter with `--strict`. It has unit tests and three comparisons with recorded behaviour. Results with DaoMai 0.2.7 on Windows x64:

| Comparison | Result | Vectors made by |
|---|---|---|
| Go `mime.ParseMediaType` and `FormatMediaType` | 52 / 52 | `tests/tools/gen_go.go` |
| web-platform-tests `mime-types.json` | 77 / 77 | `tests/tools/gen_go.go` (`wpt` mode) |
| mime_guess 2.0.5 forward and reverse mapping | 2374 / 2374 queries | `tests/tools/rust_guess` |

The same test program also passes as a native build.

## Regenerating the table

`tests/tools/gen_table.ps1` reads `src/mime_types.rs` of mime_guess and writes the table:

```sh
powershell -File tests/tools/gen_table.ps1 path\to\mime_types.rs mime/_table.tg
```

## Performance

`tests/benchmarks/bench_mime.tg` parses 20000 values with both parsers (1.0 MB of header text) and does 5000 extension lookups. With DaoMai 0.2.7 on one Windows x64 machine, including start-up, it took about 0.7 s as a native build and 6.4 s in the interpreter.

```sh
daomai run --path . tests/benchmarks/bench_mime.tg
```

## Origin

- The extension table is a port of the data of [mime_guess](https://github.com/abonander/mime_guess) 2.0.5 (MIT, [LICENSE-UPSTREAM](../LICENSE-UPSTREAM)), which itself is sourced from [MimeTypeMap](https://github.com/samuelneff/MimeTypeMap) and [mime-db](https://github.com/jshttp/mime-db) (both MIT).
- `parse_media_type` and `format_media_type` follow the behaviour of the Go standard library [`mime`](https://go.dev/src/mime/mediatype.go) package (BSD-3-Clause, Go 1.27). The code is written fresh for Tigr and checked against Go output.
- `parse_mime` implements the [MIME Sniffing Standard](https://mimesniff.spec.whatwg.org/) and is tested with web-platform-tests data (BSD-3-Clause; notice in [tests/data/LICENSE-WPT](../../tests/data/LICENSE-WPT)).
