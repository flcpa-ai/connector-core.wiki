## Installing

```bash
npm install github:flcpa-ai/connector-core#v0.1.1
```

A git dependency, so there is no private npm registry to run. Pin a tag, never a branch — see
[[Releasing]].

`dist/` is committed, so the package works whether or not npm runs `prepare`.

```ts
import { parseMoney, formatMoney } from "@flcpa-ai/connector-core/money";
import type { ConnectorAdapter, Capabilities } from "@flcpa-ai/connector-core";
```

## Writing An Adapter

The work is mostly renaming what a connector already has:

| Capability | What it wraps |
| --- | --- |
| `list()` | The tenant registry |
| `pull(options)` | The extractor |
| `health(tenantId)` | Token state and the last run's outcome |

Then declare `Capabilities` — every write operation named with the scopes it would need and
`enabled: false` — and call `assertWritesOff()` where the adapter is built, so a mistake fails at
startup rather than reaching a client's books.

Platform OAuth stays in the connector. It is specific to each platform, and in at least one case
is managed by the platform's own SDK and cannot move.

## Order Of Work

Do them one at a time. Each adoption is a chance for the contract to turn out wrong, and finding
that out in the first repo is cheaper than in all three.

## The Per-Connector Plan

Which connector adopts this when, and what each has to change, is tracked in the **hub wiki** —
it is operational detail about systems that are not public.

[Connector Hub wiki → Adopting Connector Core ↗](https://github.com/flcpa-ai/app-connector-hub/wiki/Adopting-Connector-Core)
