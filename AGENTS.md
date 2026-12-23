# platform-upgrader

A CLI that audits repositories and applies deterministic migrations. `docs/fleet-foundation.md` describes the fleet, `migrations/` each migration.

## Boundaries

- `audit` never changes anything. `apply` is deterministic and gives the same result when run twice.
- Only `refresh latest-stable` uses the network. It resolves every toolchain before it writes and proposes candidates; the caller's checks decide.
- Unknown or invalid state stops a broad change. Do not guess.
- Policy belongs to `coding-agent-conventions`, evidence to `coding-tooling`, the workflow catalog to `reusable-workflows`. This repository applies them.
- Edit `src/*.ts`. The `src/*.js` files are entry points that load the compiled `dist/`.

## Checks

`bun run check`. `bun run test` builds first, because the tests run the compiled code. A new migration needs a fixture test that applies it twice, and a page in `migrations/`.
