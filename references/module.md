# Module layout and API

```
Cargo.toml              cdylib + rlib named <name>; default = ["module"], module = ["neoc-module/module"];
                        neoc-module (features = ["serde"] for a serde format), dev: neoc-module-spec (same pin),
                        cucumber = "0.23", gungraun = "=0.20.1"; [[test]] spec and [[bench]] units, harness = false
Cargo.lock              committed: everything builds --locked
.cargo/config.toml      macOS: -undefined dynamic_lookup (Luau comes from the neoc that loads the library)
src/lib.rs              the mlua-ir API, then neoc_module::module!(<name>, api)
src/<file>.rs           the work: building and walking values on the raw Lua stack
src/<file>_tests.rs     unit tests of <file>.rs, run with Luau embedded           references/coverage.md
types/<name>.luau       the definition file the schema generates (Lute's style), committed, for luau-lsp and the release
features/*.feature      the module's stories                                     references/spec.md
tests/spec.rs           their steps, then neoc_module_spec::run(...)
benches/units.rs        gungraun unit benches                                    references/performance.md
bench/kit.toml          module name and path, gate (1.5 / 1.1), references
bench/bench.lua         the operations, one adapter per side
bench/workloads.lua     the inputs, defined once for bench.lua, the unit benches and the size stories
.github/workflows/      ci.yml and release.yml calling NeoC's reusable workflows, nothing else   references/ci.md
.agents/skills/         this skill and fd-build (submodules); .claude/skills/<name> links to each
README.md, LICENSE-MIT, LICENSE-APACHE, .gitignore (target/, bench/out/)
```

The template's README also shows the `.luaurc` alias a user adds for `types/` (type checking) and for the library (loading). `kit doctor --strict` checks this layout and that nothing in it copies what NeoC provides (references/ci.md).

## The API is an mlua-ir module

```rust
use neoc_module::{mlua, mlua_ir};

/// JSON for neoc, over the simd-json crate.
#[mlua_ir::module("simd_json")]
mod api {
    use super::{mlua, mlua_ir};
    // ...
    /// JSON null, as `decode` returns it and `encode` accepts it.
    #[allow(non_upper_case_globals)]
    pub const null: mlua_ir::Null = mlua_ir::Null;

    /// Parse JSON text into plain Luau values …
    ///
    /// ```luau
    /// local doc = simd_json.decode('{"name":"ada"}') :: any
    /// assert(doc.name == "ada")
    /// ```
    pub fn decode(lua: &Lua, text: Bytes) -> mlua::Result<Result<Live<Json>, DecodeError>> { … }
}

neoc_module::module!(simd_json, api);
```

`neoc_module::module!(<name>, <api>)` writes `pub fn <name>(lua) -> Table` (the module table, for unit tests and
benches), `pub fn schema()` without the `module` feature (never in the shipped library), and with it the library's entry points
(the ABI symbol neoc checks). In `cargo test --lib` it adds two tests: `types/<name>.luau` is what the schema generates,
and every function has a ```` ```luau ```` example that runs. Write none of these yourself, and depend on neither mlua
nor mlua-ir (mlua-ir's macros find themselves through neoc-module).

- **Functions** take `lua: &Lua` first when they need the state, `mlua_ir::Bytes` for text that may not be UTF-8
  (an owned copy), `mlua_ir::Live<Reason>` for any value passed through unconverted, and return
  `mlua::Result<Result<T, E>>`: the outer error raises (Lua itself failed, or wrong usage), the inner is `nil, err`.
  A call that waits is an `async fn` (mlua-ir's macros build it through the host); never block the thread and never
  call mlua's async constructors (`create_async_function`, `add_async_method`) yourself.
- **Binary data** is a `buffer`. On mlua-ir's `lute` line `Bytes` accepts `string | buffer` and `mlua_ir::Buffer`
  returns one, declared `buffer`, as Lute's `@std/crypto` does; text that is only text stays a string (JSON text from
  `encode` is a string). Until then `Bytes` accepts and returns strings only.
- **Errors** are enums deriving `thiserror::Error`, `Serialize` and `mlua_ir::LuaError` with
  `#[serde(tag = "kind", rename_all = "snake_case")]`; a script gets `{ kind, …fields, message, op }`.
- **Values with no fixed shape** are `mlua_ir::unknown_reason!` types (`Unknown`/`Live`) that say why.
- **Constants** are `pub const`. A format's null is `mlua_ir::Null` (the null light userdata): no hand-written
  `Shape`, so nothing is left for coverage to miss.
- **Every function has a ```luau example** in its doc comment; `module!`'s test runs them all.
- After an API change: `NEOC_REGENERATE=1 cargo test --no-default-features --lib`, and commit
  `types/<name>.luau`: one Lute-style definition file (stub functions, `export type` short names, `return` the table),
  so luau-lsp types `require` through the same alias the script uses. `.d.ts` is not generated for the module.

## Bulk data stays off mlua's conversions

mlua's serde bridge (`to_value`, `from_value`, `SerializableValue`) makes every value an mlua reference
(`lua_xpush`, `lua_xmove`, `ValueRef` drops) plus an intermediate tree: it made a serde_json port 2–4× slower than
OpenResty's cjson. Do the work on the raw stack through `Lua::exec_raw`:

- **A serde format: `neoc_module::serde`** (feature `serde`). `encode(lua, value, &Options::JSON, |slot|
  format::to_vec(slot).map_err(|e| e.to_string()))` walks a table where it lies into the format's serializer;
  `decode(lua, &options, |push| push.value(deserializer))` pushes what the deserializer reports onto the stack. Both
  return `mlua::Result<Result<T, String>>`. `Options` holds what differs by format (an empty table as map or
  sequence, number keys as text or refused, NaN and infinity, null, the depth); start from `Options::JSON`. Its lines
  are NeoC's to cover, not the module's. simd_json encodes through it.
- **The crate's own fast representation** when it has one: simd_json decodes by walking simd-json's tape
  (`simd::to_tape`, iterated, not indexed) and pushing each node with `mlua::ffi` (`lua_createtable`,
  `lua_pushlstring_`, `lua_rawseti_`, `lua_rawset`); see its `src/decode.rs`.
- Inside `exec_raw` leave exactly the values to return, reset the stack on failure, and turn a failure into the inner
  error. Express the outer result with `.map(…)`, not `?` on its own line (see coverage.md).

Measured on simd_json: the mlua-ir call adds about 3,500–9,500 instructions per call against raw C functions (+0.6–1.6%
on a 96-job document, +0.0–0.1% on a 500-record one); the per-value work is unchanged. A required library is as fast
per call as a module linked into neoc; what costs is conversion code.

## Conventions

- **One name.** The `[lib]` name, kit.toml's `name` and the grant are one identifier, with no `@` and never `neoc`,
  `lute`, `std` or `batteries` (reserved). Import the wrapped crate under another name if it clashes
  (`simd = { package = "simd-json" }`). The user reaches the library through an alias of their own; the grant is the
  name, never the alias.
- **Say what the grant trusts.** The README names what a script can do once granted the module (decision 031: one
  grant per module, no narrower).
- **Pins.** Only `neoc-module` and `neoc-module-spec`, at the NeoC version the kit is, plus gungraun at the kit's
  runner version (0.20.1) and cucumber 0.23 (neoc-module-spec's).
- **Errors.** Wrong usage raises a string in Luau's wording with the caller's location
  (`invalid argument #1 to 'decode' (string expected, got 42)`, mlua-ir's detail inside the parentheses); content the
  module cannot convert returns a typed `nil, err`. mlua-ir passes a missing argument as `nil`. This is neoc's model
  for `@neoc/*` and third-party modules (decision 034); do not raise plain strings for content, as `@lute/*` does.
- **Limits.** Nest at most `neoc_module::MAX_DEPTH` (127, neoc's own limit and what serde_json reads back) in both
  directions, and bound anything a caller can make large; a table that contains itself must fail, not overflow. With
  the depth bounded the stack never reaches Luau's limit: grow it with `lua_checkstack` and `debug_assert!` the result
  rather than writing an error branch nothing can take.
- **Arrays.** Decoded arrays carry the metatable neoc publishes in the registry (`neoc_module::push_array_metatable`
  inside `exec_raw`; `neoc_module::ARRAY_METATABLE` is its key, and the neoc of the pinned version always publishes it),
  so an empty one round-trips as `[]` (where the module overlaps `@std/json`, convert exactly to Lute's representation); an encoder writes an empty table with it as an array and any other empty table
  as `{}` (the serde bridge does both). Unit tests and unit benches use `neoc_module::testing::lua()`, which publishes
  the marker as neoc does.
