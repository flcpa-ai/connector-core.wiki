Three apps install this from git. That makes releasing simple and pinning important.

## How Consumers Get It

```bash
npm install github:flcpa-ai/connector-core#v0.1.1
```

No private npm registry. **Pin a tag, never a branch**, and use **`v0.1.1` or later** — see below
for why `v0.1.0` is not usable.

`dist/` is committed, so the package works whether or not npm runs `prepare`. `prepare` still
runs on an ordinary install and rebuilds from source.

**Verified on 2026-10-22** against the real `v0.1.1` tag, from clean directories, **both with and
without `--ignore-scripts`**: 22 exports from the root, subpaths resolve, 8 `.d.ts` files ship,
and `assertWritesOff` correctly rejects an enabled write with no decision.

### Why `dist/` Is Committed

`prepare` alone was not enough. Measured on 2026-10-22 against the real `v0.1.0` tag, which had
no committed `dist/`:

```
npm install github:flcpa-ai/connector-core#v0.1.0 --ignore-scripts
→ "added 1 package"        exit 0, looks fine
→ node_modules/@flcpa-ai/connector-core/   README.md  package.json   ... and no dist/
→ every import fails with ERR_MODULE_NOT_FOUND
```

`prepare` does not run, nothing is built, and **npm reports success**. A consumer with
`ignore-scripts=true` — common hardening, and the default in some CI — would install cleanly and
find the package unusable with no explanation.

So **`dist/` is committed** (hub `DECISIONS.md` #19). `prepare` stays, so an ordinary install
still builds fresh from source; the committed copy is the fallback when scripts are off.

### Keeping `dist/` Honest

A stale `dist/` is **worse than none** — consumers get old code with no sign anything is wrong.
Three guards:

| Guard | What it stops |
| --- | --- |
| CI rebuilds and fails if `dist/` differs | Editing `src/` and forgetting to rebuild |
| `newLine: "lf"` in `tsconfig.build.json` | TypeScript emitting the OS newline, so a Windows build would never match Linux CI |
| `dist/** -text` in `.gitattributes` | `core.autocrlf` rewriting it on checkout, making a Windows clone look permanently modified |

**So: run `npm run build` and commit `dist/` with any change to `src/`.** CI will tell you if you
forget, but it is one more thing to remember on every PR — the cost of the git-dependency
approach.

**Always pin a tag.** `#main` would mean every `npm install` in any connector silently picks up
whatever landed on `main` that morning, across three apps that may be mid-release. A tag makes an
upgrade a deliberate, reviewable commit in the consuming repo.

## Cutting A Release

1. `npm run build` and **commit `dist/`** if anything in `src/` changed. CI fails otherwise.
2. `npm run check` — the package guard, 40 tests, typecheck and build. CI runs the same four.
3. Bump `version` in `package.json`. **The tag must match it**, or npm installs a package whose
   version lies about which release it is.
4. Commit, merge to `main`.
5. Tag `main` — not the branch — and push the tag:

```bash
git tag -a vX.Y.Z -m "..." && git push origin vX.Y.Z
```

6. Install the tag into a clean directory and import it, **with and without `--ignore-scripts`**.
   That is how the `v0.1.0` problem was found, and it takes a minute.
7. Say in the PR body which connectors need a follow-up change, and open a `STATUS.md` item in the
   hub for each.

## Versioning

Three consumers, so the usual semver reading applies with one wrinkle: a change to what `list`,
`pull` or `health` *mean* is breaking even when the types still compile.

| Change | Bump | Also needed |
| --- | --- | --- |
| A new optional field, a new helper | Patch or minor | Nothing |
| A new required field, a renamed export | Major | A PR per connector, coordinated |
| A changed meaning of an existing capability | **Major** | A hub `DECISIONS.md` row **first** — this is a decision, not an implementation detail |
| Porting another shared module in | Minor | Delete the copy in each connector as it adopts |

`CLAUDE.md` in the repo says it shorter: **add, don't repurpose.** A new optional field beats a
changed meaning.

## The Guard That Protects Releases

`npm run check:package` enforces the four properties that keep this installable by all three
connectors. It is not style policing — each rule exists because breaking it breaks a consumer:

| Rule | What breaks without it |
| --- | --- |
| `src/` imports only `node:` built-ins and relative modules | A framework or ORM dependency means three apps negotiating versions |
| Only `index.ts` has relative imports | `node --experimental-strip-types` loads one file at a time; the connectors run tests and scripts that way |
| Relative imports carry `.js` extensions | The emitted ESM build cannot resolve extensionless imports |
| No runtime dependencies in `package.json` | Same as the first, from the other direction |

## The Two tsconfigs

A recurring source of confusion, so: `tsconfig.build.json` emits `dist/` and pins `rootDir` to
`src/`. `tsconfig.json` type-checks everything including tests and scripts, emits nothing, and
widens `rootDir` because tests sit outside `src/`.

Both exist because tests and scripts import source with explicit `.ts` extensions — which is what
`--experimental-strip-types` needs — and TypeScript only allows `allowImportingTsExtensions` with
`noEmit`. The shipped build must emit. Hence two files, each carrying a comment saying so.
