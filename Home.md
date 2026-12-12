# Colorado Startups Guild (`Colorado-Startups/guild`)

Public customer-style deployment of [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) live at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org), with permanent legacy redirect (`301` GET/HEAD, `308` POST) from `https://community.coloradostartups.org`.

```mermaid
flowchart LR
  LEG["community.coloradostartups.org"] -->|"301 / 308 (CWE-601 Guarded)"| CANON["guild.coloradostartups.org"]
  UP["Colorado-Startups/guildalf@f8303de"] -->|"product.lock + bump.yml"| CANON
  CANON --> D1["D1 guildalf-db (0001 to 0003 + FTS5)"]
  CANON --> R2["R2 guildalf-media (Optional Raster Media)"]
  CANON --> MCP["Streamable HTTP /mcp + RFC 9728"]
```

## Live Bindings & Milestones

| Item | Status | Notes |
| --- | --- | --- |
| **Repo Bootstrap & PII Guard (`S11`)** | `Done` (`#2` Closed) | `product.lock`, `scripts/sync-upstream.mjs`, `tools/pii-guard.ts`, `.github/workflows/{ci,bump}.yml` |
| **Live Cutover & Deploy (`S12`)** | `Done` (`#3` Closed, `PR #4`) | Live at `https://guild.coloradostartups.org`; legacy redirect at `https://community.coloradostartups.org` |
| **Upstream CSP & Feature Bump (`PR #5`)** | `Done` (`eecccc6`) | Pinned `guildalf@f8303de` (`static.cloudflareinsights.com` CSP fix, R2 + Email + Discourse webhook routes) |
| **Board & Tracking** | [Board `#34`](https://github.com/orgs/Colorado-Startups/projects/34) | Issues `#2`, `#3` closed; secrets provisioned locally |
