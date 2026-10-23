`src/contract.ts`. The three capabilities every connector implements.

**Merged** in [PR #1](https://github.com/flcpa-ai/connector-core/pull/1), 2026-10-21. Two
connectors now install the package, but **nothing implements `ConnectorAdapter` yet**, which is
what kept the questions at the bottom of this page cheap. They were **all settled on 2026-10-22**,
before the first implementation — deliberately, because after that a contract that turns out wrong
costs three PRs instead of one.

Two of the answers changed what is written below, and **`v0.2.0` is released** — the shapes on
this page are that release. `PullOptions` takes `mode` rather than `changedSince`, and `status()`
is the fourth read capability.

## The Three Capabilities

```ts
interface ConnectorAdapter {
  readonly capabilities: Capabilities;
  list(): Promise<Tenant[]>;
  pull(options: PullOptions): Promise<PullResult>;
  health(tenantId: string): Promise<HealthReport>;
}
```

Deliberately thin, because each connector already has the parts:

| Capability | What a connector wraps | Means |
| --- | --- | --- |
| `list` | Its store/company/org registry | Every tenant it knows about, **including disconnected ones** |
| `pull` | Its extractor | One sync of one tenant, returning what landed and what failed |
| `health` | Its token and run state | Whether the pipe works — *not* whether the client's books are clean |

### `health` Is Not Books Health

Worth keeping straight, because QuickBooks has both. `health()` here is token validity, last run
outcome and budget headroom. **Books health** — the accountant's cleanup checklist, run against a
chart of accounts — stays in the connector repo and is not part of this contract.

## Tenant

One connected client. `tenantId` is the platform's own key: a QuickBooks `realmId`, a Zoho Books
`organization_id`, a Shopify shop domain. The `datasetName` is fixed at first connect and never
recomputed, so a rename cannot move or split a client's data.

## `pull` Never Lies About Being Complete

`PullResult` is shaped so a caller cannot quote a row count without seeing what failed:

- `status` is `succeeded`, `failed`, or **`partial`** — rows landed but a check failed or
  pagination stopped short.
- `truncated` is true when a page limit or an API error ended the pull early.
- `checks` carries every `QualityCheckResult`, passed and failed.

`isCompleteResult()` in `src/lineage.ts` is the one-line test: a run whose `status` says
`succeeded` while a check failed is **not** a complete figure, and there is a test for exactly
that case. This is the hub ground rule — never report a partial result as complete — made
mechanical rather than remembered.

`pull` also takes `changedSince` for incremental runs. A connector whose platform expires change
tracking (QuickBooks drops it after ~30 days) must **ignore a watermark that is too old and report
`mode: "full"`**, rather than quietly syncing less than the caller asked for.

## Writes: Declared And Off

Write capabilities are declared but off. Before this package that was a convention each connector
honoured in its own way — an empty scope allowlist in one, a CI guard in another — so there was no
single place to read what a connector could do.

```ts
interface WriteOperation {
  name: string;
  label: string;
  scopes: string[];      // what it WOULD need, so the cost of enabling it is visible
  enabled: boolean;      // false in v1
  decision: string | null; // the DECISIONS.md row authorising it
}
```

Rules, enforced by `capabilityProblems()` and `assertWritesOff()`:

- A write with `enabled: true` and no `decision` is **rejected**.
- A write declaring **no scopes** is rejected — otherwise the cost of switching it on is invisible.
- A missing read capability is reported; v1 implements all three.
- Duplicate write names are reported.
- Every problem is returned at once, not thrown on the first, so one run shows all the work.

Call `assertWritesOff()` where a connector builds its adapter, so a mistake fails at startup
rather than reaching a client's books.

## What Is In The Package Besides The Contract

| Module | Provenance |
| --- | --- |
| `money.ts` | Consolidated unchanged. The copies were byte-identical |
| `crypto.ts` | Consolidated unchanged. AES-256-GCM, versioned ciphertext |
| `dataset.ts` | "company"/"org" generalised to "tenant"; both environment flags became `dev` |
| `catalog.ts` | Data-catalog types and a configurable `minimize`. Catalogue *contents* stay per-platform |
| `lineage.ts` | The run and quality-check shapes all three Prisma schemas already agree on |
| `guard.ts` | QuickBooks' `check-readonly` and Zoho's `check-scopes`, which did nearly the same thing, as one function |

### One Deliberate Change From Both Originals

A dataset-name collision appends the **slugged** tenant id, not the raw one. Both originals
appended a numeric platform id, which was safe for a numeric platform id — a shop
domain would have put dots into a BigQuery dataset name. There is a test.

## Open Questions — All Settled 2026-10-22

Settled before anything implemented `ConnectorAdapter`, which is why they were
cheap to settle. Hub `DECISIONS.md` #21–#23 carry the reasoning; two of them
change this contract and need a `v0.2.0`.

| Question | Answer | Effect here |
| --- | --- | --- |
| Does `list()` return disconnected tenants? | **Yes**, all of them, each carrying its status; the caller filters. A lapsed connection is the one needing attention, and hiding it makes silence look like success | None. The contract already says this |
| Who owns the incremental watermark? | **The connector.** A caller-supplied date that is stale or clock-skewed syncs less and still reports success — a quietly incomplete ledger. Both shipped connectors already work this way | **Breaking**: `changedSince` leaves `PullOptions`, replaced by an explicit full-reload choice. The "ignore a watermark that is too old" rule goes with it |
| Is `health()` per-tenant only? | **No** — it keeps its per-tenant form and gains a connector-level companion answering from stored state plus one probe, never a per-tenant API call. An overview over 26 orgs must not cost 26 calls against a metered quota | **Additive**: a fourth `ReadCapability` name and one new method |
| Package name differs from the repo name? | **Settled by hub DECISION #20**: published as `connector-core`, so repo and package match | None |
