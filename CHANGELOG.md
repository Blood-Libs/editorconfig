# Changelog

All notable changes to `editorconfig` (`Blood-Libs/editorconfig`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Spans, Errors & Options (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Range`, `Span`, `EcError`, and `ParseOptions` presets
    (`spec()`, `ec4rs()`, `strict()`, `unlimited()`, `default()`).
  - Zero-allocation ASCII/UTF-8 helpers (`eq_ignore_ascii_case`, `bytes_eq`, `trim_range`,
    `parse_ascii_u32`, `parse_ascii_i64`, `decode_utf8_at`).
- **Zero-Alloc Streaming `.editorconfig` Parser & DOM (`parser.blood`):**
  - `@derive(Copy)` streaming cursors `EcLineIter`, `EcSectionIter`, and `EcPairIter`
    proven at `@budget(max_heap_allocs: 0)`.
  - UTF-8 BOM stripping, line-leading `#` / `;` comments, optional trailing comments after
    section closing `]`, nested `[...]` and escaped `\]` section headers, case-insensitive
    `root = true` / `false` preamble parsing, and configurable spec 50/255/4096 length limits.
  - Owned AST (`EcDocument`, `EcSection`, `EcPair`) via `parse`, `parse_bytes`, `parse_with`,
    and `parse_bytes_with`.
- **EditorConfig v0.16+ Glob Pattern Engine (`glob.blood`):**
  - Complete `editorconfig-core-test` glob syntax: `*`, `**`, `?` (UTF-8 aware), `[seq]` &
    `[!seq]` (ranges, escapes, leading `]`, literal `/` fallback), arbitrarily nested
    `{s1,s2,s3}` alternations (with empty branches and literal single-item fallback), signed
    integer ranges `{num1..num2}` (negative, reversed, and leading-zero `{01..12}`), `\c`
    escapes, and official `/` path anchoring.
  - Pre-classified fast paths (`GlobHint`: `AnyFile`, `AnyPath`, `SimpleExt`, `BraceExtList`,
    `LiteralBasename`, `LiteralAnchored`, `DirPrefix`, `ContainsDir`) plus literal prefix/suffix
    pre-checks.
  - Anti-ReDoS protection combining `(pi, si)` visited-state memoization bitset with hard
    `MAX_GLOB_STEPS` and `MAX_GLOB_BRACE_DEPTH` bounds; **0 heap allocations** proven.
- **Standard Properties, Custom Keys, `unset` & Fallbacks (`properties.blood`):**
  - All 9 official properties (`indent_style`, `indent_size`, `tab_width`, `end_of_line`,
    `charset`, `trim_trailing_whitespace`, `insert_final_newline`, `max_line_length`,
    `spelling_language`), explicit `unset` state (`PropState<T>`), case-preserved custom
    properties with case-insensitive lookup, official `apply_fallbacks()`, and 24-byte
    `@derive(Copy)` `StandardProps`.
- **Sans-I/O Cascade Resolver (`resolve.blood`):**
  - Zero-alloc `resolve_in_single_config`, `resolve_in_single_config_with`, `IndexedSection`,
    `index_sections_into`, `apply_indexed_sections`, and `path_relative_to_dir`.
  - Hierarchical multi-file `EditorConfigResolver` respecting directory boundaries, ancestor
    depth ordering, and `root = true` upward traversal stop (`caps: []`, zero I/O).
- **Canonical Writer (`writer.blood`):**
  - `EditorConfigWriter` and `write_document` producing canonical `.editorconfig` output
    100% parseable by upstream `ec4rs 1.2.0`.
- **Verification Suite (`parser_tests.blood`, `glob_tests.blood`, `resolve_tests.blood`, `property_tests.blood`):**
  - 33 BIR VM tests covering all spec constructs, upstream `ec4rs` test cases, anti-ReDoS
    verification, writer round-trips, `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
    property tests, and arbitrary-byte zero-trap fuzzing.
