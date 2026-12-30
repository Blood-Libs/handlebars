# Changelog

All notable changes to `handlebars` (Blood) are documented in this file.

## [0.1.0] - 2026-12-30

### Added

- **Pure-Blood Handlebars & Mustache template engine** (`caps: []`, `0 unsafe`, `0` external dependencies, native LLVM + freestanding `wasm32-unknown-unknown` compatible).
- **Single-pass UTF-8 lexer & recursive-descent AST parser (`parser.blood`, `ast.blood`):**
  - Escaped `{{expr}}`, unescaped `{{{raw}}}` / `{{& raw}}` / `{{~{raw}~}}`, compact comments `{{! ... }}`, block comments `{{!-- ... --}}`, raw blocks `{{{{raw}}}}...{{{{/raw}}}}`, and backslash mustache escaping (`\{{`, `\\{{`).
  - Full whitespace control (`{{~`, `~}}`, `{~{`, `}~}`, `{{~{`, `}~}}`, `{{{~`, `~}}}`) and Handlebars/Mustache standalone line stripping (including EOF standalone rules for templates vs partials and issue `#766` `{{~else if ...~}}`).
  - Helper blocks `{{#helper args hash as |v k|}}...{{else if ...}}...{{else}}...{{/helper}}`, bare inverse `{{^}}`, and Mustache sections `{{#section}}...{{/section}}` + inverted sections `{{^section}}...{{/section}}`.
  - Nested subexpressions `(helper (inner a b) key=val)`, string/int/float/bool/`null`/`undefined`/array/object literals, quoted literal references `{{"foo bar"}}`, and full JSON path navigation (`a.b.c`, `a/b`, `../parent`, `./this`, `.`, `@root`, `@index`, `@key`, `@first`, `@last`, `@level`, `@../index`, `../@index`, `[bracketed key]`).
  - Partials `{{> partial ctx key=val}}`, partial blocks `{{#> layout}}...{{/layout}}` with `{{> @partial-block}}`, inline partials `{{#*inline "name"}}...{{/inline}}`, dynamic partials `{{> (lookup ...)}}`, and automatic standalone partial indentation (`set_prevent_indent`).
- **Performance-first zero-copy evaluator & `Registry` (`eval.blood`, `registry.blood`, `escape.blood`):**
  - Pre-compiled `TemplateAst` cached in `std.SecureMap` and borrowed zero-copy via `get_view_str` on every `render`.
  - Read-only `ctx: Value` borrowed throughout evaluation and `{{#each}}` / `{{#with}}` iteration (using compact `BaseSeg.Index(u64)` / `BaseSeg.Key(str)` paths with zero context/element cloning).
  - Pre-sized single `std.text.Builder` output stream and single-pass ASCII fast-path HTML escaping (`0` heap allocations verified via `@budget(max_heap_allocs: 0)`).
  - Complete built-in helpers: `if`, `unless`, `each`, `with`, `lookup`, `log`, `raw`, `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `and`, `or`, `not`, `len`.
  - Extensible custom helpers (value, text/raw, wrapper/conditional/context/loop block helpers, and `helperMissing`/`blockHelperMissing` hooks) via `service HelperProvider` (zero closure captures).
  - `Registry` controls: `register_template_string`, `register_partial`, `register_template`, `unregister_template`, `clear_templates`, `set_strict_mode`, `set_dev_mode`, `set_prevent_indent`, `set_recursive_lookup`, `set_mustache_sections`, `set_escape_mode`, `set_max_recursion_depth`, `render`, `render_template`, `render_json`, `render_template_json`, and `*_with_helpers` variants.
- **Direct RFC 8259 JSON parser & `Value` model (`value.blood`):**
  - Insertion-order-preserving `Value` (`Null`, `Bool`, `Int`, `Float`, `String`, `Array`, `Object`), `ObjectBuilder`, direct single-pass `Value.parse_json` / `Value.parse_json_bytes`, `Value.from_std_json` bridge, and `Value.to_json_str`.
- **Comprehensive verification suite (40 test groups including 5 `std.Tape` property tests):**
  - Ported suites from `sunng87/handlebars-rust` covering helpers, whitespace/indentation, partials, inline partials, subexpressions, escapes, literal references, strict mode, Mustache spec, recursion guard, zero-alloc HTML escape budget, and fuzzing.
