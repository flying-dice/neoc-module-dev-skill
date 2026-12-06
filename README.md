# neoc-module-dev-skill

The `neoc-module-dev` agent skill.


An agent skill for working on neoc native modules: the `neoc-vnd-*` repositories that put a Luau API on a
Rust crate and ship it as a library neoc requires through a Luau alias (`.luaurc`), granted by the library's name.
This branch (`lute`) describes the process for neoc v0.3.0; `main` describes v0.2.0. It tells an agent how to

- name, require and grant a module under Luau's require-by-string (never `@neoc`, `@lute`, `@std`, `@batteries`;
  `--allow <name>` or `NEOC_ALLOW`; a grant trusts everything the module can do);
- follow neoc's error model (wrong usage raises with Luau's wording, bad content returns a typed `nil, err`),
  `buffer` for binary data and one Lute-style `.luau` definition file per module;
- change a module requirements first, features before code, and review it with fd-review before asking anyone;

- keep a module repository to what is its own, taking everything modules share from NeoC (`neoc-module`,
  `neoc-module-spec`, the kit, the reusable workflows), as the kit's `doctor --strict` DRY rules enforce;
- pin one NeoC version across the module kit image, the `neoc-module` and `neoc-module-spec` dependencies and NeoC's
  reusable workflows;
- lay out and write the module from the template: an mlua-ir API behind `neoc_module::module!` (so the luau-lsp
  definitions are generated and checked) over code that builds and walks values on the raw Lua stack;
- specify the module as user stories in Gherkin, run by cucumber-rs against the built library as a black box;
- hold two coverage gates at 100% of lines, one through the features and one through unit tests;
- stay performance-conscious at two levels with the neoc module kit: gungraun unit benches of the module's own
  functions, and the bench and per-function profile of the shipped library in neoc against its references (a release build of Lute, OpenResty, Go for information), each with
  baselines to compare before and after a change;
- wire CI and releases through NeoC's reusable workflows;
- keep the skill itself current as processes change and findings come in.

[`SKILL.md`](SKILL.md) is the skill; [`references/`](references) holds the detail it links to: `module.md`, `spec.md`,
`performance.md`, `coverage.md` and `ci.md`. New modules start from
[neoc-module-template](https://github.com/flying-dice/neoc-module-template), made from the reference module
[neoc-vnd-simd-json](https://github.com/flying-dice/neoc-vnd-simd-json), which already carries this skill.

## Install it in a module repository

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/neoc-module-dev-skill.git .agents/skills/neoc-module-dev
mkdir -p .claude/skills
ln -s ../../.agents/skills/neoc-module-dev .claude/skills/neoc-module-dev
git add .gitmodules .agents/skills/neoc-module-dev .claude/skills/neoc-module-dev
git commit -m "Add the neoc-module-dev skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link. A module
repository also carries the [fd-build](https://github.com/flying-dice/fd-build-skill) skill the same way
(`.agents/skills/fd-build`), for building in general, starting with the Gherkin written from the user stories (which
[fd-plan](https://github.com/flying-dice/fd-plan-skill) keeps); the kit's `doctor --strict` requires both.
Both read the same files.

Anyone cloning the module repository gets the skill with

```sh
git clone --recurse-submodules <module repository>
# or, in an existing clone
git submodule update --init .agents/skills/neoc-module-dev
```

## Update it

A module repository pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/neoc-module-dev
git add .agents/skills/neoc-module-dev
git commit -m "Update the neoc-module-dev skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/neoc-module-dev .claude/skills/neoc-module-dev
rm -rf .git/modules/.agents/skills/neoc-module-dev
git commit -m "Remove the neoc-module-dev skill"
```

## Change the skill

Edit it here, not inside a module repository's submodule, and push to `main`; module repositories pick it up
when they update. Keep it to what has been run: every command the skill gives must work in the neoc module
kit as published.
