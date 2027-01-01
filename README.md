# `editorconfig` — Pure Blood Zero-Alloc EditorConfig v0.16+ Parser, Glob Engine, Cascade Resolver & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/editorconfig/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/editorconfig/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/editorconfig@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/editorconfig/](https://blood-libs.github.io/editorconfig/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.114 ms | 48.966 ms | **Blood 43.94× faster** |
| WASM32 `Oz` gz | 11.0 KiB | 39.5 KiB | -72% |
| Native ELF / RSS | 174.0 KiB / 1928 KiB | 377.8 KiB / 2916 KiB | -54% ELF |
| LLVM Tests | 33/33 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ec4rs` 1.2.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`2156156850635634533`), ABBA interleaving, and `5×` liveness gates. Full harness and all 220 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 214-editorconfig Benchmark Workload (Multi-File EditorConfig Cascade & Glob Resolution)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.114 ms/call | 48.966 ms/call | **Blood 43.94× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1928 KiB | 2916 KiB | -34% |
| **Native ELF binary** (stripped release) | 174.0 KiB | 377.8 KiB | -54% |
| **Release build time** (cold) | 2.5s | 3.9s | 1.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.591 ms/call | 48.238 ms/call | **Blood 30.32× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 35.3 KiB / **13.2 KiB** | 107.5 KiB / 43.0 KiB | -69% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 23.2 KiB / **11.0 KiB** | 86.3 KiB / 39.5 KiB | -72% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 43.94× faster natively** (`1.114 ms` vs `48.966 ms`) and **Blood is 30.32× faster in WASM32** (-72% `Oz` gz), with `0 unsafe`, `caps: []`, -54% native ELF, and -34% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the **Apache License 2.0** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
