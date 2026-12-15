# Colorado Startups Guild (`Colorado-Startups/guild`)

Public customer-style deployment of [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) live at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org), with permanent legacy redirect (`301` GET/HEAD, `308` POST) from `https://community.coloradostartups.org`.

```mermaid
flowchart LR
  LEG["community.coloradostartups.org"] -->|"301 / 308 (CWE-601 Guarded)"| CANON["guild.coloradostartups.org"]
  UP["Colorado-Startups/guildalf@595e9eb"] -->|"product.lock + bump.yml"| CANON
  CANON --> D1["D1 guildalf-db (0001 to 0003 + FTS5)"]
  CANON --> OAUTH["GitHub OAuth (App 4106977) + Subdomain Email Routing"]
  CANON --> MCP["Streamable HTTP /mcp (7 Tools) + RFC 9728"]
```

## Live Bindings & Milestones

| Item | Status | Notes |
| --- | --- | --- |
| **Repo Bootstrap & PII Guard (`S11`)** | `Done` (`#2` Closed) | `product.lock`, `scripts/sync-upstream.mjs`, `tools/pii-guard.ts`, `.github/workflows/{ci,bump}.yml` |
| **Live Cutover & Deploy (`S12`)** | `Done` (`#3` Closed, `PR #4`) | Live at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org) (`D1` + `R2` bound, `/health` `200 OK`) |
| **Upstream Bump (`595e9eb`)** | `Done` (`#8` Closed, `PR #13`) | Pinned `guildalf@595e9eb` (`7` annotated MCP tools, `L0-L5` tiers, `8` Trophies, Adventures) |
| **Auth Mode & Email Routing** | `Live OAuth + Email` (`#7` Closed) | GitHub OAuth App `4106977` (`Sign in with GitHub`, `/auth/github` `302`) + subdomain Email Routing (`reply@guild.coloradostartups.org` -> `guildalf`, `support_subaddress: true`, apex MX untouched) |
| **Open Issues & Board** | `0` open issues | [Board `#34`](https://github.com/orgs/Colorado-Startups/projects/34) · [Agent Handoff](Agent-Handoff) (`#2`, `#3`, `#7`, `#8` Done) |
