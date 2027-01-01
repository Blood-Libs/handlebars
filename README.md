# handlebars (Blood)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/handlebars/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/handlebars/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/handlebars@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/handlebars/](https://blood-libs.github.io/handlebars/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.182 ms | 0.311 ms | **Blood 1.70× faster** |
| WASM32 `Oz` gz | 98.8 KiB | 100.9 KiB | -2% |
| Native ELF / RSS | 449.8 KiB / 2160 KiB | 782.4 KiB / 2556 KiB | -43% ELF |
| LLVM Tests | 40/40 passed (1.78s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood Handlebars & Mustache template engine ported from Rust's [`sunng87/handlebars-rust`](https://github.com/sunng87/handlebars-rust) (`6.4.4`, commit `564102be17b8c9b114e91259ce8a5f694f6a0f30`) for **Blood `v0.0.26`**.

- **100% Pure & Portable:** `caps: []`, **0 `unsafe`**, **0 external dependencies** (only `std`), deterministic on native LLVM and freestanding `wasm32-unknown-unknown`.
- **Performance-First Zero-Copy Architecture:**
  - Templates and partials are compiled once into `TemplateAst` in `std.SecureMap` and borrowed via `get_view_str` on every `render` call.
  - The root data context (`ctx: Value`) is borrowed read-only throughout evaluation and `{{#each}}`/`{{#with}}` loops (no cloning of root context, AST, or iterated elements).
  - Single pre-sized `std.text.Builder` output buffer + single-pass ASCII fast-path HTML escaping (`0` heap allocations verified via `@budget(max_heap_allocs: 0)`).
- **Idiomatic Blood Extensibility:** Custom helpers (expression, subexpression, block helpers, `helperMissing`, `blockHelperMissing`) are provided via `service HelperProvider` with zero captured closures.

---

## Installation

```sh
blood pkg add github:Blood-Libs/handlebars@v0.1.0
```

Or in `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "handlebars", source: .Git { url: "https://github.com/Blood-Libs/handlebars.git", tag: "v0.1.0" }, caps: [] }
    ]
}
```

---

## Quick Examples

### 1. Pre-compiled `Registry` & JSON Rendering

```blood
let hbs = handlebars.Registry.new()
hbs.register_template_string(
    "card",
    "<h1>{{title}}</h1><ul>{{#each items}}<li>{{@index}}: {{name}}</li>{{/each}}</ul>",
)?

let html: str = hbs.render_json(
    "card",
    "{\"title\":\"A & B\",\"items\":[{\"name\":\"Blood\"},{\"name\":\"Wasm\"}]}",
)?
// -> "<h1>A &amp; B</h1><ul><li>0: Blood</li><li>1: Wasm</li></ul>"
```

### 2. Building `Value` Contexts Directly

```blood
let ob = handlebars.Value.object()
ob.set("user", handlebars.Value.from_str("<b>Ada</b>"))
ob.set("active", handlebars.Value.from_bool(true))
let ctx = ob.build()

let out: str = handlebars.render_template(
    "{{#if active}}Hi {{user}} (raw: {{{user}}}){{/if}}",
    ctx,
)?
// -> "Hi &lt;b&gt;Ada&lt;/b&gt; (raw: <b>Ada</b>)"
```

### 3. Partials, Partial Blocks & Inline Partials

```blood
let hbs = handlebars.Registry.new()
hbs.register_partial("layout", "<main>{{> @partial-block}}</main>")?
let out: str = hbs.render_template(
    "{{#> layout}}{{#*inline \"badge\"}}[{{tag}}]{{/inline}}Hello {{> badge tag=\"v0.1\"}}{{/layout}}",
    handlebars.Value.null(),
)?
// -> "<main>Hello [v0.1]</main>"
```

### 4. Custom Helpers via `service HelperProvider`

```blood
pub layer AppHelpers: handlebars.HelperProvider {
    fn has_helper(name: str) -> bool {
        name == "shout" || name == "bold"
    }
    fn call_helper(req: handlebars.HelperCall) -> handlebars.HelperOutcome fails { handlebars.Error } {
        if req.name == "shout" {
            let text: str = match req.param_value(0u64) {
                .Some(v) => std.text.upper(v.render_str()),
                .None => "",
            }
            return .Text { text, raw: false }
        }
        if req.name == "bold" {
            return .RenderBody { prefix: "<b>", suffix: "</b>" }
        }
        .NotFound
    }
}

let hbs = handlebars.Registry.new()
let out: str = provide { AppHelpers } {
    hbs.render_template_json_with_helpers("{{#bold}}{{shout msg}}{{/bold}}", "{\"msg\":\"hello\"}")?
}
// -> "<b>HELLO</b>"
```

### 5. Strict Mode, Mustache Sections & Recursion Guard

```blood
let hbs = handlebars.Registry.new()
hbs.set_strict_mode(true)
hbs.set_max_recursion_depth(32u64)

// Mustache sections & inverted sections work out of the box:
let m: str = handlebars.render_template_json(
    "{{#items}}({{.}}){{/items}}{{^items}}empty{{/items}}",
    "{\"items\":[1,2,3]}",
)?
// -> "(1)(2)(3)"
```

---

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `package.blood` | Package manifest (`name: "handlebars"`, `version: "0.1.0"`, `caps: []`) |
| `types.blood` | `ErrorKind`, `Error`, `EscapeMode`, `HelperCall`, `HelperOutcome`, `service HelperProvider`, `HelperProvider.Empty` |
| `escape.blood` | Fast-path ASCII HTML escaping (`&`, `<`, `>`, `"`, `'`, `` ` ``, `=`) and single-pass indented streaming writers |
| `value.blood` | `Value` (`Null`, `Bool`, `Int`, `Float`, `String`, `Array`, `Object`), `ObjectBuilder`, direct single-pass RFC 8259 JSON parser, `std.json.Value` bridge, truthiness, ordering, JSON rendering |
| `ast.blood` | Compact compiled AST (`TemplateAst`, `TemplateElement`, `HelperCallNode`, `DecoratorNode`, `Path`, `Param`, `Subexpression`, `BlockParam`) |
| `parser.blood` | Single-pass UTF-8 lexer, `Path.parse`, literal/subexpression parser, whitespace control & standalone line stripper |
| `eval.blood` | Zero-copy evaluator, path & block-param resolver, built-in helpers, Mustache sections, inline/dynamic/block partial expansion |
| `registry.blood` | Pre-compiling `Registry` (`std.SecureMap`), `dev_mode`, `strict_mode`, `prevent_indent`, `recursive_lookup`, `max_recursion_depth`, and top-level helpers |

---

## Feature Parity vs `sunng87/handlebars-rust`

| Feature | Status | Notes |
|---|---|---|
| `{{expr}}` HTML-escaped interpolation | Full | Exact 7-character Handlebars.js entity table (`&<>"'\`=`) |
| `{{{raw}}}`, `{{& raw}}`, `{{~{raw}~}}` | Full | Legacy & modern unescaped forms |
| Comments `{{! ... }}` & `{{!-- ... --}}` | Full | Including tilde whitespace trimming |
| Raw blocks `{{{{raw}}}}...{{{{/raw}}}}` | Full | Preserves internal whitespace + standalone stripping |
| Whitespace control (`{{~`, `~}}`, `{~{`, `}~}`, `{{~{`, `}~}}`) | Full | Plus standalone line stripping & EOF rules (`#611`, `#766`) |
| Backslash mustache escapes (`\{{`, `\\{{`) | Full | Matches issue `#216` parity |
| Blocks `{{#helper args hash as \|p1 p2\|}}...{{else if}}...{{else}}...{{/helper}}` | Full | Arbitrary `else if` chains + `{{^}}` divider |
| Mustache sections `{{#section}}` & inverted `{{^section}}` + `{{.}}` | Full | Configurable via `set_mustache_sections` |
| Subexpressions `(helper (inner a b) k=v)` | Full | Arbitrarily nested, depth-guarded |
| Literals (`"..."`, `'...'`, int, float, bool, `null`, `undefined`, `[...]`, `{...}`) | Full | Plus quoted literal field references `{{"foo bar"}}` |
| JSON paths (`a.b`, `a/b`, `../`, `./this`, `@root`, `@index`, `@key`, `@first`, `@last`, `@level`, `@../index`, `../@index`, `[...]`) | Full | Overflow past root resolves to missing |
| Built-in helpers (`if`, `unless`, `each`, `with`, `lookup`, `log`, `raw`, `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `and`, `or`, `not`, `len`) | Full | Including `includeZero`, `#592`, block & expression modes |
| Partials `{{> p}}`, partial blocks `{{#> p}}`, `{{> @partial-block}}`, inline partials `{{#*inline}}`, dynamic partials `{{> (expr)}}` | Full | Including `#143`, `#495`, `#756`, auto-indentation & `prevent_indent` |
| Custom helpers (`service HelperProvider`) + `helperMissing` / `blockHelperMissing` | Full | Zero captured closures; supports value, text, raw, and block outcomes |
| Strict mode, `dev_mode`, `recursive_lookup`, `EscapeMode.NoEscape`, `max_recursion_depth` | Full | Direct `render_json` & `Value.from_std_json` |
| Filesystem `dir_source` / `rust-embed` | Intentionally omitted | Core is strictly `caps: []` (pure / wasm32); load files in host layer |
| Rhai scripting (`script_helper`) / custom decorators beyond `inline` | Not in `v0.1.0` | Use pure Blood `service HelperProvider` layers instead |

---

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

---

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `serde_json` 1 using identical fixtures, identical FNV-1a 64-bit output checksums (`4189531443330316802`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 32-handlebars Benchmark Workload (Template Compile + JSON Parse + Full HTML Render)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.182 ms/call | 0.311 ms/call | **Blood 1.70× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2160 KiB | 2556 KiB | -15% |
| **Native ELF binary** (stripped release) | 449.8 KiB | 782.4 KiB | -43% |
| **Release build time** (cold) | 3.4s | 11.4s | 3.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.390 ms/call | 0.456 ms/call | **Blood 1.17× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 326.4 KiB / **116.1 KiB** | 479.3 KiB / 147.0 KiB | -21% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 240.7 KiB / **98.8 KiB** | 265.6 KiB / 100.9 KiB | -2% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=40 executed=40 passed=40 failed=0 skipped=0 refused=0` (1.78s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.70× faster natively** (`0.182 ms` vs `0.311 ms`) and **Blood is 1.17× faster in WASM32** (-2% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -15% Peak RSS.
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

## License & Attribution

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).
Derived from `sunng87/handlebars-rust` (Copyright (c) 2014 Ning Sun, MIT License).
