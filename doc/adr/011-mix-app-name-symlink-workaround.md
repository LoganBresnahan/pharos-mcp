# 011. Local Mix.Task workaround for hex package name vs OTP application name mismatch

**Status:** Accepted; upstream fix landed in Gleam 1.17.0
([gleam-lang/gleam#5702](https://github.com/gleam-lang/gleam/pull/5702),
merged 2026-05-11). Workaround stays until `mist` / `glisten` /
`gramps` republish under Gleam ≥1.17.0 (see "Retirement" below).
**Date:** 2026-05-04

## Context

Milestone 5 added `mist` as the HTTP transport. Mist (transitively) depends on `hpack_erl`, a hex package whose hex name (`hpack_erl`) differs from its OTP application name (`hpack`). The `pkg_name` field in `.app.src` exists in OTP exactly for this case, and rebar3 + `gleam build` both honor it. Mix does not.

When Mix runs `mix compile` against this project, its `Mix.Dep.Loader.validate_app/1` step builds the path `_build/<env>/lib/<dep.app>/ebin/<dep.app>.app` from the dep's atom (`dep.app == :hpack_erl`, taken from mist's published metadata). It looks for `_build/dev/lib/hpack_erl/ebin/hpack_erl.app`, finds none — the actual file written by rebar3 is `hpack.app` (named after the OTP application) — and refuses to compile. Helpful suggestion in the error message: "try changing the dependency name to `:hpack`."

Three layers contribute:

1. Mist's published Hex metadata writes the hex package name into the `app` field of each requirement entry instead of the OTP application name. The bug is on Gleam's `gleam publish` side, in `compiler-cli/src/publish.rs`. A fix has been drafted (see [gleam-fix.md](file:///home/oof/gleam-fix.md)) and the issue filed with `gleam-lang/gleam`.

2. `mix.lock` records what the Hex registry says, which is mist's broken metadata. Lock is authoritative for transitive resolution. Even if a future patched `mix_gleam` rewrites `deps/mist/mix.exs` correctly post-fetch, lock-level resolution still treats the dep as `:hpack_erl`.

3. Mix's `Mix.Dep.Loader` ignores `pkg_name` from `.app.src` (per [elixir-lang/elixir#10284 (2020)](https://github.com/elixir-lang/elixir/issues/10284), José Valim's stance is that consumers should use `{:otp_name, "...", hex: :hex_name}` syntax, putting the burden on whoever declares the dep — fine for direct deps, impossible for transitives whose declaration the consumer doesn't control).

The clean fix lives in Gleam's publish tooling. Until that fix lands and mist republishes with it (which also requires Hex's "no republishing same version" policy to be navigated via a new minor release), every consumer that uses Mix to build pharos hits this wall.

Milestone 6 (Burrito + npm distribution) requires `mix release`, which depends on `mix compile`. Without unblocking the build chain, M6 cannot ship. Three options were considered.

**Option A — Wait for upstream Gleam fix + mist republish.** Cleanest, no local code. Timeline indeterminate; depends on Gleam team review, Gleam release cadence, mist maintainer responsiveness, and the natural minor-bump pace of mist. Plausibly weeks to months. Blocks M6 entirely until then.

**Option B — Replace mist with cowboy or inets:httpd.** Removes the dependency on `hpack_erl`. Lift: ~150–300 lines of Erlang FFI to drive cowboy from Gleam, plus rewriting `pharos/mcp/http`. Cowboy's transitives (`cowlib`, `ranch`) have well-aligned hex/app names. Real cost: significant Erlang plumbing for what is otherwise a working M5 implementation. Future cost: lose Gleam-native HTTP types, gain Erlang interop surface to maintain.

**Option C — Local Mix.Task that creates the missing `<hex_name>.app` files post `deps.compile`.** Detects the mismatch by walking `_build/<env>/lib/<dep>/ebin/`, and when no `<dep>.app` is present but exactly one `*.app` is, copies the actual file to the expected name. Mix's `validate_app/1` then succeeds. Runtime is unaffected — Erlang's application controller resolves applications by their declared name, not by filename, so the copy is a no-op when the BEAM starts. Cost: ~50 lines of Elixir + a `mix.exs` alias entry + a doc-comment.

The forces:

- **M6 has a date pressure** that A does not satisfy.
- **B is a sledgehammer** for a tooling-naming bug that is not architectural.
- **C is mechanical and reversible.** The Mix.Task is removed when mist republishes against a Gleam release that includes the publish fix. No structural code change.
- **C is bounded.** It applies to any dep whose `_build/.../ebin/` directory contains exactly one `.app` whose name differs from the directory. That set is tiny in practice; today it is `hpack_erl` only. If it grows in the future, the dynamic detection catches new cases without code changes.

## Decision

Adopt **Option C**: ship a Mix.Task at `lib/mix/tasks/pharos/fix_app_names.ex` that creates `<hex_name>.app` as a copy of the actual `<otp_app>.app` whenever the two names differ. Wire it into the `deps.compile` alias in `mix.exs` so it fires on every Mix path that builds deps (`mix compile`, `mix test`, `mix release`).

### Mechanism

The hook runs in three steps for each `<dep>/ebin/` whose dep name does not match its `.app` file's OTP application name:

1. **Wrapper `.app` file.** Walks `_build/<env>/lib/`. For each subdirectory `<dep>/`, checks `<dep>/ebin/<dep>.app`. If absent and exactly one `*.app` file is present in `<dep>/ebin/`, writes a wrapper file at `<dep>.app` declaring an empty application named after the hex package that depends on the real OTP application. This satisfies Mix's `validate_app/1` filename check during `mix compile`. If zero or multiple `*.app` files are present, no action — the situation is either not-yet-compiled or genuinely ambiguous.

2. **Mirror directory under the OTP name.** Creates `_build/<env>/lib/<otp_name>/` as a symlink to `<dep>/` (Windows fallback: full copy via `File.cp_r/2`). `mix release` walks the application graph, resolving each dependency by its OTP application name through `:code.lib_dir/1`, which expects a directory whose parent is named `<otp_name>` containing an `ebin/<otp_name>.app` file. Without the mirror, release fails with `** (Mix) Could not find application :<otp_name>` even though the `.app` file exists under the hex-named directory. The mirror points at the same beam files; updates to one are visible through the other.

3. **Code-path registration.** Calls `:code.add_pathz('<otp_name>/ebin')` so the running mix VM's code server sees the mirror directory. Mix only adds paths for declared deps when the project starts, so without this step the symlink is in place on disk but `:code.lib_dir(:<otp_name>)` returns `{:error, :bad_name}` — the application controller never sees the mirror because `<otp_name>` is not a Mix-declared dep. `add_pathz` (append, not prepend) is used so it does not shadow legitimate apps with the same name should one ever exist.

Symlink rather than copy in step 2: avoids drift between the two directories and keeps disk usage flat. Copy is the Windows fallback because Windows symlinks require admin or developer mode. The duplicate paths live only in `_build/`; nothing is committed.

### Wiring

```elixir
defp aliases do
  [
    "deps.get": ["deps.get", "gleam.deps.get"],
    "deps.compile": ["deps.compile", "pharos.fix_app_names"],
    start: ["run -e \":pharos.main()\""],
  ]
end
```

The alias overrides Mix's built-in `deps.compile` task globally. Anywhere in Mix that triggers `deps.compile` (directly via `mix deps.compile`, or transitively via `mix compile`, `mix test`, `mix release`) runs the original task first, then our hook. By the time `validate_app/1` checks `<hex_name>.app` (after `deps.compile`), the alias file is in place.

No release-step hook is added to `releases` config. Burrito's assemble step copies `_build/<env>/lib/`'s contents wholesale; the alias has already populated the directory before assemble runs, so a release-time hook would be redundant.

### Removal criteria

This Mix.Task is removed when:

- a Gleam release ships the `gleam publish` fix that writes correct `app` fields for transitive deps, AND
- mist (or any other transitive dep this catches) publishes a new minor version using that Gleam release.

When `pharos`'s `manifest.toml` shows the dependency's `otp_app` field matching its `name` for every entry, this workaround is no longer needed. At that point, `mix.exs` drops the alias chain, the file at `lib/mix/tasks/pharos/fix_app_names.ex` is deleted, and the README pointer is removed.

The dynamic detection means the workaround is harmless even if removed prematurely — it would simply find nothing to fix. It can also stay in place indefinitely as a defensive measure if other Erlang transitives surface with the same naming pattern; the cost is one filesystem walk per `mix deps.compile`.

## Consequences

**Easier:**

- M6 unblocks immediately. `mix compile`, `mix gleam.test`, and `mix release` (up to Burrito's external `zig`/`xz` requirement) all succeed without manual intervention.
- The runtime binary is unaffected. Erlang's application controller uses application names declared inside `.app` files, not filenames, so the wrapper file is invisible to startup. Application boot proceeds via the real OTP-named application as the wrapper's `applications` list cascades into it.
- Detection is dynamic. Any future Erlang dep with a hex/app name mismatch is auto-fixed without touching this code.
- The fix is local, self-contained, and reversible. A single PR removes it cleanly when upstream catches up.

**Harder:**

- A new contributor reading `mix.exs` will see an unfamiliar `pharos.fix_app_names` task in the alias chain. Mitigated by the doc-comment in the task module pointing at this ADR.
- The workaround introduces a small ongoing maintenance obligation: monitor Gleam release notes for the publish fix, monitor mist's Hex page for republishes, and remove the workaround when both conditions are met. Captured as a memory note so future sessions know to check.
- The workaround does NOT solve the underlying ecosystem problem. Anyone else hitting this same bug from a Mix-consuming-Gleam direction will write their own version of this same Mix.Task. A documented workaround in this repo does not propagate to other projects.

**Living with:**

- The duplicate `.app` file is in `_build/`, not committed. Clean rebuilds regenerate it via the alias on every `deps.compile`. No drift risk.
- If `_build` is ever populated by a path that bypasses `deps.compile` (e.g. a CI cache restoration), the workaround does not run. The error returns. Solution: ensure CI runs `mix deps.compile` after cache restore, or add a release-step hook later if needed. YAGNI today; revisit if it bites.
- Burrito's wrapping is unaffected. `application:which_applications().` at runtime in the wrapped binary will list the OTP application by its real name (`hpack`), not the alias name (`hpack_erl`), proving the runtime is using the correct file.

## Operational gotchas (release-time)

Two practical pitfalls surfaced while wiring up the M9.5 dev-loop
build tasks (`mix release.dev`, `mix release.prod`). Both are
downstream of this ADR's workaround and need to be remembered by
anyone running release builds.

### 1. Burrito caches the extracted release by version

Burrito's launcher binary unpacks its bundled BEAM release on first
run into:

```
~/.local/share/.burrito/<app>_erts-<otp_vsn>_<app_vsn>/
```

The cache key includes the application version (`@version` in
`mix.exs`). On second run with the **same** version the launcher
finds an existing extraction and reuses it — even if a fresh
`mix release` has rewritten the on-disk wrapper binary. Result:
the new binary executes the OLD code from the cached extraction.

Two correct patterns:

- **Dev rebuilds, same version:** wipe the cache directory before
  launching. `mix release.dev` does this automatically (matches
  `pharos_*` to leave other apps' extractions alone).
- **Released rebuilds, new version:** bump `@version` in `mix.exs`
  AND `version` in `gleam.toml` before building. The cache key
  changes, no wipe needed. `mix release.prod <new_vsn>` does the
  bump in both files, commits, tags, and runs the build.

If a binary appears to ignore recent code changes after a `mix
release --overwrite`, the cache is the first thing to check.

### 2. Calling `mix` from inside a Mix.Task subprocess needs a
   clean env

When a Mix.Task (e.g. `mix release.dev`) shells out via
`System.cmd("mix", ...)`, the subprocess inherits MIX_BUILD_PATH,
MIX_TARGET, MIX_DEPS_PATH, and MIX_ENV from the parent VM. These
point at the parent's `_build/dev` tree even when the subprocess
sets `MIX_ENV=prod`. The subprocess then tries to compile under
prod but resolves application paths from dev, the
`fix_app_names` alias does not re-fire on the prod tree, and the
build fails with `** (Mix) Could not find application :hpack`.

Symptom is identical whether the cause is missing `fix_app_names`
or env leakage; the fix is different. To distinguish: run the
same command directly in a fresh shell. If it works there but
fails inside the task, the cause is env leakage.

The fix in the release tasks is to pass `env:` to `System.cmd`
with only `PATH`, `HOME`, `USER`, and `MIX_ENV=prod` — every
other Mix-related env var is dropped. The subprocess then sees
the same environment as a vanilla `MIX_ENV=prod mix do compile,
release --overwrite` invocation.

This is not specific to release builds; any Mix.Task that
shells out to a fresh `mix` should strip the parent env.

### 3. The mirror path's code-path position decides hpack's boot path

*Added 2026-10-18; see [ADR-033](033-burrito-fork-embedded-mode-in-use-lock.md).*

systools builds each app's `start.script` path from the first
code-path dir holding its `.app`, and strips a trailing
`<name>[-<vsn>]/ebin` only when the dir name matches the app. With the
mirror appended (`add_pathz`), `hpack.app` resolved under
`_build/prod/lib/hpack_erl/ebin`. Nothing could be stripped, and the boot
script got `$RELEASE_LIB/hpack_erl/ebin/hpack-0.3.0/ebin`, a path the
assembled release does not contain. Interactive mode never noticed.
Embedded boot fails with `{load_failed,[hpack_index,huffman,…]}`.

Three parts to the fix, all in `mix.exs`:

- The mirror is prepended (`add_patha`).
- It is re-applied by a release step just before `:assemble`, because by
  then Mix has re-prepended every dep's ebin. Observed: `hpack_erl/ebin` at
  index 7, `hpack/ebin` at 34.
- Mirroring runs only from a dep whose own `.app` is the generated
  wrapper. Otherwise the `hpack` symlink, which shows the wrapper's
  `hpack_erl.app` through the link, mirrors back toward `hpack_erl`.

`check_boot_script/1` fails the release if any boot path or module is
missing. When this ADR retires, delete the mirror steps but keep the
check.

## Alternatives considered

- **Option A — wait for upstream.** Rejected: M6 timeline pressure.
- **Option B — replace mist with cowboy / inets:httpd.** Rejected: ~150–300 lines of Erlang FFI to fix a build-tooling naming bug is disproportionate. Cowboy remains a fallback if mist becomes unmaintained for unrelated reasons.
- **Patch Mix itself to honor `pkg_name` in `Mix.Dep.Loader.validate_app/1`.** Considered. Mix maintainers' design stance ([elixir-lang/elixir#10284](https://github.com/elixir-lang/elixir/issues/10284)) treats this as user-error in consumer mix.exs files; the auto-detection patch would likely be rejected. Even if accepted, would ship in a future Elixir minor release — too slow for M6.
- **Symlink instead of copy.** Considered. Cross-platform issues (Windows admin requirement; Burrito tar behavior) make copy strictly safer. Disk cost is sub-1KB per affected dep.
- **Hardcoded list of `hpack_erl` instead of dynamic detection.** Considered. Marginally simpler code; loses zero-maintenance behavior when ecosystem evolves. Dynamic detection has equivalent runtime cost (filesystem walk is microseconds) and is more robust.
- **Hook on `deps.loadpaths` instead of `deps.compile`.** Considered. `deps.loadpaths` runs validation that we are trying to satisfy; hooking earlier risks ordering issues with deps that have not yet been compiled on a fresh build. `deps.compile` is the natural seam.
- **Hook as a Burrito `releases` step instead of a Mix alias.** Considered. Would only fire on `mix release`, leaving `mix compile` and `mix test` broken in dev/CI. Insufficient coverage.

## Retirement

Added 2026-06-03. The upstream root cause is fixed in **Gleam
1.17.0** via [gleam-lang/gleam#5702](https://github.com/gleam-lang/gleam/pull/5702)
(*"Fix gleam publish writing wrong OTP app name in metadata"*).
Pharos's CI/release toolchain is pinned to Gleam 1.17.0 as of this
revision, but the workaround in `lib/mix/tasks/pharos/fix_app_names.ex`
must stay in place until the **published Hex tarballs** for our
transitive deps are republished under Gleam ≥1.17.0. The bad
metadata is baked into the Hex registry entries for
`mist 6.0.3` / `glisten 9.0.1` / `gramps 6.x`; bumping the pharos
toolchain alone does not rewrite those tarballs.

Retirement steps, in order, once any of `mist` / `glisten` /
`gramps` publishes a fresh version on Gleam ≥1.17.0:

1. Bump the affected dep in `mix.exs` and `gleam.toml`; run
   `mix deps.get` and inspect `mix.lock` — the `[hex: :hpack_erl, ...]`
   entries become `[hex: :hpack, ...]` (or the dep stops carrying
   the broken metadata at all).
2. Comment out `&fix_app_names/1` in the `deps.compile` alias in
   `mix.exs`. Run `mix compile` from a fresh `_build/`. If it
   succeeds, the workaround is no longer load-bearing for this
   dep set.
3. Delete `lib/mix/tasks/pharos/fix_app_names.ex` (~50 LOC) and
   the alias entry that referenced it.
4. Keep the `LoganBresnahan/mix_gleam` fork. It isn't part of this
   workaround ([ADR-008](008-fork-mix-gleam.md) has its reasons), and
   upstream can't build pharos for production. *(Corrected 2026-12-12:
   this step said to switch back to upstream.)*
5. Update this ADR's `Status:` to
   `Superseded by gleam-lang/gleam#5702 (released in Gleam 1.17.0);
   workaround removed 20XX-XX-XX`.

Retirement is not load-bearing for any pharos release; it only
removes dead code once the ecosystem catches up. Track it on the
v0.2.0+ backlog rather than blocking on any single mist/glisten/gramps
release.
