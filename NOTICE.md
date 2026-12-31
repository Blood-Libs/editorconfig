# NOTICE

`editorconfig` (`Blood-Libs/editorconfig`) is an independent, clean-room pure Blood implementation
of the EditorConfig File Format Specification (v0.16+), featuring zero-allocation streaming line and
section parsers (`EcLineIter`, `EcSectionIter`, `EcPairIter`), a memoized anti-ReDoS zero-allocation
EditorConfig glob engine (`glob_matches`, `Glob`), standard and custom property handling with official
fallback rules (`StandardProps`, `ResolvedProperties`), a sans-I/O hierarchical cascade resolver
(`EditorConfigResolver`, `resolve_in_single_config`, `index_sections_into`), and a canonical writer
(`EditorConfigWriter`).

## Upstream Reference Studied

- **Project:** `TheDaemoness/ec4rs` (crate `ec4rs` `1.2.0`)
  - **Repository:** <https://github.com/TheDaemoness/ec4rs>
  - **Tag / Commit SHA studied:** `v1.2.0` (`14bbca047324cedd5791b89f858eb5e17e6b0b3c`)
  - **Original Author:** TheDaemoness and contributors
  - **Original License:** Apache License 2.0 (`Apache-2.0`)

## Specifications Implemented

- **EditorConfig File Format Specification v0.16+ & `editorconfig-core-test`:**
  - UTF-8 BOM stripping, `#` / `;` comments at line start, optional trailing comments after section
    closing `]`, `[glob]` section headers supporting nested `[...]` and `\]` escapes, preamble
    `root = true` / `false` (case-insensitive), `key = value` whitespace trimming, configurable
    specification key/value/section length limits (50 / 255 / 4096 bytes), and empty values.
  - Full EditorConfig glob syntax: `*`, `**`, `?`, `[seq]` / `[!seq]` with ranges and escapes,
    arbitrarily nested `{s1,s2,s3}` brace alternation, signed integer ranges `{num1..num2}`
    (including negative, reversed, and leading-zero bounds), backslash escapes `\c`, and official
    `/` path anchoring rules.
  - All standard properties (`indent_style`, `indent_size`, `tab_width`, `end_of_line`, `charset`,
    `trim_trailing_whitespace`, `insert_final_newline`, `max_line_length`, `spelling_language`),
    `unset` semantics, case-preserved custom properties, official `indent_size` / `tab_width`
    fallback rules, and multi-file ancestor cascade stopping at `root = true`.

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the Apache License 2.0
(see `LICENSE`).
