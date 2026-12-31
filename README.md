# `editorconfig` — Pure Blood Zero-Alloc EditorConfig v0.16+ Parser, Glob Engine, Cascade Resolver & Writer

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/editorconfig@v0.1.0 --name editorconfig` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Clean-room, sans-I/O, zero-allocation **EditorConfig v0.16+** implementation in pure **Blood `v0.0.26`**,
modeled on the EditorConfig File Format Specification, `editorconfig-core-test`, and
[`TheDaemoness/ec4rs`](https://github.com/TheDaemoness/ec4rs) (`1.2.0`).

## Capabilities & Scope

- **Zero-Alloc `.editorconfig` Streaming Parser & DOM (`parser.blood`):**
  - Strips UTF-8 BOM (`0xEF 0xBB 0xBF`) on line 1.
  - `#` and `;` comments at line start after whitespace (preserving `#`/`;` inside `key = value`),
    plus optional trailing `#`/`;` comments after section closing `]`.
  - Section headers `[glob_pattern]` preserving inner `[...]` character classes and escaped `\]`.
  - Preamble `root = true` / `false` (case-insensitive; last valid value wins).
  - `key = value` whitespace trimming, configurable specification caps (`50` / `255` / `4096` bytes)
    with lenient skip fallback (`ParseOptions.spec()`), strict `ec4rs 1.2.0` parity (`ParseOptions.ec4rs()`),
    strict spec (`ParseOptions.strict()`), and unlimited (`ParseOptions.unlimited()`).
  - `@derive(Copy)` streaming iterators `EcLineIter`, `EcSectionIter`, and `EcPairIter` operating
    directly over `[u8]` / `view str` with **0 heap allocations** (`@budget(max_heap_allocs: 0)`),
    plus owned AST (`EcDocument`, `EcSection`, `EcPair`).
- **EditorConfig Glob Engine (`glob.blood`):**
  - Full `editorconfig-core-test` syntax: `*` (any non-`/`), `**` (any including `/`), `?` (single
    UTF-8 scalar value excluding `/`), `[seq]` & `[!seq]` character classes with ranges `a-z`,
    escapes `\]`/`\-`/`\!`, leading `]`, and literal fallback on `/` inside `[...]`.
  - Arbitrarily nested `{s1,s2,s3}` brace alternations (including empty branches `a{b,,c}` and
    literal fallback for `{foo}`, `{}`, or unclosed `{`).
  - Signed integer ranges `{num1..num2}` supporting negative bounds `{-5..10}`, reversed bounds
    `{2..-1}`, and leading-zero bounds `{01..12}`.
  - Backslash escapes `\c` and official path anchoring (patterns without `/` match any directory
    segment suffix via implicit `**/pat`; patterns with `/` anchor to the `.editorconfig` root).
  - **Anti-ReDoS protection:** `(pi, si)` visited-state memoization bitset (strictly polynomial
    O(P × S) time) plus configurable `MAX_GLOB_STEPS` cap (`glob_matches_checked`).
  - **0 heap allocations** across `glob_matches`, `glob_matches_checked`, `glob_matches_with_hint`,
    and `Glob.matches` (`@budget(max_heap_allocs: 0)` proven!).
- **Standard Properties, Custom Keys, `unset` & Official Fallbacks (`properties.blood`):**
  - All 9 official properties: `indent_style` (`tab` | `space`), `indent_size` (`u32` | `tab`),
    `tab_width` (`u32`), `end_of_line` (`lf` | `cr` | `crlf`), `charset` (`latin1` | `utf-8` |
    `utf-8-bom` | `utf-16be` | `utf-16le`), `trim_trailing_whitespace` (`bool`),
    `insert_final_newline` (`bool`), `max_line_length` (`u32` | `off`), and `spelling_language`
    (with `is_valid_spelling_language` BCP-47/EditorConfig validator).
  - Case-insensitive matching on standard keys & values; **original key & value case preservation**
    on custom properties with case-insensitive lookup (`get_custom`, `get_custom_entry`).
  - Explicit `unset` state (`PropState<T>`) overriding inherited parent properties and preventing
    fallback overwrite.
  - Official `apply_fallbacks()` (`indent_style == tab` -> `indent_size = tab`; `indent_size == tab`
    inherits `tab_width`; numeric `indent_size` fills absent `tab_width`).
  - Compact 24-byte `@derive(Copy)` `StandardProps` for heap-free resolution pipelines.
- **Sans-I/O Multi-File Cascade Resolver (`resolve.blood`):**
  - Zero-alloc `resolve_in_single_config`, `index_sections_into`, and `apply_indexed_sections`.
  - In-memory hierarchical `EditorConfigResolver` supporting arbitrary directory prefixes, exact
    directory boundary checks, automatic ancestor depth sorting, and stopping upward inheritance
    at the deepest `root = true` layer (`caps: []`, zero filesystem access).
- **Canonical Writer (`writer.blood`):**
  - `EditorConfigWriter` and `write_document` emitting canonical `.editorconfig` files (`root`,
    comments, sections, standard properties, `unset`, `spelling_language`, and case-preserved
    custom properties) — 100% parseable by upstream `ec4rs 1.2.0`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero I/O — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `EcLineIter`, `EcSectionIter`, `EcPairIter`, `glob_matches`,
  `resolve_in_single_config`, `index_sections_into`, and `apply_indexed_sections` all execute with
  **0 heap allocations** — verified via `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** `std.Tape` writer -> parser (`ParseOptions.ec4rs()`) ->
  resolver round-trip proofs, compiled vs streaming glob differential properties, and arbitrary-byte
  zero-trap fuzzing.

## Installation

Add `editorconfig` to your `package.blood`:

```blood
Package {
    name: "my_formatter"
    src: "."
    deps: [
        Dep { name: "editorconfig", git: "https://github.com/Blood-Libs/editorconfig", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Multi-File Cascade Resolution (Sans-I/O)

```blood
let resolver: editorconfig.EditorConfigResolver = editorconfig.EditorConfigResolver.new()
resolver.add_config("", "root = true\n[*]\nindent_style = space\nindent_size = 4\nend_of_line = lf\n")?
resolver.add_config("packages/web", "[*.{ts,tsx}]\nindent_size = 2\nmax_line_length = unset\n")?

let props: editorconfig.ResolvedProperties = resolver.resolve("packages/web/src/App.tsx")?
assert props.indent_style() == .Some(.Space)
assert props.indent_size() == .Some(.Spaces { width: 2u32 })
assert props.tab_width() == .Some(2u32)
assert props.end_of_line() == .Some(.Lf)
```

### Zero-Allocation Single-Config Resolution & Glob Matching (`@budget(max_heap_allocs: 0)`)

```blood
assert editorconfig.glob_matches("**/tests/**/*.{rs,blood}", "crates/core/tests/unit/glob.blood")
assert editorconfig.glob_matches("{01..12}-*.sql", "07-migrations.sql")
assert editorconfig.glob_matches("{-5..10}-*.txt", "-3-offset.txt")

let std_props: editorconfig.StandardProps = editorconfig.resolve_in_single_config(
    "[Makefile]\nindent_style = tab\ntab_width = 8\n",
    "crates/core/Makefile",
)?
assert std_props.indent_size() == .Some(.Spaces { width: 8u32 })
```

### Canonical `.editorconfig` Writing

```blood
let w: editorconfig.EditorConfigWriter = editorconfig.EditorConfigWriter.new()
w.root(true)
w.section("*")
w.indent_style(.Space)
w.indent_size(.Spaces { width: 4u32 })
w.end_of_line(.Lf)
w.charset(.Utf8)
w.trim_trailing_whitespace(true)
w.insert_final_newline(true)
let canonical: str = w.finish()
```

## Parity & Coverage vs `ec4rs 1.2.0` + EditorConfig Spec v0.16+

| Feature | `ec4rs 1.2.0` | Blood `editorconfig` `0.1.0` | Notes |
|---|---|---|---|
| UTF-8 BOM, `#` / `;` comments, trailing section comments | Yes | Yes | 0-alloc `EcLineIter` |
| Preamble `root = true` / `false` (case-insensitive) | Yes | Yes | Last valid boolean wins |
| Spec 50/255/4096 length caps + empty values | Optional (`allow-empty-values`) | Configurable (`ParseOptions`) | `spec()`, `ec4rs()`, `strict()`, `unlimited()` |
| Globs `*`, `**`, `?`, `[seq]`, `[!seq]`, `{a,b}`, `{num1..num2}`, `\c` | Yes | Yes | Fixes `ec4rs 1.2.0` #25 (`[!a]`), #27 (`*/`), #28 (`[]a]`), `{01..12}` leading zeros |
| Anti-ReDoS memoization + hard step budget | Backtracking stack | Memoized DP + `MAX_GLOB_STEPS` | Strictly O(P × S), 0 heap allocs |
| All 9 standard properties + `unset` + `apply_fallbacks` | Yes (`spelling_language` behind crate) | Built-in (`0` deps) | Includes `is_valid_spelling_language` |
| Custom properties (case-preserved + case-insensitive lookup) | Lowercased keys | Original key + CI lookup | `get_custom` / `get_custom_entry` |
| Multi-file hierarchy cascade (`root = true` boundary) | Filesystem `ConfigFiles` | Sans-I/O `EditorConfigResolver` | `caps: []`, freestanding WASM32 |
| Canonical `.editorconfig` writer | No | Yes (`EditorConfigWriter`) | Output strictly parseable by `ec4rs 1.2.0` |

## Limitations

- **Sans-I/O by design (`caps: []`):** This package deliberately performs zero filesystem traversal;
  host applications read `.editorconfig` files from disk, VFS, or memory and feed them into
  `EditorConfigResolver` or `index_sections_into`.
- **Locale tag validation:** `is_valid_spelling_language` validates EditorConfig v0.16 (`ll` / `ll-CC`)
  and general ASCII BCP-47 hyphenated subtag structure without bundling the IANA subtag registry.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

Licensed under the **Apache License 2.0** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
