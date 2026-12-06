# CI, release, pins and the DRY rules

The versions here are v0.2.0, as on `main`; the [checklist in SKILL.md](../SKILL.md#when-v030-is-cut) says what changes
when v0.3.0 is cut.

## One NeoC version in four places

| | a release (`0.2.0`) | edge (NeoC `develop`) |
|---|---|---|
| `neoc-module`, `neoc-module-spec` in Cargo.toml | `{ git = "https://github.com/flying-dice/neoc", tag = "v0.2.0" }` | `{ git = "https://github.com/flying-dice/neoc", rev = "<develop commit>" }` |
| kit image | `ghcr.io/flying-dice/neoc-module-kit:0.2.0` | `ghcr.io/flying-dice/neoc-module-kit:edge` |
| ci.yml | `uses: …/native-module-ci.yml@v0.2.0` with `neoc: 0.2.0` | `uses: …/native-module-ci.yml@develop` with `neoc: edge` |
| release.yml | `uses: …/native-module-release.yml@v0.2.0` with `neoc: 0.2.0` | the same: a release is never built on edge |

mlua and mlua-ir come with neoc-module and are never pinned again. Change everything together, then
`cargo update -p neoc-module -p neoc-module-spec`. The kit refuses a mix before building (exit 2, naming the fix), and
refuses a library its neoc would not load after building it. Under edge a `rev` other than the kit's commit only gets a
note, since the ABI check decides. The workflows also refuse a run whose own ref is not the one `neoc` names (they read
it with `actions: read`).

## Caller workflows

Two files, each one job calling NeoC's reusable workflow; nothing else in `.github/workflows/`.

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
  actions: read          # lets the workflow check its own ref against `neoc`
jobs:
  ci:
    uses: flying-dice/neoc/.github/workflows/native-module-ci.yml@develop   # @v0.2.0 at a release
    with:
      neoc: edge                                                           # 0.2.0 at a release
```

The CI runs `doctor --strict` first (the pins and the DRY rules), then on Linux amd64 and arm64 in the kit: `spec`
(with the bench), `spec --coverage --no-bench`, `units`, `coverage-units` and `lint` (rustfmt's default style,
clippy `-D warnings`), writing bench.md and both coverage reports
to the job summary and uploading `bench/out`. On macOS arm64 and x86-64 it builds the release library and runs the spec
against the `v<neoc>` neoc binary; for edge, which has no macOS binaries, those jobs are skipped with a notice. Its
inputs `coverage`, `units` and `macos` stay on and `spec-args` never holds `--no-bench`: every module holds the same
gates (`doctor --strict` refuses otherwise).

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
permissions:
  contents: read
jobs:
  release:
    permissions:
      contents: write    # attach to the release (checked on every run, not only tags)
      actions: read
    uses: flying-dice/neoc/.github/workflows/native-module-release.yml@v0.2.0
    with:
      neoc: 0.2.0
```

The release builds Linux (ubuntu-22.04, ubuntu-22.04-arm: glibc 2.35) and macOS (macos-15, macos-15-intel), names the
library `neoc-<name>.so|dylib`, checks it with `neoc module check`, packages `neoc-<name>-<version>-<target>.tar.gz`
with `types/<name>.luau` and a manifest.json (name, version, target, ABI, neoc), writes a `.sha256` for each, specs
each unpacked archive, and on a tag `v<crate version>` attaches them to the GitHub release. It refuses edge, so while a
module follows edge its release.yml already names the release it will move to; release only once Cargo.toml and ci.yml
name it too.

## DRY rules

`kit doctor` checks them after the pins (warnings); `kit doctor --strict`, the first job of both workflows, fails on
any. Each finding is `[rule] what is wrong: the fix`. The full table is NeoC's `tooling/module-kit/README.md`, "DRY
rules"; in short:

| rule | refuses |
|---|---|
| `one-pin` | mlua, mlua-ir or mlua-ir-gen in any dependency table |
| `neoc-crates` | neoc-module (dependencies) or neoc-module-spec (dev-dependencies) missing, from a path, branch or version, or at two refs; `[features]` other than `default = ["module"]`, `module = ["neoc-module/module"]` |
| `targets` | `[lib]` not named for the module or without cdylib and rlib; no `[[test]] spec` or `[[bench]] units` with `harness = false` |
| `entry` | no single `neoc_module::module!(<name>, …)`; a hand-written `#[mlua::lua_module]`, `luaopen_`, `abi!()`, `neoc_module_abi`, `schema()`, `__mlua_ir_install`, or a copy of the definitions or doc-example test |
| `shared-code` | a `rustfmt.toml`, `clippy.toml` or `rust-toolchain` of its own; a `"neoc.array_metatable"` literal or `MAX_DEPTH` of its own; in `tests/` a World of its own or a direct read of `SPEC_*`; a `harness.lua` beside the bench script |
| `standard-features` | `features/require.feature`, `types.feature`, `performance.feature`, or a feature using their steps |
| `layout` | the crate not at the repository root; a missing `Cargo.lock`, `.cargo/config.toml` link setting, `README.md`, `features/*.feature`, `tests/spec.rs` ending in `neoc_module_spec::run(...)`, `benches/units.rs`, bench script, or generated `types/<name>.luau`; a `.gitignore` that does not ignore `target/` and `bench/out/` |
| `licence` | no `license` in Cargo.toml, or no `LICENSE-<ID>` for a licence it names |
| `workflows` | anything but ci.yml and release.yml; a job that does not call NeoC's workflow; ci.yml at another NeoC than the kit's, without `pull_request`, or with a gate turned off; release.yml whose ref and `neoc` differ (or differ from a release kit's), or with `spec: false` |
| `skill` | either skill not a submodule (`.agents/skills/neoc-module-dev` from flying-dice/neoc-module-dev-skill, `.agents/skills/fd-build` from flying-dice/fd-build-skill), or its `.claude/skills/<name>` not a symlink to it |
| `performance` | `max_ratio` over 1.5, `warn_ratio` missing or over 1.1, or no reference gating an operation (a Go reference is informative and never gates) |

A module that needs something every module would want gets it added to NeoC (a step in neoc-module-spec, a helper in
neoc-module, an input of the workflows), and the template and the rules change with it.

## Images

NeoC's `images.yml` publishes `neoc`, `neocloud` and `neoc-module-kit` for linux/amd64 and linux/arm64:
`ghcr.io/flying-dice/<image>` is the default and the name to pin; Docker Hub `flyingdice/<image>` carries the same
images and tags for GUIs and tools that only source from Docker Hub. `edge` follows each push to `develop` (about 40
minutes after it; a newer push replaces a build still waiting to start); `<version>`, `<major>.<minor>` and `latest`
follow tags. A kit change is only in a module's CI once the edge image is published: wait for images.yml before
relying on it.
