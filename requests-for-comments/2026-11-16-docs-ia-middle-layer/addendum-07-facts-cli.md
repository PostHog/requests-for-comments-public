# Addendum 7: The `facts` CLI

`facts` is the CLI passed into Knowledge Writer's Temporal worker. It checks code and doc drift, stages fact edits alongside docs PRs, and settles both lifecycles when a PR merges or closes.

```text
facts --product <slug> [--json] <command> [args] [flags]
```

Pass global flags before any subcommand.

| Flag / stream | Behavior |
|---|---|
| `--product <slug>` | Product scope (for example, `ai-observability`). Also reads `FACTS_PRODUCT`. |
| `--json` | Prints structured JSON to `stdout` instead of human tables. Errors always go to `stderr`. |
| `--stdin` | Accepts JSON input on `stdin` for multi-pin or batch writes (`propose`, `edit`, `bind`, `groom`). |
| Exit codes | `0` ok, `1` check or validation failure (missing quote, bad state transition), `2` invalid flags. |

## Commands

Every subcommand takes explicit flags and returns a deterministic JSON payload under `--json`.

| Command | Required and key flags | `--json` output fields | When it runs |
|---|---|---|---|
| `facts check` | `[--repo <name>] [--commit <sha>] [--diff <patch>]` | `action`, `tipBumped`, `facts.{recheck,stale,gone,relocated}`, `claims.{stale,unverifiedHuman}`, `unmappedFiles` | Start of every Knowledge Writer or PR-check run |
| `facts query <text>` | `[--surface <s...>] [--state <s...>] [--limit <n>]` | `matches[{code,state,surface,summary,flag,pins[]}]` | Before drafting fact or doc edits |
| `facts impact <code...>` | One or more fact codes | `pages[{page,claims[{claimId,line,state,text,codes[]}]}]`, `seams[{product,code,summary}]` | After `check` or fact edits to find every affected docs page |
| `facts propose` | `--pr <id> --surface <s> --summary <text> --pin <repo:path#sym> --quote <line> [--flag <f>]` | `code`, `state: "proposed"`, `pr`, `pins[{repo,path,symbol,commit,md5,quote}]` | PR adds outward behavior and opens a docs PR |
| `facts edit <code>` | `--pr <id> [--summary <text>] [--pin <repo:path#sym> --quote <line>]` | `code`, `prevState`, `state: "updating"`, `pr`, `pins[]`, `affectedClaims[]` | `recheck` or `stale` fact needs an update with a docs PR |
| `facts retire <code>` | `--reason <text> [--replaced-by <code>]` | `code`, `prevState`, `state: "retired"`, `replacedBy`, `unboundClaims[]` | Symbol or feature is deleted or replaced |
| `facts bind <page>` | `(--line <n> \| --claim <id>) (--codes <c1,c2> \| --prose <ref>) [--pr <id>]` | `claimId`, `page`, `line`, `state`, `pendingPr`, `codes[]` | New or rewritten docs sentences need backing |
| `facts judge <claim-id>` | `(--clear \| --contradicted) --reason <text>` | `claimId`, `page`, `prevState`, `state`, `reason` | Backing fact changed and agent checks doc accuracy |
| `facts groom <claim-id>` | `(--clear \| --contradicted) --reason <text>` | `claimId`, `page`, `prevState`, `state`, `reason` | Human edits a docs page directly |
| `facts settle <pr>` | `--merged \| --closed` | `pr`, `outcome`, `facts[{code,from,to}]`, `claims[{claimId,from,to}]`, `codeReferencedHash` | Docs PR merges or closes |

## Batch stdin payloads

Pass `--stdin` when a write spans multiple pins or claims.

| Command | JSON payload on `stdin` |
|---|---|
| `facts propose --pr <id> --stdin` | `{ "facts": [{ "surface", "summary", "flag"?, "pins": [{ "repo", "path", "symbol", "quote" }] }] }` |
| `facts edit --pr <id> --stdin` | `{ "edits": [{ "code", "summary"?, "pins"?: [{ "repo", "path", "symbol", "quote" }] }] }` |
| `facts bind <page> [--pr <id>] --stdin` | `{ "bindings": [{ "line" \| "claimId", "codes"?: string[], "prose"?: string }] }` |
| `facts groom --stdin` | `{ "verdicts": [{ "claimId", "verdict": "clear" \| "contradicted", "reason" }] }` |

## Validation rules

Write commands reject invalid transitions before mutating state and return exit code `1`.

| Command | Enforced check |
|---|---|
| `facts check` | Returns `action: "noop"` for excluded paths or unreleased flags, `"tip_bump_only"` when only commits moved, or `"triage"` when drift exists. |
| `facts propose`, `facts edit` | Every `--quote` must appear verbatim inside `--pin` at `HEAD`. `propose` mints strictly above all live and retired codes. |
| `facts retire` | Accepts any non-retired state, writes a permanent tombstone, and resets bound `stale` claims to `unbound`. |
| `facts bind` | Sets claim `fresh` immediately if all `--codes` are `fresh`, or holds it on `pendingPr` until `settle <pr> --merged`. |
| `facts settle` | On `--merged`, promotes facts and claims to `fresh` and bumps `codeReferencedHash` last. On `--closed`, burns `proposed` codes to `retired` and reverts `updating` facts to `stale`. |

## Fact lifecycle

A fact changes state only together with the docs PR it supports, and retired codes are never reused.

![Fact lifecycle labeled with CLI commands](images/d7a-fact-lifecycle-cli.png)

Each transition fires from one CLI command.

| From | To | Trigger | Command |
|---|---|---|---|
| (none) | `proposed` | Net-new code needs docs | `facts propose` |
| `proposed` | `fresh` | Supporting docs PR merges | `facts settle <pr> --merged` |
| `proposed` | `retired` | Supporting docs PR closes, code burned | `facts settle <pr> --closed` |
| `fresh` | `fresh` | Commit moved, pin and MD5 still match | `facts check` |
| `fresh` | `recheck` | Function MD5 changed, quote still present | `facts check` |
| `fresh` | `stale` | Code changed, quote missing | `facts check` |
| `fresh` | `gone` | Pinned symbol or file deleted | `facts check` |
| `gone` | `fresh` | Moved symbol relocated in code | `facts check` |
| `recheck`, `stale` | `updating` | Knowledge Writer stages fact edit with docs PR | `facts edit <code>` |
| `updating` | `fresh` | Docs PR merges, referenced hash bumped last | `facts settle <pr> --merged` |
| `updating` | `stale` | Docs PR closes unmerged, retry next run | `facts settle <pr> --closed` |
| `gone` (or any state) | `retired` | Code deleted or superseded | `facts retire <code> [--replaced-by <code>]` |

## Claim lifecycle

A claim is a checkable sentence on a docs page, while `structural` framing and `unverified` media stay outside the loop.

![Claim lifecycle labeled with CLI commands](images/d7b-claim-lifecycle-cli.png)

`stale` and `contradicted` are the two states Knowledge Writer targets for doc edits.

| From | To | Trigger | Command |
|---|---|---|---|
| `unbound` | `prose-backed` | Bound to spec text instead of code | `facts bind <page> --prose <ref>` |
| `unbound` | `fresh` | Bound to an existing or newly merged fact | `facts bind <page> --codes <c>`, then `facts settle <pr> --merged` |
| `prose-backed` | `fresh` | Matching code fact found | `facts bind <page> --codes <c>` |
| `fresh` | `stale` | Backing fact moves to `recheck` or `stale` | `facts check` |
| `stale` | `fresh` | Code change didn't break the sentence, or docs PR merges | `facts judge <claim-id> --clear` or `facts settle <pr> --merged` |
| `stale` (or bound) | `contradicted` | Docs sentence contradicts current code | `facts judge <claim-id> --contradicted` |
| `stale` | `unbound` | Backing fact retires | `facts retire <code>` |
| `fresh` | `unverified_human` | Human edits the docs page | `facts check` |
| `unverified_human` | `fresh` | Edited sentence matches pinned facts | `facts groom <claim-id> --clear` |
| `unverified_human` | `contradicted` | Edited sentence contradicts pinned facts | `facts groom <claim-id> --contradicted` |
| `contradicted` | `fresh` | Knowledge Writer docs PR merges | `facts settle <pr> --merged` |

## Examples

**1. Internal refactor (no docs PR needed).** A function body changes (`recheck`), `check` surfaces one `stale` claim, and `judge --clear` restores it to `fresh` without opening a PR.

```bash
$ facts --product ai-observability --json check --repo posthog --commit 4317d9ad --diff pr.patch
{
  "action": "triage",
  "tipBumped": 412,
  "facts": {
    "recheck": [{ "code": "AIO-API-F-0018", "repo": "posthog", "path": "rust/capture/src/ai.rs", "symbol": "validate_ai_event" }],
    "stale": [],
    "gone": [],
    "relocated": []
  },
  "claims": { "stale": ["CLM-ai-obs-014"], "unverifiedHuman": [] },
  "unmappedFiles": []
}

$ facts --product ai-observability --json judge CLM-ai-obs-014 \
    --clear \
    --reason "Helper extraction only, accepted event properties did not change."
{
  "claimId": "CLM-ai-obs-014",
  "page": "contents/docs/ai-engineering/observability.mdx",
  "prevState": "stale",
  "state": "fresh",
  "reason": "Helper extraction only, accepted event properties did not change."
}
```

**2. Breaking limit change plus net-new behavior (docs PR opens and merges).** Knowledge Writer checks drift, inspects affected pages, updates the changed fact (`updating`), proposes a new fact (`proposed`), binds the edited doc lines, and settles on merge.

```bash
$ facts --product ai-observability --json check --repo posthog --commit 332cb4ac --diff pr.patch
{
  "action": "triage",
  "tipBumped": 409,
  "facts": {
    "recheck": [],
    "stale": [{ "code": "AIO-API-F-0042", "repo": "posthog", "path": "rust/capture/src/ai_limits.rs", "symbol": "AI_MAX_BYTES" }],
    "gone": [],
    "relocated": []
  },
  "claims": { "stale": ["CLM-ai-obs-003"], "unverifiedHuman": [] },
  "unmappedFiles": ["products/ai_observability/backend/traces/otel_link.py"]
}

$ facts --product ai-observability --json impact AIO-API-F-0042
{
  "pages": [{
    "page": "contents/docs/ai-engineering/observability.mdx",
    "claims": [{
      "claimId": "CLM-ai-obs-003",
      "line": 84,
      "state": "stale",
      "text": "AI events support payloads up to 5 MB by default.",
      "codes": ["AIO-API-F-0042"]
    }]
  }],
  "seams": [{ "product": "tracing", "code": "TRC-API-F-0019", "summary": "Forwards AI span attributes to OTel ingestion." }]
}

$ facts --product ai-observability --json judge CLM-ai-obs-003 \
    --contradicted \
    --reason "Default AI payload limit increased from 5 MB to 12 MB."
{ "claimId": "CLM-ai-obs-003", "page": "contents/docs/ai-engineering/observability.mdx", "prevState": "stale", "state": "contradicted", "reason": "Default AI payload limit increased from 5 MB to 12 MB." }

$ facts --product ai-observability --json edit AIO-API-F-0042 \
    --pr 23110 \
    --summary "Caps default AI capture payload size at 12 MB." \
    --pin "posthog:rust/capture/src/ai_limits.rs#AI_MAX_BYTES" \
    --quote "pub const AI_MAX_BYTES: usize = 12_000_000;"
{ "code": "AIO-API-F-0042", "prevState": "stale", "state": "updating", "pr": "23110", "affectedClaims": ["CLM-ai-obs-003"] }

$ facts --product ai-observability --json propose \
    --pr 23110 \
    --surface api \
    --summary "Links an AI trace step span ID to its OpenTelemetry trace view." \
    --pin "posthog:products/ai_observability/backend/traces/otel_link.py#resolve_otel_link" \
    --quote "def resolve_otel_link(span_id: str) -> str | None:"
{ "code": "AIO-API-F-0109", "state": "proposed", "pr": "23110", "pins": [{ "repo": "posthog", "path": "products/ai_observability/backend/traces/otel_link.py", "symbol": "resolve_otel_link", "commit": "332cb4ac", "md5": "8f12e9c1", "quote": "def resolve_otel_link(span_id: str) -> str | None:" }] }

# After Knowledge Writer updates observability.mdx on PR #23110:
$ facts --product ai-observability --json bind contents/docs/ai-engineering/observability.mdx \
    --line 91 \
    --codes AIO-API-F-0109 \
    --pr 23110
{ "claimId": "CLM-ai-obs-049", "page": "contents/docs/ai-engineering/observability.mdx", "line": 91, "state": "unbound", "pendingPr": "23110", "codes": ["AIO-API-F-0109"] }

# When docs PR #23110 merges:
$ facts --product ai-observability --json settle 23110 --merged
{
  "pr": "23110",
  "outcome": "merged",
  "facts": [
    { "code": "AIO-API-F-0042", "from": "updating", "to": "fresh" },
    { "code": "AIO-API-F-0109", "from": "proposed", "to": "fresh" }
  ],
  "claims": [
    { "claimId": "CLM-ai-obs-003", "from": "contradicted", "to": "fresh" },
    { "claimId": "CLM-ai-obs-049", "from": "unbound", "to": "fresh" }
  ],
  "codeReferencedHash": "332cb4ac"
}
```

**3. Deleted code and a closed docs PR.** Retiring a deleted symbol unbinds its `stale` claims, and closing an unmerged docs PR burns `proposed` codes (`retired`) while resetting `updating` facts to `stale`.

```bash
$ facts --product ai-observability --json retire AIO-PY-F-0009 \
    --replaced-by AIO-API-F-0109 \
    --reason "Legacy tagger endpoint removed in favor of OTel link resolver."
{
  "code": "AIO-PY-F-0009",
  "prevState": "gone",
  "state": "retired",
  "replacedBy": "AIO-API-F-0109",
  "unboundClaims": ["CLM-ai-obs-022"]
}

# If docs PR #23110 closes without merging:
$ facts --product ai-observability --json settle 23110 --closed
{
  "pr": "23110",
  "outcome": "closed",
  "facts": [
    { "code": "AIO-API-F-0042", "from": "updating", "to": "stale" },
    { "code": "AIO-API-F-0109", "from": "proposed", "to": "retired" }
  ],
  "claims": [
    { "claimId": "CLM-ai-obs-003", "from": "contradicted", "to": "stale" }
  ],
  "codeReferencedHash": null
}
```

**4. Human edits a docs page directly.** `check` flags edited claims as `unverified_human`, and `groom` either clears them or marks them `contradicted` for Knowledge Writer.

```bash
$ facts --product ai-observability --json check --repo posthog.com --commit 7bc901e2
{
  "action": "triage",
  "tipBumped": 0,
  "facts": { "recheck": [], "stale": [], "gone": [], "relocated": [] },
  "claims": { "stale": [], "unverifiedHuman": ["CLM-ai-obs-031"] },
  "unmappedFiles": []
}

$ facts --product ai-observability --json query "session_id trace" --surface api --limit 3
{
  "matches": [{
    "code": "AIO-API-F-0061",
    "state": "fresh",
    "surface": "api",
    "summary": "Groups AI generations under $ai_trace_id and optional $ai_session_id.",
    "flag": null,
    "pins": [{ "repo": "posthog", "path": "posthog/hogql_queries/ai/trace_query_runner.py", "symbol": "TraceQueryRunner", "commit": "332cb4ac", "quote": "ai_session_id = properties.$ai_session_id" }]
  }]
}

$ facts --product ai-observability --json groom CLM-ai-obs-031 \
    --clear \
    --reason "Matches AIO-API-F-0061 ($ai_session_id property name and grouping behavior)."
{
  "claimId": "CLM-ai-obs-031",
  "page": "contents/docs/ai-engineering/observability.mdx",
  "prevState": "unverified_human",
  "state": "fresh",
  "reason": "Matches AIO-API-F-0061 ($ai_session_id property name and grouping behavior)."
}
```

## Related docs

- [Main RFC: Derived knowledge for docs and skills](2026-11-16-docs-ia-middle-layer.md)
- [Glossary and code reference](glossary.md)
