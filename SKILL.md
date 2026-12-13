---
name: neoc-module-dev
description: Build, specify, test and tune a third-party neoc native module, a Rust library neoc requires through a Luau alias. Use when creating or changing a neoc-vnd-* module, writing its Gherkin features, wiring its CI or release, or making it faster with unit benches, the kit bench against its references (Lute, OpenResty), profiles, coverage gates and baselines.
---

# Work on a neoc native module

> **This branch (`lute`) describes the process for neoc v0.3.0**, the first release with Lute's semantics. `main`
> describes v0.2.0. The pins and commands below name v0.2.0 until [When v0.3.0 is cut](#when-v030-is-cut).

A native module puts a Luau API on an existing Rust crate (simd-json, toml, ...). It ships as a shared library
(`.so`, `.dylib` on macOS) that a script requires through a Luau alias, once it is granted the library's name. Nothing
is linked into neoc. A new module starts from
[flying-dice/neoc-module-template](https://github.com/flying-dice/neoc-module-template), made from the reference module
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json); its README says which files to rewrite and which
to keep. Never invent a layout.

This skill covers third-party native modules, the `neoc-vnd-*` repositories included. Other modules follow other
processes: `@lute/*` and `@std/*` are Lute's, and `@neoc/*` is neoc's own library, kept in neoc's repository under its
requirements vault (the lute-compat skill for the former). **Never name a module `@neoc`, `@lute`, `@std` or
`@batteries`**: those are reserved.

## Name it, require it, grant it

- **The library name is the identifier.** The `[lib]` name, kit.toml's `name` and the grant are one identifier
  (`simd_json`), with no `@` and no prefix. Import the wrapped crate under another name if it clashes.
- **Required through an alias.** `require` follows Luau's require-by-string as Lute implements it. A native library
  resolves where a `.luau` file would: the user maps an alias to it in `.luaurc` (or `.config.luau`) and requires the
  alias, or requires a relative path:

  ```json
  { "aliases": { "simd_json": "./native/simd_json" } }
  ```

  ```luau
  local json = require("@simd_json") -- or require("./native/simd_json")
  ```

  There is no search path of neoc's own: no `package.cpath`, no `LUA_CPATH`, no bare `require("simd_json")`. The alias
  is the user's; the module's README shows the `.luaurc` line and where to put the library.
- **Granted by the library name, never the alias.** `neoc --allow simd_json script.luau`, or
  `NEOC_ALLOW=simd_json` (the same names `--allow` takes, combined with flags, `neoc.json`, the trust store and the
  prompt; child processes inherit it). Aliases are per project, so the grant must not depend on one. A native grant
  records the name only, never a file hash.
- **A grant trusts everything the module can do.** There is one grant per module and no per-capability grants. The
  module's README says plainly what a script can do once it holds the grant (read files, open sockets, run programs, or
  "nothing outside its arguments"), and does not present it as narrow.

## Keep only what is the module's own

Modules are many and anyone may write one, so everything they share comes from NeoC at the module's NeoC version, and
a repository keeps only its API, its code, its stories and steps, its workloads and its README:

- `neoc-module`: mlua and mlua-ir (`use neoc_module::{mlua, mlua_ir}`), `neoc_module::module!` (the entry, the ABI
  symbol, `schema()` and the definitions and doc-example tests), `MAX_DEPTH`, the array marker, the serde bridge and
  the test helpers. [Layout and API](references/module.md)
- `neoc-module-spec`: the cucumber World, the kit contract, the generic steps and the require, types and performance
  features. [Writing the features](references/spec.md); writing Gherkin in general, from the user stories and
  acceptance criteria an `fd-plan` vault holds, is the fd-build skill, which every module carries beside this one.
- The module kit image and NeoC's reusable CI and release workflows. [CI, release and pins](references/ci.md)

`kit doctor --strict`, the first job of CI, refuses a repository that copies any of it (a direct mlua or mlua-ir
dependency, a hand-written `luaopen_`, a standard feature, the kit's harness, …) or leaves out a template file (the
features, spec, unit benches, kit.toml, generated definitions, both workflows, both skill submodules, the licences), and
names the rule and the fix. When a module needs something every module would want, add it to NeoC (a step, a helper,
a workflow input), not to the module. [The DRY rules](references/ci.md#dry-rules)

## Pin one NeoC version

The module kit image, the `neoc-module` and `neoc-module-spec` dependencies and NeoC's reusable workflows name the
same NeoC version: a release (`0.2.0`: image `:0.2.0`, both crates at `tag = "v0.2.0"`, workflows `@v0.2.0` with
`neoc: 0.2.0`) or edge (image `:edge`, both crates at a develop `rev`, CI `@develop` with `neoc: edge`). `release.yml`
always names a release. The kit refuses a mismatch and names the fix. [CI, release and pins](references/ci.md)

The process in this skill targets **v0.3.0** ([decision 036](https://github.com/flying-dice/neoc/blob/lute/crates/neoc/requirements/decisions/036-external-modules-move-after-lute-lands-as-v0-3-0.md)):
neoc's `lute` branch merges into `develop`, v0.3.0 is cut, and the kit, this skill's pins, the template and the
`neoc-vnd-*` repositories move together. Until then a module on `develop` still builds against v0.2.0 semantics
(`package.cpath`), so do not start module work on the new process before the release.

## Use the module kit for every check

`ghcr.io/flying-dice/neoc-module-kit:<neoc>` holds that NeoC's neoc, the performance references (OpenResty; with v0.3.0 a release build of the pinned
Lute, and Go as an informative one), the Rust toolchain, valgrind, perf, gungraun and cargo-llvm-cov. Run it from the repository root; it builds what it tests and
writes reports to `bench/out/`:

```sh
kit() { docker run --rm -v "$PWD:/work" -v neoc-kit-cache:/cache ghcr.io/flying-dice/neoc-module-kit:edge "$@"; }
kit doctor --strict             # the pins and the DRY rules, as CI checks them; nothing built
kit spec                        # bench, then the features against the built release library
kit spec --no-bench             # the features only
kit spec --coverage --no-bench  # feature coverage gate: 100% of src/ lines, black box
kit coverage-units              # unit coverage gate: 100% of src/ lines, white box
kit lint                        # rustfmt's default style and clippy -D warnings, on every target
kit units -- --save-baseline=NAME | --baseline=NAME             # gungraun unit benches, instructions per call
kit profile OP --side neoc [--save-baseline NAME | --baseline NAME] [--perf]   # per-function cost in neoc
kit bench                       # paired timing against each reference of kit.toml
kit neoc run ...                # neoc with the built module, granted through NEOC_ALLOW; also luajit, resty, sh
```

`--perf` needs `--privileged`. Test only through the kit: the spec, bench and feature coverage treat the built library
as a black box, in the same container, with the image's neoc. Outside the kit, only
`NEOC_REGENERATE=1 cargo test --no-default-features --lib` (rewrite the definitions) and `cargo fmt` (rustfmt's
default style, no configuration) are needed.

## Behave like neoc's own library

- **Errors.** Wrong usage raises a string in Luau's wording and location (`invalid argument #1 to 'decode' (string
  expected, got nil)`). Bad content (input, I/O, the network) returns a typed `nil, err` table the script can inspect.
  Not Lute's plain-string errors for content: those belong to `@lute/*`, which must behave as Lute's do
  ([decision 034](https://github.com/flying-dice/neoc/blob/lute/crates/neoc/requirements/decisions/034-neoc-modules-keep-fd-builds-error-model.md)).
  [Layout and API](references/module.md)
- **Reference first.** Large payloads stay in Rust and reach the script as handles, not tables; scalars come out as
  Luau values (decision 029).
- **Binary data is `buffer`.** On mlua-ir's `lute` line a binary argument accepts `string | buffer` and a binary result
  is a `buffer`, as Lute's `@std/crypto` has it. Until mlua-ir's `lute` line is the pin, `mlua_ir::Bytes` is string
  only: do not hand-build buffers.
- **Overlap with `@std`.** Where the module does what a `@std/*` module does, name the difference and convert exactly
  (a scenario compares the two). Where Lute has the API, its shape wins.
- **Types are one `.luau` definition per module**, written the way Lute writes `definitions/<m>.luau` and generated
  from the schema, so luau-lsp types `require("@<alias>")` through the same alias. `.d.ts` is not a gate
  ([decision 035](https://github.com/flying-dice/neoc/blob/lute/crates/neoc/requirements/decisions/035-type-definitions-are-one-luau-file-per-module.md)).
- **Waits yield.** A call that waits is `async fn` and never blocks the thread.

## Change a module

0. **Requirements first.** Write the story and its verifiable acceptance criteria before any code (the stories are the
   [fd-plan](https://github.com/flying-dice/fd-plan-skill) kind; a module repository keeps them at the head of each
   `.feature`). Each performance criterion names its reference: "at most 1.5x `<reference>`". A decision that is the
   module owner's to make (a convention, a gate) is asked of them and recorded with the module's requirements, not
   settled silently in the code.
1. **Features before code.** Add or change the scenario in `features/` for each criterion, from the module developer's
   side (fd-build's executable specs). Run `kit spec --no-bench` and see it fail. [Writing the features](references/spec.md)
2. **Record baselines** before touching code: `kit units -- --save-baseline=before`, and for each operation the change
   touches `kit profile OP --side neoc --save-baseline before`.
3. **Make the change**, keeping the module's conventions. [Layout and API](references/module.md)
4. **Check it:** `kit doctor --strict`, `kit lint`, `kit spec`, `kit spec --coverage --no-bench`,
   `kit coverage-units`, `kit units -- --baseline=before`, `kit profile OP --side neoc --baseline before`.
5. **Review it yourself with fd-review** before asking anyone: the checklist is the reviewer's, so a round of review
   approaches one.
6. **Report the numbers** with the change: each unit's and operation's instructions per call before and after, the
   functions that moved, the bench ratios against each reference and both coverage figures.
   [Performance](references/performance.md), [Coverage](references/coverage.md)

A change is not done while `doctor --strict` reports a finding, `lint` fails, a scenario fails, either coverage gate
is under 100% of lines, a unit or operation costs more instructions than its baseline without a stated reason, a gated
bench ratio is over its `max_ratio` (1.5) on Linux CI (a ratio over `warn_ratio`, 1.1, passes, but say why in the
change), the definitions are not the ones the schema generates, or fd-review has an open finding.

## When v0.3.0 is cut

The pins and commands in this skill and its references name v0.2.0 on `main`. When neoc's `lute` branch is merged
into `develop` and v0.3.0 is published, in the one coordinated step of decision 036:

- [ ] Run every command in this skill against the published `:0.3.0` kit, and fix any that differ (the new `kit.toml`
      reference kinds, `NEOC_ALLOW` in the spec, the loading of a native library through an alias, the one-file
      definitions check). Only what ran stays.
- [ ] `references/ci.md`: every `0.2.0` / `v0.2.0` becomes `0.3.0` / `v0.3.0` (image, both crates, both workflows).
- [ ] Merge `lute` into `main` here, so `main` describes v0.3.0, and drop the banner at the top of this file.
- [ ] neoc-module-template: the alias loading, `types/<name>.luau`, `require("./workloads")`, the `kit.toml`
      references and the v0.3.0 pins, with this skill's new pin.
- [ ] Each `neoc-vnd-*` repository moves to the template at v0.3.0; `neoc-vnd-serde-json` and `neoc-vnd-toml` are
      regenerated from it first.

## Keep this skill current

This skill is the shared memory of how modules are built. When a piece of work changes a process (a kit command, a
workflow input, a convention, a gate, a DRY rule) or turns up something the next agent should know (a pitfall, a
measured cost, a fix that took a while to find), update the skill in the same piece of work:

1. Edit it in [flying-dice/neoc-module-dev-skill](https://github.com/flying-dice/neoc-module-dev-skill), never inside a
   module's `.agents/skills/neoc-module-dev` submodule. Like the module repositories, it takes changes on GitLab
   ([flying-dice/nc/neoc-module-dev-skill](https://gitlab.beluga-sirius.ts.net/flying-dice/nc/neoc-module-dev-skill)),
   and GitHub receives them from GitLab's mirror.
2. Keep it to what has been run: every command must work in the published kit, and every number must come from a
   measurement.
3. Merge it to `main` through a GitLab merge request, never a GitHub push or pull request, then bump the submodule in
   the module repository you are working in (`git submodule update --remote .agents/skills/neoc-module-dev`) and commit
   the new pin with your change. When the change is to how every module is laid out, change the template
   (neoc-module-template) and the kit's DRY rules in NeoC with it.
