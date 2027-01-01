# `html_escape` — Pure Blood SIMD HTML Escaper & Complete WHATWG HTML5 Entity Decoder

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/html-escape/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/html-escape/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/html-escape@v0.1.0 --name html_escape`
> **Docs & Benchmarks:** [blood-libs.github.io/html-escape/](https://blood-libs.github.io/html-escape/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.500 ms | 0.663 ms | **Blood 1.33× faster** |
| WASM32 `Oz` gz | 37.1 KiB | 34.1 KiB | +9% |
| Native ELF / RSS | 211.3 KiB / 1932 KiB | 493.7 KiB / 2544 KiB | -57% ELF |
| LLVM Tests | 17/17 passed (1.29s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure **Blood `v0.0.26`** context-aware HTML, `<script>`, and `<style>` escaper and complete
WHATWG HTML5 character reference decoder with 100% semantic parity against
[`magiclen/html-escape`](https://github.com/magiclen/html-escape) (`html-escape 0.3.1`, MIT),
plus an optional WHATWG HTML5 browser-tokenizer decoder with all 106 legacy semicolon-less
entities and the exact Windows-1252 C1 replacement table.

## Capabilities & Scope

- **Context-Aware HTML Entity Encoders (`encode.blood`):**
  - `encode_text_minimal` (`&`, `<`), `encode_text` (`&`, `<`, `>`),
    `encode_double_quoted_attribute` (`&`, `<`, `>`, `"`),
    `encode_single_quoted_attribute` (`&`, `<`, `>`, `'`),
    `encode_quoted_attribute` (`&`, `<`, `>`, `"`, `'`),
    `encode_safe` (`&`, `<`, `>`, `"`, `'`, `/`), and
    `encode_unquoted_attribute` (all non-alphanumeric ASCII bytes `< 128` via named entities +
    uppercase `&#xHH;`).
  - Zero-allocation `.Borrowed(view str)` fast path via `EscapedView` when no byte needs
    escaping, plus `*_into` (`std.bytes.Bytes`), `*_bytes_into` (`[u8]`), and fixed-buffer
    `*_to_slice` (`fails { WriteError }`) writers.
- **Complete WHATWG HTML5 Entity Decoder (`decode.blood`, `tables.blood`):**
  - All **2,125** official WHATWG HTML5 named entities (including all **93** dual-code-point
    entities like `&NotEqualTilde;` and `&acE;`, and 31-byte names like
    `&CounterClockwiseContourIntegral;`) in **O(1)** via a compact ~45.4 KiB static
    open-addressing hash table (`8,192` slots, average `1.138` probes, max `4` probes) with
    a 6-entry inline fast path (`amp`, `lt`, `gt`, `quot`, `apos`, `nbsp`) and **zero runtime
    initialization**.
  - Exact `html-escape 0.3.1` decimal (`&#123;`) and hexadecimal (`&#x1F600;` / `&#X1f680;`)
    numeric entity decoding (arbitrary leading zeros, rejects NUL/non-whitespace C0 controls,
    surrogates, and `> 0x10FFFF` leaving them unchanged, passes `0x80..=0x9F` directly).
  - Direct O(1) table helpers: `lookup_named_entity`, `lookup_named_entity_bytes`,
    `named_entity_name_at`, `named_entity_value_at`.
- **Optional WHATWG Browser-Spec Decoder (`whatwg.blood`):**
  - `decode_html_entities_whatwg`, `decode_html_entities_whatwg_in` (`.Data` / `.Attribute`
    context protection per WHATWG §13.2.5.73), `decode_html_entities_whatwg_into`,
    `decode_html_entities_whatwg_bytes_into`, and `whatwg_numeric_replacement`.
  - Resolves all **106** legacy semicolon-less named entities (`&amp`, `&copy`, `&reg`, `&lt`,
    `&gt`, `&quot`, ..., `&yuml`), optional-`;` numeric references, `U+FFFD` replacement for
    NUL/surrogates/out-of-range values, and the exact 32-entry Windows-1252 C1 replacement
    table (`0x80..=0x9F`).
- **`<script>` and `<style>` Element Encoders & Decoders (`element.blood`):**
  - `encode_script`, `decode_script`, `encode_style`, `decode_style` (`</script>` ↔ `<\/script>`,
    `</style>` ↔ `<\/style>`, `<!--` ↔ `<\!--`, including case-insensitive tag names, all HTML5
    tag delimiters, and unfinished end tags at EOF).
  - All 6 quoted-string raw-text encoders and decoders (`*_single_quoted_text`,
    `*_double_quoted_text`, `*_quoted_text` for both `<script>` and `<style>`), including
    backslash escaping, C0 controls & `<` (`\xHH` in JS, `\HH ` in CSS, NUL → `U+FFFD` in CSS),
    JS `\u2028`/`\u2029`, and legacy tag/comment unescaping.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles natively and to freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **SIMD-accelerated scanning (`simd.blood`):** `u8x32` / `u8x16` vectorized scanning across
  all encoders and decoders, using exact zero-false-positive nibble tables for attribute/safe
  escapers and vectorized ASCII range predicates for unquoted attributes and quoted element text.
- **Proven zero-allocation hot paths:** 3 `@budget(max_heap_allocs: 0)` proofs verify that
  unchanged `.Borrowed` fast paths (on `>23`-byte strings), all `*_into` / `*_bytes_into`
  reusable buffer writers, all `*_to_slice` stack writers, `EscapedView` accessors, and O(1)
  `lookup_named_entity` perform **0 heap allocations**.
- **Exhaustively verified:** 17 VM tests across `html_escape_tests.blood` (exhaustive
  verification and golden FNV-1a digest over all 2,125 named entities and all 106 legacy
  entities, strict numeric & C0/C1/surrogate rules, all `<script>`/`<style>` variants, and a
  `0..=130` SIMD boundary offset sweep) and `budget_property_tests.blood` (3
  `@budget(max_heap_allocs: 0)` proofs and 3 `std.Tape` round-trip & zero-trap fuzz suites).

## Installation

Add `html_escape` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "html_escape", git: "https://github.com/Blood-Libs/html-escape", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Encoding HTML Text, Attributes, and Elements

```blood
// Unchanged strings borrow directly with zero heap allocations
let clean: html_escape.EscapedView = html_escape.encode_text("hello world")
assert clean.is_borrowed()
assert clean.as_str() == "hello world"

// Context-specific HTML escaping
assert html_escape.encode_text("a > b && a < c").as_str() == "a &gt; b &amp;&amp; a &lt; c"
assert html_escape.encode_double_quoted_attribute("\"quoted\" & <tag>").as_str()
    == "&quot;quoted&quot; &amp; &lt;tag&gt;"
assert html_escape.encode_safe("<a href=\"/x\">'hi'</a>").as_str()
    == "&lt;a href=&quot;&#x2F;x&quot;&gt;&#x27;hi&#x27;&lt;&#x2F;a&gt;"
assert html_escape.encode_unquoted_attribute("Hello world!").as_str() == "Hello&#x20;world&#x21;"

// Reusable zero-allocation buffer writers (`*_into`)
let out: std.bytes.Bytes = std.bytes.Bytes.with_capacity(128u64)
out.push_str("<p title=\"")
html_escape.encode_double_quoted_attribute_into("5 < 10 & \"ok\"", mut out)
out.push_str("\">")
html_escape.encode_text_into("A & B", mut out)
out.push_str("</p>")
```

### Decoding HTML5 Entities

```blood
// Exact html-escape 0.3.1 decoding (all 2,125 WHATWG named entities + decimal/hex)
assert html_escape.decode_html_entities("Hello&#x20;world&#x21;").as_str() == "Hello world!"
assert html_escape.decode_html_entities("&NotEqualTilde; &mdash; &#x1F680;").as_str()
    == "\u{2242}\u{0338} \u{2014} \u{1F680}"

// Optional WHATWG browser-spec decoding (legacy semicolon-less + Windows-1252 C1 table)
assert html_escape.decode_html_entities_whatwg("&#128;50 &copy 2026 &amp &reg").as_str()
    == "\u{20AC}50 \u{00A9} 2026 & \u{00AE}"
assert html_escape.decode_html_entities_whatwg_in("?a=1&copy=2&copy;", .Attribute).as_str()
    == "?a=1&copy=2\u{00A9}"

// <script> and <style> element & quoted-string helpers
assert html_escape.encode_script("alert('</script>');").as_str() == "alert('<\\/script>');"
assert html_escape.decode_script("alert('<\\/script>');").as_str() == "alert('</script>');"
assert html_escape.encode_script_single_quoted_text("C:\\temp\\file").as_str()
    == "C:\\\\temp\\\\file"
```

## Parity Matrix vs `html-escape 0.3.1`

| Feature / API | `html-escape 0.3.1` (Rust) | `html_escape 0.1.0` (Blood) | Notes |
|---|---|---|---|
| `encode_text_minimal`, `encode_text` | `Cow<'_, str>` + `*_to_string`/`vec`/`writer` | **100% parity** (`EscapedView` + `*_into`/`bytes_into`/`to_slice`) | SIMD `u8x32`/`u8x16` scan |
| `encode_{double,single,}_quoted_attribute`, `encode_safe` | `Cow<'_, str>` | **100% parity** | Zero-false-positive SIMD nibble LUT |
| `encode_unquoted_attribute` | ASCII non-alnum → named / `&#xHH;` | **100% parity** | Vectorized `u8x32` range check |
| `encode_script`, `encode_style`, `decode_script`, `decode_style` | Tag + `<!--` + EOF state machine | **100% parity** | SIMD `<` skip + exact state machine |
| `encode_*_quoted_text`, `decode_*_quoted_text` (JS & CSS) | 6 encoders + 6 decoders | **100% parity** | Exact `\xHH`, `\HH `, `\u2028`/`\u2029`, CSS NUL→`U+FFFD`, legacy tags |
| `decode_html_entities` | 2,125 named (binary search) + strict numeric | **100% parity** (O(1) static hash, 1.138 avg probes) | Exact `decode_character` C0/surrogate/C1 behavior |
| WHATWG legacy semicolon-less & Windows-1252 C1 | Not in `0.3.1` | **Bonus `decode_html_entities_whatwg*`** | All 106 legacy entities + 32-entry C1 table + `.Data`/`.Attribute` |
| `std::io::Write` `*_to_writer` | Feature-gated `std` | Replaced by pure `*_into` (`Bytes`) & `*_to_slice` (`[u8]`) | Keeps `caps: []` and 0-import freestanding WASM |

## Limitations

- Streaming OS I/O writers (`*_to_writer`) are intentionally omitted so the package stays
  `caps: []` and freestanding `wasm32-unknown-unknown` compatible; callers stream into
  reusable `std.bytes.Bytes` buffers (`*_into`) or fixed `[u8]` slices (`*_to_slice`).
- As with upstream `html-escape 0.3.1`, `encode_script` and `encode_style` scan raw element
  text without parsing full JavaScript/CSS grammars, and `encode_safe` is not a
  context-independent HTML sanitizer.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `html-escape` 0.3.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`6431639337228212910`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 316-html-escape Benchmark Workload (SIMD HTML Escaping & Complete HTML5 Entity Decoding)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.500 ms/call | 0.663 ms/call | **Blood 1.33× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1932 KiB | 2544 KiB | -24% |
| **Native ELF binary** (stripped release) | 211.3 KiB | 493.7 KiB | -57% |
| **Release build time** (cold) | 1.6s | 2.8s | 1.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.658 ms/call | 0.786 ms/call | **Blood 1.20× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 80.4 KiB / **38.4 KiB** | 89.1 KiB / 34.8 KiB | +11% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 67.3 KiB / **37.1 KiB** | 80.6 KiB / 34.1 KiB | +9% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=17 executed=17 passed=17 failed=0 skipped=0 refused=0` (1.29s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.33× faster natively** (`0.500 ms` vs `0.663 ms`) and **Blood is 1.20× faster in WASM32** (+9% `Oz` gz), with `0 unsafe`, `caps: []`, -57% native ELF, and -24% Peak RSS.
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

## License & Credits

Licensed under the [MIT License](LICENSE). Semantics and entity dataset derived from
[`magiclen/html-escape`](https://github.com/magiclen/html-escape) (`v0.3.1`, Copyright © 2020
magiclen.org / Ron Li) and the WHATWG HTML Living Standard (`entities.json`). See
[NOTICE.md](NOTICE.md) for full attribution details.
