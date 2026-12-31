# Changelog

All notable changes to `html_escape` (`Blood-Libs/html-escape`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Zero-Allocation Views (`types.blood`):**
  - `EscapedView` (`Borrowed(view str)` / `Owned(str)`) with `as_str`, `as_bytes`, `into_str`,
    `to_owned_str`, `is_borrowed`, `is_owned`, `len`, `is_empty`, `Eq`, and `Show`.
  - `WriteError` (`BufferTooSmall { needed, available }`) and `WhatwgContext` (`Data`, `Attribute`).
- **SIMD Byte & Character-Class Scanners (`simd.blood`):**
  - `u8x32` / `u8x16` SIMD scanners for 1/2/3-byte search, zero-false-positive nibble lookup
    tables for attribute & safe escaping, vectorized ASCII alphanumeric range checks for unquoted
    attributes, and vectorized trigger scanning for quoted `<script>`/`<style>` encoders.
- **Complete HTML Entity Encoders (`encode.blood`):**
  - `encode_text_minimal`, `encode_text`, `encode_double_quoted_attribute`,
    `encode_single_quoted_attribute`, `encode_quoted_attribute`, `encode_safe`, and
    `encode_unquoted_attribute`, each with `EscapedView` unchanged fast path plus `*_into`,
    `*_bytes_into`, and fixed-slice `*_to_slice` zero-allocation writers.
- **Complete WHATWG HTML5 Named Entity Table & Strict Decoder (`tables.blood`, `decode.blood`):**
  - All `2,125` WHATWG HTML5 named character references (including all `93` dual-code-point
    entities) packed in ~45.4 KiB of static `.rodata` with an `8,192`-slot O(1) open-addressing
    hash table (average `1.138` probes, max `4` probes) and 6-entry inline fast path.
  - `decode_html_entities`, `decode_html_entities_into`, `decode_html_entities_bytes_into`,
    `decode_html_entities_to_slice`, `lookup_named_entity`, `lookup_named_entity_bytes`,
    `named_entity_name_at`, and `named_entity_value_at` matching `html-escape 0.3.1` bit-for-bit.
- **Optional WHATWG Browser-Spec Decoder (`whatwg.blood`):**
  - `decode_html_entities_whatwg`, `decode_html_entities_whatwg_in`,
    `decode_html_entities_whatwg_into`, `decode_html_entities_whatwg_bytes_into`, and
    `whatwg_numeric_replacement` supporting all `106` legacy semicolon-less named entities,
    `.Data`/`.Attribute` context rules, optional-`;` numeric entities, `U+FFFD` replacement, and
    the exact 32-entry Windows-1252 C1 replacement table (`0x80..=0x9F`).
- **`<script>` and `<style>` Element Encoders & Decoders (`element.blood`):**
  - `encode_script`, `decode_script`, `encode_style`, `decode_style` (`*_into`, `*_bytes_into`)
    plus all 6 quoted-string raw-text encoders and decoders (`*_single_quoted_text`,
    `*_double_quoted_text`, `*_quoted_text`) with 100% `html-escape 0.3.1` parity.
- **Verification Suite (`html_escape_tests.blood`, `budget_property_tests.blood`):**
  - 17 VM tests including exhaustive golden-digest verification of all `2,125` named entities
    and all `106` legacy entities, SIMD boundary offset sweep (`0..=130`), 3
    `@budget(max_heap_allocs: 0)` zero-allocation proofs, and 3 `std.Tape` round-trip &
    zero-trap fuzz suites.
