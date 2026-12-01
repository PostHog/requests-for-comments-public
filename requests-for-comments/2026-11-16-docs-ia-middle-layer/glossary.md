# Glossary and code reference

Quick reference for humans and agents reading the [Derived knowledge RFC](2026-11-16-docs-ia-middle-layer.md) and its addendums.

> [!NOTE]
> **PoC reference.** Product codes, surfaces, and file names reflect the current proof of concept (`docs-coverage.hosthog.dev` and `PostHog/context-mill` `#571` to `#575`). Code paths still use `docs-ia` until `#575` merges.

## Core concepts

| Term | Meaning |
| --- | --- |
| **Derived knowledge** | The coded middle layer extracted from production code (facts, prerequisites, procedures, use cases, and editorial decisions). Derived from code, never the source of truth itself. Formerly called "Docs IA". |
| **Knowledge code** | A permanent, surface-scoped address minted once in an append-only register (example: `SV-API-F-0691`). Never reused after renames or deletions. |
| **Docs mapping** | Connecting slices of live `posthog.com` MDX pages to code-pinned facts so we can check accuracy without forcing docs to mirror code. |
| **Docs Coverage** | The live leaderboard and inspector site ([docs-coverage.hosthog.dev](https://docs-coverage.hosthog.dev/#leaderboard)) built from derived knowledge and docs mappings. |
| **Bookkeeping** | The closed loop: map code to derived knowledge, check live docs, classify gaps as crawler/scope misses or real docs gaps, fix, and re-score. |
| **Platform seam** | A pinned cross-team boundary (`flags`, `cdp`, `capture`, `ingestion`, `hypercache`, `mcp`, `alerts`, etc.) linked by artifact key so crawlers don't walk the whole monorepo. |
| **Compiled skill** | A standalone, surface-sliced Markdown guide compiled straight from `P -> PR -> F` without human-docs framing. Built for agents, not humans. |
| **Enclosing gate** | A runtime condition wrapping a code fact (feature flag, `is_cloud()`, org AI approval, required API scope, SDK version floor, or `package.json` export subpath). |
| **Pointing and calling** | Forcing small LLM passes to read pinned slices and verify quotes/IDs through deterministic tools rather than guessing from memory. |

## Knowledge code anatomy

```text
<PRODUCT>-<SURFACE>-<KIND>-<ID>
   SV    -   API   -   F  - 0691
```

- **Padding:** The prototype used 4 digits on `F`/`C` and 2 digits on `P`/`PR`/`D`. New IDs widen to 6 digits (`F`/`C`) and 4 digits (`P`/`PR`/`D`) without breaking existing links.
- **Immutability:** Once minted in `<product>.codes.json`, an ID never moves to another behavior. Renames leave forward pointers, and deletions leave tombstones.

## Product codes (`<PRODUCT>`)

| Code | Product | Status in PoC |
| --- | --- | --- |
| `AIO` | AI Observability | Indexed |
| `BK` | Business Knowledge | Indexed |
| `EP` | Endpoints | Indexed |
| `LOG` | Logs | Indexed |
| `MCPA` | MCP Analytics | Indexed |
| `RV` | Replay Vision | Indexed |
| `SUP` | Support | Indexed |
| `SV` | Surveys | Indexed (baseline) |
| `TR` | Distributed Tracing | Indexed |
| `WF` | Workflows | Indexed |
| `PA` | Product Analytics | Planned (`registries.yml`) |
| `FF` | Feature Flags | Planned (`registries.yml`) |
| `SR` | Session Replay | Planned (`registries.yml`) |

## Surface codes (`<SURFACE>`)

Where a user or caller interacts with the product.

| Code | Surface |
| --- | --- |
| `UI` | PostHog web app |
| `API` | REST / HTTP API |
| `MCP` | Model Context Protocol tools |
| `SQL` | HogQL / SQL schema |
| `WEB` | Browser JS SDK (`posthog-js`) |
| `TS` | TypeScript / Node SDK (`posthog-js`, `posthog-node`, `@posthog/ai`) |
| `PY` | Python SDK (`posthog-python`) |
| `GO` | Go SDK (`posthog-go`) |
| `RS` | Rust SDK (`posthog-rs`) |
| `RB` | Ruby SDK (`posthog-ruby`) |
| `PHP` | PHP SDK (`posthog-php`) |
| `CS` | .NET / C# SDK (`posthog-dotnet`) |
| `JAVA` | Java SDK (`posthog-java`) |
| `RN` | React Native SDK (`posthog-js` `packages/react-native`) |
| `IOS` | iOS SDK (`posthog-ios`) |
| `AND` | Android SDK (`posthog-android`) |
| `FLT` | Flutter SDK (`posthog-flutter`) |
| `ALL` | Cross-surface rules, claims, or editorial decisions |

## Leaf kinds (`<KIND>`)

| Code | Kind | What it stores | Example |
| --- | --- | --- | --- |
| `P` | Prerequisite | Required setup before a procedure works (auth scopes, SDK init, feature enablement). | `SV-API-P-01` |
| `F` | Atomic fact | One verifiable behavior pinned to `{repo, commit, path, symbol, function md5}` plus a verbatim code quote. | `SV-API-F-0691` |
| `PR` | Procedure | Ordered, step-by-step instructions on a single surface, with each step citing the `F` facts behind it. | `SV-UI-PR-07` |
| `C` | Docs claim | A checkable statement sliced from a live `posthog.com` page and bound to one or more `F` facts. | `TR-ALL-C-000171` |
| `D` | Editorial decision | A deliberate docs choice (grouping SDKs, omitting internal plumbing, steering users toward a preferred flow) so agents don't undo it. | `SV-ALL-D-01` |

## Grouping codes and tags

Grouping codes stay cross-surface at the product level rather than duplicating chapters per SDK.

| Pattern | Layer | Role | Example |
| --- | --- | --- | --- |
| `<PRODUCT>-0..N` | Chapter | Top-level feature area across all surfaces. | `SV-0`, `LOG-1` |
| `<PRODUCT>-x.y` | Capability section | Specific feature group holding facts and 1-surface `PR` procedures. | `SV-2.1`, `MCPA-0.1` |
| `UC-1..K` | Use case | End-to-end user goal chaining capability sections into a runnable skill. | `UC-4` |
| `#<tag>` | Concept tag | Orthogonal cross-product concept intersected with a surface (Phase 2). | `#identify`, `#capture`, `#flags`, `#groups` |

## Docs claim states

Every piece sliced from a `posthog.com` MDX file gets one state:

| State | Counted in Docs accuracy? | Meaning |
| --- | --- | --- |
| `fresh` | Yes (numerator & denominator) | Verified accurate against pinned production code facts. |
| `stale` | Yes (denominator) | Partially outdated or incomplete compared to current code. |
| `contradicted` | Yes (denominator) | Directly conflicts with pinned code, confirmed by a second-pass judge reading the full symbol slice. |
| `unbound` | Yes (denominator) | Checkable claim with no matching code fact found yet (either a real docs drift/removed UI or a crawler/scope miss). |
| `unverified` | No (shown separately) | Cannot be checked from `HEAD` code alone (screenshots, third-party vendor guides, historical SDK minimum versions). |
| `unverified_human` | No | Line edited directly by a human in `posthog.com` since the last verification pass. |
| `structural` | No | Headings, intro framing, transitions, and navigation chrome (manual-only, never nagged). |
| `prose-backed` | No | Supported only by quarantined spec prose rather than production code. Never reported as `fresh`. |

## Pinning and lifecycle terms

| Term | Meaning |
| --- | --- |
| `repo commit` | Outer refresh gate. If a repo's `HEAD` hasn't moved since the last pin, nothing re-hashes. |
| `function md5` | Inner refresh gate (0 LLM calls). Re-hashes each pinned function body, so unchanged functions bump their commit SHA and stay `fresh` without waking an agent. |
| **Forward pointer** | Recorded on a retired code when a symbol or feature is renamed, pointing to the replacement code. |
| **Tombstone** | Recorded on a retired code when a feature is deleted, keeping its commit history so later agents can trace why a doc line disappeared. |
| **Frozen register** | Read-only state for a sunset product, where codes stay resolvable for audit trails. |

## Leaderboard metrics (`docs-coverage.hosthog.dev`)

| Metric | Formula | Example |
| --- | --- | --- |
| **Docs accuracy** | `fresh / (fresh + stale + contradicted + unbound)` | `90% · 13 contra` (`structural` and `unverified` excluded) |
| **Public surfaces** | `covered entry points / total entry points` across API endpoints, MCP tools, public SDK methods, and top-level UI scenes/settings | `API 31/67 · MCP 21/24 · UI 6/11 · SDK 37/79` |
| **Unit coverage** | `covered AST code units / total indexed units` (functions, classes, ViewSets, components, YAML tools backed by a doc claim, same-file sibling, or 1-hop port/import link) | `75%` (`28,892 / 38,770`) |
| **Open findings** | Total `contradicted` + `stale` + `unbound` checkable claims | `54` (`0 contra · 54 other`) |

## Files and indexes

| Path | What lives there |
| --- | --- |
| `facts/repos.yml` | Pinned commits per source repo (`posthog`, SDKs, `posthog.com`). |
| `facts/registries.yml` | Closed lists of product codes, surfaces, and concept tags. |
| `facts/products/<slug>.yml` | Per-product repo scopes, surface rules, and exclusions. |
| `facts/registers/<slug>.codes.json` | Append-only knowledge code register, forward pointers, and tombstones. |
| `facts/tools/<slug>.json` | Pinned anchors, `F` facts, ports, `P` prereqs, `PR` procedures, and `UC` use cases. |
| `facts/docs-coverage/<slug>.json` | Chapters, sections, `D` decisions, `C` claims, and coverage metrics. |
| `facts.sqlite` | Zero-dependency local SQLite FTS5 BM25 index built from the JSON files for fast agent lookups. |
