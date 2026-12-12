# Colorado Startups Guild Architecture

| Layer | Configuration |
| --- | --- |
| **Canonical Domain** | `https://guild.coloradostartups.org` (`community.coloradostartups.org` redirects via `src/redirect.ts` with `CWE-601` scheme/backslash/protocol-relative guard) |
| **Engine Pin** | `product.lock` -> `Colorado-Startups/guildalf@f8303deaa68f6eb18acd4f91838b6feaf92964b3` via `scripts/sync-upstream.mjs` |
| **Tiers** | Decision 131 `L0` Trailhead to `L5` 14er (`private_metric_usd` server-only, never returned publicly) |
| **Colorado Regions** | `Photon Mountain`, `Space Peak`, `Fusion Canyon`, `Genome Basin`, `Aero Plateau`, `Therma Mesa` |
| **Karma & Recognition** | `30d`/`90d` Sparks + permanent `Renown` + `8` Trophies + `Streak Forger` (`1 Grace Shield / 30d`) + `1.5x` Stage-Down Mentor boost |
| **Database & Storage** | D1 `guildalf-db` (`2aec799f-9baa-42ad-9015-995afd9c7de7`, migrations `0001` to `0003`) + R2 `guildalf-media` |
| **Email Routing** | Subdomain `guild.coloradostartups.org` (`INBOUND_EMAIL_DOMAIN`); apex `coloradostartups.org` Google Workspace MX untouched |
| **Worker Secrets** | Provisioned out-of-band (`SESSION_SECRET`, `GITHUB_WEBHOOK_SECRET`, `EVENTS_WEBHOOK_SECRET`, `DISCOURSE_WEBHOOK_SECRET`) |
