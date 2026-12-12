# Colorado Startups Guild (`Colorado-Startups/guild`)

Public pretend-customer community deployment of [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org) (`301` redirect from `community.coloradostartups.org`).

```mermaid
flowchart LR
  UP["Colorado-Startups/guildalf<br/>(Apache-2.0 Engine)"] -->|"product.lock + bump.yml"| CFG["guild.config.yaml<br/>(Decision 131 + 6 Regions)"]
  CFG --> CF["guild.coloradostartups.org<br/>(Workers + D1 + Optional R2 + /mcp)"]
```

| Milestone | Status | Board Card / Link |
|---|---|---|
| Repo, `product.lock`, `bump.yml` & PII Guard (`S11`) | Done | [Board #34](https://github.com/orgs/Colorado-Startups/projects/34) |
| Live `guild.coloradostartups.org` + `301` Cutover (`S12`) | Planned | [Issue #3](https://github.com/Colorado-Startups/guild/issues/3) |
