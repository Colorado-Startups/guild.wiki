# Agent Handoff (`Colorado-Startups/guild`)

Visual pickup map for autonomous sessions maintaining the live Colorado Startups Founder Community at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org).

```mermaid
flowchart LR
  NOW["Live: GitHub OAuth (App 4106977) + Subdomain Email + /mcp + 301"] --> CLEAN["0 Open Issues (All S11-S12 + #7 + #8 Done)"]
```

## Status ([Project Board `#34`](https://github.com/orgs/Colorado-Startups/projects/34) | [Issues](https://github.com/Colorado-Startups/guild/issues))

| Priority | Issue | Status | Scope |
| --- | --- | --- | --- |
| `P0` | [`#7`](https://github.com/Colorado-Startups/guild/issues/7) GitHub OAuth (`App 4106977`) & subdomain Email Routing | `Closed` (`Done`) | `/auth/github` `302`, `reply@guild.coloradostartups.org` -> `guildalf`, apex MX untouched |
| `P2` | [`#8`](https://github.com/Colorado-Startups/guild/issues/8) Sync `product.lock` via `bump.yml` (`PR #13`) | `Closed` (`Done`) | Upstream `guildalf@595e9eb` live |

## Verification Commands

| Check | Command | Expected Output |
| --- | --- | --- |
| **PII & Secret Guard** | `node --test tools/pii-guard.test.ts && node tools/pii-guard.ts` | Pass (`0` leaks) |
| **Redirect & Worker Tests** | `node --test src/worker.test.ts` | Pass |
| **Live Health & Redirect** | `curl -sfI https://community.coloradostartups.org/ \| head -n 5` | `301` -> `https://guild.coloradostartups.org/` (`200 OK`) |
