# Coverage

Two gates, each 100% of the lines of the module's own `src/`, measured two ways. CI holds both on Linux. Neither counts
dependencies (neoc-module's serde bridge and `mlua_ir::Null` are NeoC's to cover), the toolchain or `src/*_tests.rs`.
Lines are gated; regions are reported, not gated.

- **Features, black box: `kit spec --coverage --no-bench`.** The release library built with coverage instrumentation,
  loaded by the image's neoc while the spec runs; every neoc process writes a profile, and the kit reports against the
  library (`bench/out/coverage-features.txt`). This is the check that the stories are complete.
- **Units, white box: `kit coverage-units`.** The Rust unit tests in-process with Luau embedded, through
  `cargo llvm-cov --no-default-features --lib` (`bench/out/coverage-units.txt`), including the two tests
  `neoc_module::module!` adds.

simd_json holds both at 100% (79 of 79 lines through the features).

## Writing for both gates

- Keep unit tests beside the code in `src/<file>_tests.rs`, included as
  `#[cfg(all(test, not(feature = "module")))] #[path = "<file>_tests.rs"] mod tests;`, so coverage measures the module,
  not its tests (a test helper's `panic!` closure would otherwise count as a missed line). The API's own tests are
  `src/lib_tests.rs`.
- Unit tests may drive internals directly where the API cannot reach them (a full stack, serde's `expecting` through
  `&dyn serde::de::Expected`). A feature cannot: a line no story reaches is a missing story or code nobody needs.
  Add the story, or remove the code; do not keep defensive branches nothing can reach.
- A generic function is compiled once per type, and llvm-cov misses a line when any instantiation misses it. Make
  helpers non-generic (return `Result<_, String>` and convert at the call site with `map_err(de::Error::custom)`).
- A `?` alone on a line (`}?;` after a block) owns only the error path, so the line counts as never run. Write the
  outer result as `result.map(|value| …)` instead.
- A `debug_assert!` whose arguments rustfmt splits over lines (past 60 characters) leaves its condition's line unrun
  in the release library, so feature coverage misses it: keep it on one line with a short message.
- `module!` compiles dev-only code out of the shipped library (`schema()` and its tests only without the `module`
  feature), so feature coverage does not count it and unit tests still do. Code in a macro counts on the macro's line.
- Do not implement traits whose required methods no story can call (serde's `Visitor::expecting`): walk the crate's own
  representation, or use `neoc_module::serde`, whose visitors are NeoC's.
- A format's null is `mlua_ir::Null`. A hand-written `Shape` for a constant ran only when the schema was built, which
  the shipped library never does, so its lines stayed uncovered by features; `mlua_ir::Null` closed that gap.
- Error paths count like any other: a raise for wrong usage and a returned `nil, err` each need a scenario.
- The kit lists the missed lines with their source, from the per-instantiation view: start there.
