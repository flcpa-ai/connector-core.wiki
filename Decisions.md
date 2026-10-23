Decisions that bind this package. Anything affecting the connectors that use it is recorded with
them, not here.


| Date | Decision | Why |
| --- | --- | --- |
| 2026-10-22 | Repo and package are both `connector-core`, published as `@flcpa-ai/connector-core` | They differed while the repo was internal; publishing was the moment to make them match |
| 2026-10-21 | Runtime dependencies: none. `node:` built-ins only | Three apps install this; a framework or ORM dependency means version negotiation between them. Enforced by `check:package` |
| 2026-10-21 | Every module self-contained; only `index.ts` has relative imports | The connectors run tests and scripts under `--experimental-strip-types`, which loads one file at a time. Already the house style |
| 2026-10-22 | **Commit `dist/`**, with CI failing if it goes stale | `prepare` alone broke silently under `ignore-scripts`: the install reported success, shipped no `dist/`, and every import failed |
| 2026-10-21 | Ship compiled `dist/` with declarations, built by `prepare` on install | Makes a git dependency work without a private npm registry. Superseded above — `prepare` stays, but it is no longer the only path |
| 2026-10-21 | Two tsconfigs: one emits, one type-checks with `.ts` extensions | `allowImportingTsExtensions` requires `noEmit`, and the shipped build must emit |
| 2026-10-21 | `from_connector`-style prose over booleans: `WriteOperation.scopes` names what a write would need | Makes the cost of enabling a write visible, and lets a reviewer check a claim rather than trust it |
| 2026-10-21 | A dataset-name collision appends the **slugged** tenant id | The originals appended a raw platform id, fine for a numeric one — a shop domain would put dots in a dataset name |
| 2026-10-21 | `staff-auth`, `registry`, `brand` and catalogue contents stay out of v0.1 | `staff-auth` would drag in `react-router`; `registry` is Prisma-coupled and genuinely differs; brand and catalogue values are per-app by design |
| 2026-10-21 | `health()` means connector health, not books health | QuickBooks has both and they are different questions. Books health stays in its repo |

## Open

| Question | Waiting on |
| --- | --- |
| Whether to delete the `v0.1.0` tag | Nothing consumes it, and leaving it is a trap: it installs cleanly under `ignore-scripts` and then fails every import. Not deleted — removing a published tag is the maintainer's call |
| ~~The four contract questions in [[The Contract]]~~ | **Settled 2026-10-22**, hub `DECISIONS.md` #21–#23, before anything implemented `ConnectorAdapter`. Two need a `v0.2.0` |
| First consumer, and in what order | Tracked with the connectors |

PR #1 merged 2026-10-21 without the four questions being settled. They did not block the merge —
nothing consumed the package — and they were settled on 2026-10-22, still before anything
implemented `ConnectorAdapter`. That timing was the whole point: the first implementation would
have answered all three by precedent, in a shipped app, rather than on their merits.
