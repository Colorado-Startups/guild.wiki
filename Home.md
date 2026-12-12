# Colorado Startups Guild (`Colorado-Startups/guild`)

Public customer-style deployment of [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) live at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org), with permanent legacy redirect (`301` GET/HEAD, `308` POST) from `https://community.coloradostartups.org`.

```mermaid
flowchart LR
  LEG["community.coloradostartups.org"] -->|"301 / 308 (CWE-601 Guarded)"| CANON["guild.coloradostartups.org"]
  UP["Colorado-Startups/guildalf@3684ee3"] -->|"product.lock + bump.yml"| CANON
  CANON --> D1["D1 guildalf-db (0001 to 0003 + FTS5)"]
  CANON --> R2["R2 guildalf-media (Raster Media)"]
  CANON --> MCP["Streamable HTTP /mcp (7 Tools) + RFC 9728"]
```

## Live Bindings & Milestones

| Item | Status | Notes |
| --- | --- | --- |
| **Repo Bootstrap & PII Guard (`S11`)** | `Done` (`#2` Closed) | `product.lock`, `scripts/sync-upstream.mjs`, `tools/pii-guard.ts`, `.github/workflows/{ci,bump}.yml` |
| **Live Cutover & Deploy (`S12`)** | `Done` (`#3` Closed, `PR #4`) | Live at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org) (`D1` + `R2` bound, `/health` `200 OK`) |
| **Upstream Bump (`3684ee3`)** | `Done` | Pinned `guildalf@3684ee356228c6c764ab57ccbf12bd5094e65187` (`7` annotated MCP tools, `L0-L5` tiers, `8` Trophies, Adventures) |
| **Auth Mode** | `Read-Only Preview` | Public reads & `/mcp` live; sign-in activates once `GITHUB_CLIENT_ID` & secret are provisioned out-of-band |
| **Open Issues** | [`#7`](https://github.com/Colorado-Startups/guild/issues/7) (`P0` OAuth + subdomain Email) · [`#8`](https://github.com/Colorado-Startups/guild/issues/8) (`P2` `product.lock` sync) |
| **Board & Handoff** | [Board `#34`](https://github.com/orgs/Colorado-Startups/projects/34) · [Agent Handoff](Agent-Handoff) (`#2`, `#3` Done) |
