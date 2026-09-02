# Security Policy

CapyDB runs other people's production databases. Vulnerability reports are welcome and
taken seriously.

This policy applies to every repository in the `capydatabase` organization and to the hosted
service, unless a repository publishes its own `SECURITY.md`.

## Reporting a vulnerability

**Do not open a public issue for a security problem.**

Preferred channel — GitHub private vulnerability reporting, on any public repository in
this org:

1. Open the repository (for example [`capyrls`](https://github.com/capydatabase/capyrls))
2. **Security** → **Report a vulnerability**

If the affected component has no public repository, or you would rather not use GitHub,
email **hello@capydb.dev** with `SECURITY` in the subject line. Include enough detail to
reproduce; we will move the thread to a private advisory.

Please include, where you can:

- What you found and why it matters
- Steps to reproduce, or a proof of concept
- The affected surface (API endpoint, package and version, CLI command, dashboard page)
- Anything you observed that suggests other tenants were reachable

## What we do with a report

- We acknowledge receipt within a few business days.
- We confirm or dispute the finding and tell you which it is.
- Anything that crosses a tenant boundary, exposes credentials, or affects backup
  integrity is treated as urgent and fixed ahead of feature work.
- We publish an advisory when a fix ships for a public artifact, and we credit you unless
  you ask us not to.

## In scope

- `capydb.dev`, `docs.capydb.dev`, and the control plane API
- The published packages: `@capydb/sdk`, `@capydb/mcp`, `@capydb/drizzle`, and the
  `capydb` CLI
- Public repositories in this organization
- The data plane: connection routing, authentication, and isolation between database cells

## Out of scope

- Denial of service, volumetric or resource-exhaustion testing
- Automated scanner output with no demonstrated impact
- Missing hardening headers or TLS configuration nits with no exploit path
- Social engineering of our team, customers, or providers
- Findings that require a compromised device or a privileged position you were granted

## Testing rules

Test only against resources **you** own.

Do not attempt to read, modify, or delete another tenant's data. If a bug gives you access
to something that is not yours, stop, do not enumerate further, and tell us what you saw —
that is the finding. Do not run load or destructive tests against the hosted service; if a
proof of concept needs one, ask us first and we will arrange it.

We will not pursue legal action against research conducted in good faith under these rules.

## Secrets in a repository

If you find a live credential in any `capydatabase` repository or package, report it through
the channels above rather than opening an issue or a PR that references it. Say where it
is; do not include the value.
