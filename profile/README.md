<div align="center">

# CAPYDB

**A database is a service unit. Ours is the cell.**

[![Website](https://img.shields.io/badge/Website-capydb.dev-f97316?style=for-the-badge)](https://capydb.dev)
[![Docs](https://img.shields.io/badge/Docs-docs.capydb.dev-0EA5E9?style=for-the-badge)](https://docs.capydb.dev)
[![Postgres](https://img.shields.io/badge/Postgres-16%20%C2%B7%2017%20%C2%B7%2018-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://docs.capydb.dev)

[![SDK](https://img.shields.io/npm/v/%40capydb%2Fsdk?style=flat-square&label=%40capydb%2Fsdk&color=CB3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/@capydb/sdk)
[![MCP](https://img.shields.io/npm/v/%40capydb%2Fmcp?style=flat-square&label=%40capydb%2Fmcp&color=CB3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/@capydb/mcp)
[![Drizzle](https://img.shields.io/npm/v/%40capydb%2Fdrizzle?style=flat-square&label=%40capydb%2Fdrizzle&color=CB3837&logo=npm&logoColor=white)](https://www.npmjs.com/package/@capydb/drizzle)

</div>

---

## The cell

**CapyDB** is managed Postgres built around one primitive: the **database cell** — a small,
isolated Postgres runtime dedicated to a single project.

A cell has its own storage, WAL, credentials, socket boundary, extensions, and CPU/RAM
limits. Not a schema. Not a role. Not a slice of someone else's Postgres. Cells run on
**nodes**, and the nodes form **the grid** — you pick a region, we place the cell.

No BaaS framework. No exotic database model. No infrastructure to operate. Just standard
Postgres, packaged as a managed service unit — **if it speaks Postgres, it works.**

## What that buys you

<table>
<tr>
<td width="50%">

### Every PR gets its own cell
- Preview databases with a TTL, not a shared schema
- Created in seconds, whatever the data size
- Drop it when merged

### Sleeps idle. Wakes on connect.
- Cells scale to zero when nothing is talking to them
- The first connection is the wake
- Online before `npm install` finishes

</td>
<td width="50%">

### You *will* drop a table eventually
- Restore any second of the last 30 days
- Named restore points before risky migrations
- Backups verified, not merely scheduled

### Connection strings, not SDKs
- Direct and pooled URLs your driver already speaks
- Extensions you control, majors you choose
- Zero ceremony

</td>
</tr>
</table>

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

## Get started

```bash
npm i @capydb/sdk        # manage projects, previews, backups
npm i @capydb/drizzle    # Drizzle helpers, pooler-safe by default
npx -y @capydb/mcp       # hand your databases to an agent
```

Create a cell at **[capydb.dev](https://capydb.dev)** · guides and API reference at
**[docs.capydb.dev](https://docs.capydb.dev)**

## Open source

The platform is closed source. The tools that stand on their own are not.

| | |
|---|---|
| [**`capyrls`**](https://github.com/capydatabase/capyrls) | Convert Supabase row-level-security policies to portable, vanilla PostgreSQL — RDS, self-hosted, anywhere. MIT. |
| [**`capydbclient`**](https://github.com/capydatabase/capydbclient) | Go API client for the CapyDB control plane. |
| **`capybench`** | Provider-neutral benchmark harness for managed Postgres: throughput, noisy neighbors, cold start, restore RTO. MIT, opening up soon. |

<div align="center">

[![Contributors](https://img.shields.io/github/contributors/capydatabase/capyrls.svg?style=flat-square&logo=github)](https://github.com/capydatabase/capyrls/graphs/contributors)
[![Issues](https://img.shields.io/github/issues/capydatabase/capyrls.svg?style=flat-square&logo=github)](https://github.com/capydatabase/capyrls/issues)
[![License](https://img.shields.io/github/license/capydatabase/capyrls.svg?style=flat-square)](https://github.com/capydatabase/capyrls/blob/main/LICENSE)

</div>

Found a bug in a published package, or something that looks like a security problem?
[`CONTRIBUTING.md`](https://github.com/capydatabase/.github/blob/main/CONTRIBUTING.md) ·
[`SECURITY.md`](https://github.com/capydatabase/.github/blob/main/SECURITY.md)

---

<div align="center">

**Postgres, reduced to its strongest shape.**

<sub>Cells on nodes. Nodes form the grid. 🟧</sub>

</div>
