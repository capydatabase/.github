# Contributing

Thanks for looking. This is the org-wide baseline for `capydatabase`; a repository that
publishes its own `CONTRIBUTING.md` overrides this one.

## What takes outside contributions

CapyDB itself — the control plane, dashboard, and the nodes that run the grid — is closed
source. The parts we intend to be genuinely useful on their own are not:

| Repository | What lands well |
|---|---|
| [`capyrls`](https://github.com/capydatabase/capyrls) | Supabase RLS constructs we don't convert yet, faithfulness fixes, test cases from real policy sets |
| [`capydbclient`](https://github.com/capydatabase/capydbclient) | Bug fixes; the API surface itself is generated from the control plane spec |
| `capybench` | Provider adapters and reproducible published results (see its own `CONTRIBUTING.md`) |

For the closed repositories, the useful contribution is a good issue: a reproduction, a
connection-level trace, the exact CLI or SDK version. Those get fixed.

Bugs in a published package — `@capydb/sdk`, `@capydb/mcp`, `@capydb/drizzle`, or the
`capydb` CLI — are worth reporting even though the source is private. File them against
the public repository closest to the problem, or email hello@capydb.dev.

## Before you open a pull request

Open an issue first for anything larger than a bug fix. A PR that changes a converter's
output, an adapter contract, or a public API shape needs its design agreed before the code
is worth writing.

Small, obvious fixes — a bad regex, a broken doc link, an off-by-one — just send.

## Ground rules

- **One change per PR.** Every changed line should trace back to the stated purpose.
- **Tests come with the change.** For a bug fix, write the failing test first.
- **No version churn.** Don't bump dependencies as a side effect of an unrelated fix, and
  never downgrade a language, tool, or library to make something pass.
- **Match the surrounding code.** Its style wins over your preference, including comment
  density and naming.
- **No compatibility shims.** Refactor in place; no `*_v2`, `*_new`, or `*_enhanced`
  variants of an existing file.

## Toolchain

Versions are pinned with [mise](https://mise.jdx.dev/) per repository; `mise install`
gets you the right ones. Broad strokes:

| Stack | Tooling |
|---|---|
| Go | `go test ./...`, `golangci-lint run` |
| TypeScript | pnpm, `tsgo` for typecheck, **oxlint / oxfmt** — not ESLint or Prettier |
| Python | uv, ruff, pytest |

Run the repository's own `make check` / `pnpm lint && pnpm typecheck` / `uv run ruff check`
before pushing. CI runs the same commands and is not a substitute for running them.

## Commits

Conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`.

Describe the change *and* its effect — `fix: reject empty search_path in pooler startup
params (was 08P01 on connect)` beats `fix: pooler bug`.

Update `CHANGELOG.md` for anything a user would notice. Skip it for internal refactors.

## Language in user-facing strings

If your change touches text a customer can read — UI copy, CLI output, docs, error
messages — the vocabulary is fixed:

- A database is a **cell**. It is the only branded term we use.
- A machine is a **node**. All the nodes together are **the grid**.
- A **region** is geography. It is the only placement concept a customer picks.
- **"Cluster" is banned.** So is exposing our infrastructure: no provider names, no
  filesystem or backup tooling, no host paths, no raw stderr.
- Scale-to-zero states read as **Paused** and **Resuming**.

Internal identifiers keep their own names; this rule is about what a customer sees.

## Security

Do not open an issue or a PR for a vulnerability. Follow [SECURITY.md](SECURITY.md).

## Licensing

Contributions to a public repository are accepted under that repository's license (MIT
unless stated otherwise). By opening a PR you confirm you wrote the change, or that you
have the right to contribute it.
