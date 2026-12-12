# Contributing to Pharos

Thanks for considering a contribution. Pharos is a one-maintainer
project today; clear PRs with focused scope land fastest. This
file documents the contribution flow, the DCO sign-off, and
the conventions the codebase already follows.

## Scope

We welcome:

- Bug reports + reproducible test cases
- LSP integration fixes (rust-analyzer, gopls, jdtls, pyright,
  metals, etc. — pharos pools them all, edge cases per server
  are real)
- New MCP tools that wrap a clearly-named LSP capability
- Documentation improvements
- Benchmark contributions (corpora, question kinds, scorers)
- Editor bridge implementations for non-VSCode editors when the
  protocol stabilises (see [ADR-028](doc/adr/028-universal-editor-bridge.md))

We're more careful about:

- Large architectural rewrites — please open an issue first to
  align on intent before sinking time into code
- New runtime knobs / configuration surface — every new flag is
  cognitive overhead for every operator, so the bar is high
- Tool description changes — the Phase 1 prose A/B work
  ([benchmark-findings.md `Run 7`](../.private/benchmark-findings.md))
  showed counter-intuitive results; description changes are
  load-bearing for LLM behaviour and need data to back them

## Before you start

For anything bigger than a typo fix, please open a GitHub Issue
or Discussion first. A short note describing what you want to
build saves both sides the cost of a wrong-direction PR.

## Developer Certificate of Origin

**Every commit needs a `Signed-off-by` line before it can be
merged.** Pharos is [Apache-2.0](LICENSE) licensed; Section 5 of
that license already places inbound contributions under the same
terms, so all the project asks of you is a sign-off certifying you
have the right to submit the code — no copyright assignment, no
CLA.

Sign off by adding `-s` to your commits:

```
git commit -s -m "fix(scope): ..."
```

That appends a line matching your Git author identity:

> Signed-off-by: Your Name <you@example.com>

which certifies your agreement to the [Developer Certificate of
Origin](DCO) (a short, standard statement — reproduced verbatim in
that file). A GitHub Action checks every commit in the PR; if you
forget on one, `git rebase --signoff <base>` followed by a
force-push-with-lease signs off the whole branch at once.

## Local development

Pharos is Gleam on the BEAM. You'll need:

- Erlang/OTP 28.1, Elixir 1.20.5, Gleam 1.17.0, rebar3 3.27.0 —
  the exact versions are pinned in `.tool-versions` and matched by
  CI; `asdf install` gets you all four
- Node (for the npm packaging tests; not needed for core
  development)
- Optional: one or more LSP servers locally (rust-analyzer,
  gopls, pyright, etc.) if you want to dogfood against real
  fixtures

We use [`asdf`](https://asdf-vm.com/) to pin toolchain versions.
A `.tool-versions` file at the repo root drives that.

**The build is driven by Mix, not the Gleam CLI.** `gleam build` and
`gleam test` will not produce a working build here: the project is
compiled through the `mix_gleam` archive, and `gleam.toml` is a
duplicate kept only so the Gleam compiler classifies dev dependencies
correctly — `mix.exs` is authoritative for version resolution.

```
asdf install                  # install pinned toolchains
mix archive.install github LoganBresnahan/mix_gleam tag v0.7.0   # once; see ADR-008
mix deps.get                  # fetch (aliased to also run gleam.deps.get)
mix compile --warnings-as-errors   # what CI compiles with
mix gleam.test                # 194 tests at last count
bin/pharos-dev --version      # smoke a dev binary
```

For dogfood passes (broader integration test across all 23
supported languages):

```
bin/dogfood-fixtures.sh       # clone pinned fixture repos
bin/dogfood-23lang.py --help  # see options
```

## Coding standards

- **Run `gleam fmt`** before submitting. CI does not currently check
  formatting, so this one is on you — an unformatted PR will still go
  green and still get review comments.
- **No `git push --force`** to anything but your own branches.
- **Commit message format**: Conventional Commits style —
  `feat(scope):`, `fix(scope):`, `docs(scope):`, `chore(scope):`,
  `refactor(scope):`. The existing git log shows the pattern; a
  glance at recent commits is the fastest reference.
- **Comment discipline**: write comments that explain *why*, not
  *what*. The code already states what it does; comments should
  encode the constraint, invariant, or surprising behaviour that
  isn't obvious from the names. Don't write running commentary.
- **No `--no-verify` on commit hooks** unless you've raised it
  in the PR thread and got an OK first.

## Test expectations

- `mix gleam.test` must pass — 194 tests today; new tests welcome.
- For changes that touch LSP-bound tools, dogfood the change
  against at least one language fixture before requesting review.
  Languages are positional, not a flag:
  `python3 bin/dogfood-23lang.py <lang>`.
- For changes that affect agentic behaviour (tool descriptions,
  new tools, response shapes), the maintainer will likely re-run
  the benchmark sweep before merging. Heads up: this can add
  days to review.

## PR checklist

When you open a PR, the template prompts for:

1. Linked issue / discussion number
2. Brief summary of the change (the "why", not the "what" — the
   diff carries the what)
3. Test plan
4. Confirmation that every commit is signed off (the DCO check
   gates this)

A failed DCO check is a common reason a PR stalls. Add `-s` to
your commits (or rebase with `--signoff`) and the check clears.

## Reporting bugs

A good bug report includes:

- pharos version (`pharos --version` or commit SHA if from source)
- OS + architecture
- LSP server name + version
- Minimal reproduction (a small fixture or a short command
  sequence)
- Observed vs expected behaviour
- Any log output (`PHAROS_LOG_LEVEL=debug` is useful)
