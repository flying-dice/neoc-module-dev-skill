# The executable spec

`features/*.feature` is the module's specification, run by cucumber-rs (`tests/spec.rs`) against the built library as
a black box. How to write and keep Gherkin in general (features from the user stories and acceptance criteria,
scenario first, one behaviour per scenario, black-box steps, refactoring without changing the features) is the executable specs part of
the [fd-build](https://github.com/flying-dice/fd-build-skill) skill, which every module carries beside this one
(`.agents/skills/fd-build`); the stories themselves follow [fd-plan](https://github.com/flying-dice/fd-plan-skill).
This page covers only what is
module-specific: the story set, neoc-module-spec and the kit. Write it for the person who uses the module: when the stories are complete, every line of `src/` runs
under them (the feature coverage gate); a line no story reaches is a missing story or code nobody needs.

## Stories, not functions

Organise features by what a module developer needs, not by function name. Each opens with one story:

```gherkin
Feature: Edit a JSON document without corrupting it
  As a module developer
  I want a document I decode and encode again to come back the same
  So that I can read a file or a response, change it, and write it back
```

The set simd_json has, as a starting point for any module:

| feature | the need |
|---|---|
| `encode.feature`, `decode.feature` (or the module's own verbs) | pass my data in, get the result out |
| `round-trip.feature` | edit a document without corrupting it (null, empty arrays, numbers) |
| `failures.feature` | be told why something cannot be converted, without a crash; a wrong call fails loudly |
| `untrusted-input.feature` | hostile input (nesting past 127 levels, a table that contains itself) refused safely |
| `sizes.feature` | documents from 4 KB to 5 MB, each holding every kind of value, come back the same |

Three more run for every module and are not in the repository: neoc-module-spec renders `require.feature` (load it
through an alias once granted by the library's name, with `--allow` and through `NEOC_ALLOW`; refused otherwise), `types.feature` (every export declared, every declaration exported)
and, with the kit's bench report, `performance.feature` (`@kit`: one outline per `[[reference]]`, bounded by
`max_ratio`). A module file of the same name is refused, and `kit doctor --strict` refuses a module feature that uses
their steps.

- One behaviour per scenario, named by what it means: "An empty array stays an array, and an empty object an object".
- Concrete Luau and the module's real output in the steps: `When I encode { "build", "release", 3 }`,
  `Then I get the JSON ["build","release",3]`.
- Specify the contract a script sees: the value, `nil` and an error for content (check its message), a raise for
  wrong usage (the string `invalid argument #1 to 'f' (...)`), sentinels such as `simd_json.null`.
- Where the module does what a `@std/*` API does, add a scenario that runs both and compares them (the pattern of
  neoc's feature 030, which compares with Lute), so the conversion stays exact.
- Binary results are checked as a `buffer` (`Then I get a buffer of ...`); inputs are given as a string and as a
  buffer.
- Never mention the test machinery: no HTTP, request IDs, error codes, hosts or competitors (except in performance).
- Unordered output is compared for equivalence ("Then I get JSON equivalent to …"), ordered output exactly.
- Gherkin table cells only escape `\|`, `\\` and `\n`: put other backslashes in step text, and name inputs a cell
  cannot spell (`a table that contains itself`, `text that is not UTF-8`, `empty text`) and map them in the steps.
- Avoid step wordings where one is a prefix of another ("I decode …" and "I decode and encode …"): cucumber-rs fails
  on an ambiguous match. Prefer "When the JSON … is decoded and encoded again".

`sizes.feature` builds each document from `bench/workloads.lua`, the same generator the benches use (included in the
scenario's script with `include_str!`): one record holding every kind of value (for JSON: object, array, nesting,
empty array and object, text with escapes and non-ASCII, negative, fraction, exponent, true, false, null), repeated
until the size. The script decodes and encodes it and prints both; the Rust step compares them with an independent
parser, numbers by value (`1.5e3` written back as `1500` is the same number).

## Steps: neoc-module-spec

`tests/spec.rs` is a `[[test]] name = "spec", harness = false` target with dev-dependencies `neoc-module-spec` (the
NeoC pin), `cucumber = "0.23"` and whatever the module's own steps compare with (`serde_json`). It keeps only the
module's own steps and fixtures and ends with:

```rust
fn main() {
    neoc_module_spec::run(env!("CARGO_MANIFEST_DIR"));
}
```

What neoc-module-spec gives it:

- **The World**, `neoc_module_spec::Spec`: a When step sets `world.call` to a Luau expression; Then steps judge
  `world.value_text()` (the value as text), `world.message()` (an error's message) or `world.outcome(...)`. State of the
  module's own steps lives in `world.state::<T>()`.
- **Generic steps**: `When I call <luau>`, `Then I get the value <luau>` (compared in Luau, where `nil` and a null
  sentinel differ), `Then I get nil and a message [mentioning "..."]`, `Then the call raises "..."` (the raised string contains the text; use the full `invalid argument #n to 'f' (...)` wording to pin an argument error).
- **Helpers**: `run_script(script)` runs a Luau script that requires the module, as a user's would;
  `luau_text(text)` quotes text for Luau; `fixture(name)` maps the inputs every module names (`empty text`,
  `a table that contains itself`, `data nested 200 levels deep`, `a string that is not UTF-8`); chain the module's own
  fixtures in front of it.
- **The kit contract**: the kit runs the spec with `NEOC`, `SPEC_LIBRARY` (the built library),
  `SPEC_BENCH_REPORT` (bench.json; `@kit` scenarios run only with it), `SPEC_CONFIG` (the kit.toml read) and
  `SPEC_MODULE` (the module's name). neoc-module-spec reads them and the module's name, gate and references from
  kit.toml, and fails at once, naming the `kit spec` command, when one is missing. A module's steps never read them,
  never build or find the library, and never define a World (`kit doctor --strict` refuses each).

Each scenario is one Luau script that requires the module and prints one result line; the Rust steps judge it.
Compare JSON (or whatever the module produces) in Rust with an independent parser, never with the module under test.
Judge a new step by reading it: it checks everything its wording says, so it would fail if the behaviour broke
(no mutation testing).
