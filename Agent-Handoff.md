# Agent Handoff (`Colorado-Startups/guild`)

Visual pickup map for autonomous sessions maintaining the live Colorado Startups Founder Community at [`https://guild.coloradostartups.org`](https://guild.coloradostartups.org).

```mermaid
flowchart LR
  NOW["Live: Read-Only Preview + /mcp (7 Tools) + 301 Redirect"] --> P0["P0 #7: Activate OAuth Secret & Subdomain Email"]
  P0 --> P2["P2 #8: Sync product.lock via bump.yml"]
```

## Prioritized Queue ([Project Board `#34`](https://github.com/orgs/Colorado-Startups/projects/34) | [Issues](https://github.com/Colorado-Startups/guild/issues))

| Priority | Issue | Status | Scope |
| --- | --- | --- | --- |
| `P0` | [`#7`](https://github.com/Colorado-Startups/guild/issues/7) Activate GitHub OAuth sign-in (`App 4106977`) & subdomain Email Routing | `In Progress` | **Owner + Ops**: exits `Read-Only Preview` (never alter apex MX) |
| `P2` | [`#8`](https://github.com/Colorado-Startups/guild/issues/8) Sync `product.lock` to latest `Colorado-Startups/guildalf` via `bump.yml` | `Todo` | **Agent Ready**: keep upstream Worker & packager pinned cleanly |

## Verification Commands

| Check | Command | Expected Output |
| --- | --- | --- |
| **PII & Secret Guard** | `node --test tools/pii-guard.test.ts && node tools/pii-guard.ts` | Pass (`0` leaks) |
| **Redirect & Worker Tests** | `node --test src/worker.test.ts` | Pass |
| **Live Health & Redirect** | `curl -sfI https://community.coloradostartups.org/ \| head -n 5` | `301` -> `https://guild.coloradostartups.org/` (`200 OK`) |
