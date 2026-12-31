# NOTICE

`html_escape` (`Blood-Libs/html-escape`) is an independent pure Blood implementation
of context-aware HTML/script/style escaping and complete WHATWG HTML5 character
reference decoding with 100% semantic parity against `html-escape 0.3.1`.

## Upstream Reference & Data Studied

- **Rust Reference Crate:** `html-escape` `0.3.1`
  - **Repository:** <https://github.com/magiclen/html-escape>
  - **Crates.io `html-escape 0.3.1` VCS SHA-1 (`.cargo_vcs_info.json`):** `4a14ec1e8387efff18099cf484d8b275233d8394`
  - **Original License:** MIT License
  - **Original Author / Copyright:** Magic Len (`Copyright (c) 2020 magiclen.org (Ron Li)`)
- **Entity Table Parity (`src/decode/html_entity/tables.rs`):**
  - All `2,125` official WHATWG HTML5 named character references (derived from
    <https://html.spec.whatwg.org/entities.json>), including all `93` dual-code-point
    entities (`&NotEqualTilde;`, `&acE;`, etc.) and maximum-length entries up to 31 bytes
    (`&CounterClockwiseContourIntegral;`).
- **Additional WHATWG Browser-Spec Decoder (`whatwg.blood`):**
  - Implements optional WHATWG HTML Living Standard §13.2.5.72–§13.2.5.80 decoding:
    all `106` legacy semicolon-less named entities, `.Data` vs `.Attribute` context rules,
    optional-semicolon numeric references, `U+FFFD` replacement for NUL/surrogates/out-of-range
    values, and the exact 32-entry Windows-1252 C1 replacement table (`0x80..=0x9F`).

## Implementation Notes

- **SIMD Fast Paths (`simd.blood`, `encode.blood`, `decode.blood`, `element.blood`):**
  - `u8x32` / `u8x16` SIMD scanning for HTML-special characters (exact zero-false-positive
    nibble tables for quoted attributes and `encode_safe`, range predicates for unquoted
    attributes and quoted script/style text, 32-byte `&`/`<`/`\` search).
  - Zero-allocation unchanged fast path via `EscapedView.Borrowed(view str)`, plus zero-alloc
    `*_into`, `*_bytes_into`, and fixed-slice `*_to_slice` writers.
- **Static O(1) Named Entity Lookup (`tables.blood`):**
  - Compact immutable `.rodata` representation (~45.4 KiB total): flat `ENTITY_NAME_POOL`
    (14,004 bytes), `ENTITY_VAL_POOL` (6,216 bytes), interleaved `ENTITY_META` (8,504 bytes,
    single 64-bit load for all 4 offsets), and `8,192`-slot open-addressing `ENTITY_HT`
    (average `1.138` probes, max `4` probes) with 6-entry inline fast path (`amp`, `lt`, `gt`,
    `quot`, `apos`, `nbsp`), zero runtime initialization, and zero heap allocations.

Licensed under the MIT License (see [`LICENSE`](LICENSE)).
