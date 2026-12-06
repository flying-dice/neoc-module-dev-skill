# Performance

Every module is performance aware from its first commit: each performance criterion in the story names its reference,
and kit.toml gates each benched operation at 1.5x a reference's time and warns over 1.1x (`kit doctor --strict` refuses looser bounds or nothing gated), and two loops, both in the kit,
compare against saved baselines.

## Workloads, defined once

`bench/workloads.lua` is plain Lua that runs unchanged under neoc and Lute (Luau) and LuaJIT (so no `+=`, no `continue`) and
returns the inputs: simd_json's `document(bytes)` repeats a record holding every kind of JSON value, and `sizes` names
the two the benches time (`small`, 4 KB: the cost of a call; `large`, 512 KB: the cost per value). Three users, one
definition, so they never drift:

- `bench/bench.lua` requires it: `require("./workloads")` on the neoc and Lute sides (require-by-string; the harness
  keeps LuaJIT's bare name) and builds one operation per verb and size;
- `benches/units.rs` evaluates it in an embedded Luau: `lua.load(include_str!("../bench/workloads.lua")).eval()`;
- the size stories include it in their script (`include_str!`) and call `document(bytes)` for 4 KB to 5 MB.

## Units: the module's own functions

`benches/units.rs` (gungraun, `harness = false`, dev-dependency at the kit's runner version) runs each unit under
callgrind with Luau embedded and reports instructions, memory accesses and estimated cycles per call. Build the Lua
state (`neoc_module::testing::lua()`, as neoc sets one up) and inputs in a `setup` (not counted) and return the state so
its drop is not counted either. Bench the module through its export table, and add a floor that isolates the wrapped
crate (simd_json's `parse_only` parses into `serde::de::IgnoredAny`): the gap between floor and unit is the module's
own conversion, where the work usually is (72% of simd_json's 96-job decode; on the 512 KB document, 11.9M of 39.5M
instructions are simd-json's parse).

`kit units -- --save-baseline=before`, change, `kit units -- --baseline=before`. Counts repeat to within about 0.1%,
so a 1% change is real. Baselines live in the kit's cache volume.

## The module in neoc

- **Choose the references by what does the same task** (decision 036): a release build of the pinned Lute where Lute
  or `@std` does it (`kind = "lute"`), OpenResty where OpenResty does (`kind = "openresty"`, `kind = "lua"`), both
  where both do; a Go reference (`kind = "go"`) is reported and never gates. Gated references use fail above 1.5x and
  warn above 1.1x. The published Lute binary is unoptimised, so the kit's image carries a release build of the pinned
  Lute; never compare against the published one.
- `kit bench` times every operation in `bench/bench.lua` under neoc and under each `[[reference]]`
  (OpenResty's LuaJIT, Lute, Go), in rotated trials pinned to one CPU with a memory cap. The ratio is neoc's time over the
  reference's. A gated operation fails over `max_ratio` (1.5: more than 50% slower), on a different result, or when it
  raises, and passes with a `WARN` result (a GitHub annotation in CI) over `warn_ratio` (1.1: more than 10% slower).
  Ratios vary by runner: read a warning against the runner it came from. Use references as published, never built:
  `kind = "openresty"` for libraries OpenResty ships (cjson) and `kind = "lua"` for a pinned git revision of plain
  Lua. Name the adapter per side in `bench.lua` (`if jit then … else … end`), and never name the script after the
  module (a local file shadows the library).
- `kit profile OP --side neoc` runs the shipped library in neoc under callgrind: instructions per call (N calls minus
  none, so start-up cancels), total and per function. `--save-baseline`/`--baseline` compare totals and list the
  functions that moved. `--side REFERENCE` profiles the OpenResty side; `--perf` (with `--privileged`) adds sampled
  stacks and a flamegraph.

## Judging

- Decide on instruction counts; they do not depend on the machine. Wall-clock ratios on Docker Desktop vary by several
  percent between runs; the gate that counts is Linux CI.
- Report before and after for every unit and touched operation, and name the functions that moved. A function whose
  count jumps while the total does not was only un-inlined.
- An increase needs a reason (a new check, a correctness fix, a measured trade such as mlua-ir's per-call cost for
  generated definitions). Otherwise the change is not done.
- Functions inside neoc show as addresses (`0x… [neoc]`) because neoc is stripped: they are the Luau VM and table code
  the module calls into. Fewer of them per value is the usual win.
- Know what the reference is: a baseline only means something if people use it. Check before trusting a ratio.
