<div align="center">

# CAPYDB

**A database is a service unit. Ours is the cell.**

[![SDK](https://img.shields.io/npm/v/%40capydb%2Fsdk?style=flat-square&label=%40capydb%2Fsdk&color=CB3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/@capydb/sdk)
[![MCP](https://img.shields.io/npm/v/%40capydb%2Fmcp?style=flat-square&label=%40capydb%2Fmcp&color=CB3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/@capydb/mcp)
[![Drizzle](https://img.shields.io/npm/v/%40capydb%2Fdrizzle?style=flat-square&label=%40capydb%2Fdrizzle&color=CB3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/@capydb/drizzle)
[![Postgres](https://img.shields.io/badge/postgres-16%20%C2%B7%2017%20%C2%B7%2018-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://docs.capydb.dev)

[![Website](https://img.shields.io/badge/Website-capydb.dev-f97316?style=for-the-badge)](https://capydb.dev)
[![Docs](https://img.shields.io/badge/Docs-docs.capydb.dev-0EA5E9?style=for-the-badge)](https://docs.capydb.dev)
[![Control plane](https://img.shields.io/badge/control%20plane-go-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://docs.capydb.dev)
[![capyrls](https://img.shields.io/badge/oss-capyrls-0F172A?style=for-the-badge&logo=github)](https://github.com/capy-base/capyrls)

</div>

---

## Overview

**CapyDB** is managed Postgres built around one primitive: the **database cell** — a small,
isolated Postgres runtime dedicated to a single project.

A cell has its own storage, WAL, credentials, socket boundary, extensions, and CPU/RAM
limits. Not a schema. Not a role. Not a slice of someone else's Postgres. Cells run on
**nodes**, and the nodes form **the grid** — you pick a region, we place the cell.

**Why teams use it:**
- A real, isolated database per project — and per pull request
- Standard Postgres URLs, so every driver and ORM already works
- No BaaS framework, no serverless rewrite, no infrastructure to operate

## Key capabilities

<table>
<tr>
<td width="50%">

### Every PR gets its own cell
- Preview databases with a TTL, not a shared schema
- Created in seconds, whatever the data size
- Drop it when merged

### Sleeps idle. Wakes on connect.
- Cells scale to zero when nothing is talking to them
- The first connection is the wake — no proxy juggling
- Online before `npm install` finishes

</td>
<td width="50%">

### You *will* drop a table eventually
- Restore any second of the last 30 days
- Named restore points before risky migrations
- Backups verified, not merely scheduled

### If it speaks Postgres, it works
- Direct and pooled connection strings
- Extensions you control, majors you choose
- Connection strings, not SDKs

</td>
</tr>
</table>

## Tech stack

<div align="center">

| Technology | Role |
|---|---|
| ![Go](https://img.shields.io/badge/Go-Control%20plane%20%2B%20CLI-00ADD8?style=for-the-badge&logo=go&logoColor=white) | API, job worker, routing proxy, CLI |
| ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-The%20cell-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) | 16, 17, and 18 — plain, unforked Postgres |
| ![Next.js](https://img.shields.io/badge/Next.js-Dashboard%20%2B%20Docs-000000?style=for-the-badge&logo=nextdotjs) | capydb.dev and docs.capydb.dev |
| ![TypeScript](https://img.shields.io/badge/TypeScript-SDK%20surfaces-3178C6?style=for-the-badge&logo=typescript&logoColor=white) | SDK, MCP server, Drizzle helpers |

</div>

## Quick flow

<table>
<tr>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:sparkles.svg?color=%23f97316" width="44" /><br/>
<strong>1. Spawn</strong><br/>
Your cell, in your region
</td>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:plug-zap.svg?color=%23f97316" width="44" /><br/>
<strong>2. Connect</strong><br/>
A normal Postgres URL
</td>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:git-pull-request.svg?color=%23f97316" width="44" /><br/>
<strong>3. Preview</strong><br/>
A fresh cell per PR
</td>
<td align="center" width="25%">
<img src="https://api.iconify.design/lucide:history.svg?color=%23f97316" width="44" /><br/>
<strong>4. Restore</strong><br/>
Any second, last 30 days
</td>
</tr>
</table>

## Install a surface

```bash
npm i @capydb/sdk        # TypeScript SDK for the control plane
npm i @capydb/drizzle     # Drizzle helpers, pooler-safe by default
npx -y @capydb/mcp        # MCP server - hand your projects to an agent
```

## Ecosystem map

Most of this org is private while CapyDB is in build-out. 🔒 marks a repository that is
private today; anything shipping a public artifact links to it.

### Product

| Repository | Purpose | Public artifact |
|---|---|---|
| 🔒 `backend` | Control plane: HTTP API, job worker, TLS routing proxy, per-node wake agent | — |
| 🔒 `frontend` | Marketing site and customer dashboard | [capydb.dev](https://capydb.dev) |
| 🔒 `docs-site` | Docs, blog, and generated API reference | [docs.capydb.dev](https://docs.capydb.dev) |
| 🔒 `infrastructure` | Ansible for the nodes that run the grid | — |

### Developer tooling

| Repository | Purpose | Public artifact |
|---|---|---|
| 🔒 `cli` | `capydb` — link projects, pull env, previews, imports, logs, studio, typegen, schema diff | — |
| 🔒 `sdk-ts` | Official TypeScript SDK, generated from the OpenAPI spec | [`@capydb/sdk`](https://www.npmjs.com/package/@capydb/sdk) |
| 🔒 `mcp-server` | Official MCP server for AI agents | [`@capydb/mcp`](https://www.npmjs.com/package/@capydb/mcp) |
| 🔒 `drizzle-capydb` | Drizzle ORM factories with pooler-safe defaults | [`@capydb/drizzle`](https://www.npmjs.com/package/@capydb/drizzle) |
| [`capydbclient`](https://github.com/capy-base/capydbclient) | Shared Go API client behind the CLI and the Terraform provider | Go module |

### Integrations

| Repository | Purpose | Public artifact |
|---|---|---|
| 🔒 `terraform-provider-capydb` | Terraform / OpenTofu provider for projects, previews, and API keys | not yet published |
| 🔒 `github-action` | Composite action: a preview database per pull request | not yet published |
| 🔒 `vercel-marketplace` | Vercel Native Integration | — |

### Open source

| Repository | Purpose |
|---|---|
| [`capyrls`](https://github.com/capy-base/capyrls) | Convert Supabase row-level-security policies to portable, vanilla PostgreSQL — RDS, self-hosted, anywhere. MIT. |
| 🔒 `capybench` | Provider-neutral benchmark harness for managed Postgres: throughput, noisy neighbors, cold start, branch speed, restore RTO. MIT, opening up soon. |

## Where to start

| If you want to... | Start here |
|---|---|
| Create your first cell | [capydb.dev](https://capydb.dev) |
| Read the guides and API reference | [docs.capydb.dev](https://docs.capydb.dev) |
| Hand your databases to an agent | [`@capydb/mcp`](https://www.npmjs.com/package/@capydb/mcp) |
| Get off Supabase RLS | [`capyrls`](https://github.com/capy-base/capyrls) |
| Report a vulnerability | [`SECURITY.md`](https://github.com/capy-base/.github/blob/main/SECURITY.md) |

## Contributing

The platform is closed source; the tools that stand on their own are not.

<div align="center">

[![Contributors](https://img.shields.io/github/contributors/capy-base/capyrls.svg?style=flat-square&logo=github)](https://github.com/capy-base/capyrls/graphs/contributors)
[![Issues](https://img.shields.io/github/issues/capy-base/capyrls.svg?style=flat-square&logo=github)](https://github.com/capy-base/capyrls/issues)
[![Pull Requests](https://img.shields.io/github/issues-pr/capy-base/capyrls.svg?style=flat-square&logo=github)](https://github.com/capy-base/capyrls/pulls)
[![License](https://img.shields.io/github/license/capy-base/capyrls.svg?style=flat-square)](https://github.com/capy-base/capyrls/blob/main/LICENSE)

</div>

- Contribution guide: [`CONTRIBUTING.md`](https://github.com/capy-base/.github/blob/main/CONTRIBUTING.md)
- Security policy: [`SECURITY.md`](https://github.com/capy-base/.github/blob/main/SECURITY.md)
- Code of conduct: [`CODE_OF_CONDUCT.md`](https://github.com/capy-base/.github/blob/main/CODE_OF_CONDUCT.md)

For the closed repositories, the useful contribution is a good issue: a reproduction, a
connection-level trace, the exact version. Those get fixed.

---

<div align="center">

**Postgres, reduced to its strongest shape.**

[![Website](https://img.shields.io/badge/Website-capydb.dev-f97316?style=for-the-badge)](https://capydb.dev)
[![Docs](https://img.shields.io/badge/Docs-fumadocs-0EA5E9?style=for-the-badge)](https://docs.capydb.dev)

<sub>Cells on nodes. Nodes form the grid. 🟧</sub>

</div>
