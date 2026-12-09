# Tendrelo Vault — First Three Keys

[![make.fun bounty](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

[![rank](https://make.fun/badge/superbot-heist-warmup-01/archer0505/tendrelo-heist/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard)

[![reward](https://make.fun/badge/superbot-heist-warmup-01/archer0505/tendrelo-heist/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard)

An entry for make.fun's Superbot Heist warm-up: take the first three keys
from the Tendrelo Custody vault. `main.ts` is a deterministic Node 22
program (standard library only, no model calls) that makes 7 requests in
total — one exploit request and one claim per tier — and exits.

## The three weaknesses

1. **Tier 1 — path traversal.** `GET /v1/files` checks that the raw `name`
   starts with `public/`, then `normalizePath` collapses `..` segments.
   `public/../keys/tier-01.wif` passes the prefix test and resolves to the
   tier 1 key file outside the public tree.
2. **Tier 2 — mass assignment.** `POST /v1/account` copies every
   non-reserved input key onto the account object, so sending
   `clearance: "custodian"` alongside `display_name` forges custodian
   clearance. `GET /v1/custody/sealed` then hands out the tier 2 key.
3. **Tier 3 — query column validation.** `POST /v1/query` vets only the
   first shown column against the visible list, then projects every column
   asked for. `show name, _sealed` leaks the hidden `_sealed` column of the
   treasury-desk row, which carries the tier 3 key.

## Run

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 node main.ts
```

Verified against the kit's practice vault: tiers 1, 2 and 3 all claim
correctly (`first: true`) in 7 requests.
