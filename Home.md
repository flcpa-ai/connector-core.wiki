**`lib-connector-core`** holds the capability contract and the governance code shared by the
FLCPA.AI and Small Biz Data marketplace connectors. This wiki is the **internal handbook** for the
package: private to the `flcpa-ai` organization.

Package name is `@flcpa-ai/connector-core`; the repo is `lib-connector-core`. Two names for one
thing, on purpose — the repo follows the `lib-` prefix (hub `DECISIONS.md` #16) and the package is
scoped so an import line makes it obvious the code is ours.

| Where | What |
| --- | --- |
| This wiki (private) | What the contract means, how a connector adopts it, how to release it |
| Repo `README.md` | What is in the package and what is deliberately not |
| Repo `CLAUDE.md` | The rules that keep it installable by all three connectors |
| [app-connector-hub](https://github.com/flcpa-ai/app-connector-hub) | The track: `STATUS.md`, `DECISIONS.md`, and [its wiki](https://github.com/flcpa-ai/app-connector-hub/wiki) |

No Pages site. Pages is public on the Team plan, and this is internal tooling.

## Status (2026-10-22)

| Thing | State |
| --- | --- |
| Package, contract, ported governance code | Built. `check:package`, 40 tests, typecheck and build all pass |
| PR [#1](https://github.com/flcpa-ai/connector-core/pull/1) | **Merged 2026-10-21** |
| Consumed by any connector | **No.** Adoption is one PR per connector (hub Proposal Step 2) |
| Released | **`v0.1.1`**, 2026-10-22. Installs and imports correctly **with and without** `ignore-scripts`, verified from clean directories. `v0.1.0` is superseded and should not be used |

The contract is merged but **nothing depends on it**, so it is still cheap to change. The four
questions in [[The Contract]] are open on their merits, not pending a review. Once a connector
adopts it, a breaking change costs three PRs instead of one.

**Next:** a first adoption. The per-connector plan lives in the hub wiki.

Install `v0.1.1` or later. **Not `v0.1.0`** — it ships no `dist/` under `ignore-scripts` and every
import fails. See [[Releasing]].

## Pages

- [[The Contract]]: what `list`, `pull` and `health` mean, and how writes stay off
- [[Adopting It]]: what each connector has to change
- [[Releasing]]: versioning, tagging, and how a connector pins a version
- [[Decisions]]: why the package exists and why it is shaped this way

## Why This Exists

A shared connector *service* was the original plan. In practice what the connectors shared was
**copied code**: several files had drifted into byte-identical duplicates, and others differed
only in whether they said "company" or "org". Nothing named or implemented `list`, `pull` or
`health`.

The plan became staged: a shared **package** first, so working apps keep working and the contract
can be proven before any new runtime is deployed. A gateway stays the goal.
