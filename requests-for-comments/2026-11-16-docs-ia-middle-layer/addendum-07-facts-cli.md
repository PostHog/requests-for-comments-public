# Addendum 7: The `facts` CLI

`facts` is the CLI passed into Knowledge Writer's Temporal worker and sandbox. An independent judge checks drift and evaluates claims before the writer sandbox runs, the writer stages fact edits into a local file keyed by run ID, and the Temporal server applies and settles them when the docs PR merges or closes.

```text
facts --product <slug> [--json] <command> [args] [flags]
```

Pass global flags before any subcommand.

| Flag / stream | Behavior |
|---|---|
| `--product <slug>` | Product scope (for example, `ai-observability`). Also reads `FACTS_PRODUCT`. |
| `--json` | Prints structured JSON to `stdout` instead of human tables. Errors always go to `stderr`. |
| `--stdin` | Accepts JSON input on `stdin` for multi-pin or batch writes (`propose`, `edit`, `bind`, `groom`). |
| Exit codes | `0` ok, `1` check or validation failure (missing quote, symbol still exists, bad state transition), `2` invalid flags. |

## Separation of duties

Three actors invoke `facts`, and the writer sandbox never judges its own claims or pushes to GitHub.

| Actor | Where it runs | Allowed commands | What it writes |
|---|---|---|---|
| **Judge** (`MergeCheckWorkflow`) | Temporal worker before writer launch | `check`, `query`, `impact`, `judge`, `groom` | Claim verdicts (`fresh`, `contradicted`) and cleared `recheck` MD5 bumps |
| **Writer** (`ProcessTaskWorkflow`) | Read-only sandbox (no GitHub push token) | `query`, `impact`, `propose`, `edit`, `retire`, `bind`, `export` | Local staged file (`.git/facts-change.json`) uploaded as a run artifact |
| **Server** (`PublishWorkflow`, `WriterPullRequestWorkflow`) | Temporal worker on PR open, merge, or close | `settle` | Validates staged file, binds `run_id` to PR number, and commits settled state to `context-mill` |

## Commands

Every subcommand takes explicit flags and returns a deterministic JSON payload under `--json`.

| Command | Caller | Required and key flags | `--json` output fields | When it runs |
|---|---|---|---|---|
| `facts check` | Judge | `[--repo <name>] [--commit <sha>] [--diff <patch>]` | `action`, `tipBumped`, `facts.{recheck,stale,gone,relocated}`, `claims.{stale,unverifiedHuman}`, `unmappedFiles` | Start of every merge check or human docs PR check |
| `facts query <text>` | Judge, Writer | `[--surface <s...>] [--state <s...>] [--limit <n>]` | `matches[{code,state,surface,summary,flag,pins[]}]` | Before judging claims or drafting fact edits |
| `facts impact <code...>` | Judge, Writer | One or more fact codes | `pages[{page,claims[{claimId,line,state,text,codes[]}]}]`, `seams[{product,code,summary}]` | After `check` or fact edits to find every affected docs page |
| `facts judge <claim-id>` | Judge | `(--clear \| --contradicted) --reason <text>` | `claimId`, `page`, `prevState`, `state`, `refreshedFacts[]`, `reason` | Backing fact changed and judge evaluates doc accuracy |
| `facts groom <claim-id>` | Judge | `(--clear \| --contradicted) --reason <text>` | `claimId`, `page`, `prevState`, `state`, `reason` | Human edits a docs page directly |
| `facts propose` | Writer | `--run <id> --surface <s> --summary <text> --pin <repo:path#sym> --quote <line> [--flag <f>]` | `code`, `state: "proposed"`, `runId`, `pins[{repo,path,symbol,commit,md5,quote}]` | PR adds outward behavior that needs docs |
| `facts edit <code>` | Writer | `--run <id> [--summary <text>] [--pin <repo:path#sym> --quote <line>]` | `code`, `prevState`, `state: "updating"`, `runId`, `pins[]`, `affectedClaims[]` | `recheck` or `stale` fact needs an update with a docs PR |
| `facts retire <code>` | Writer | `--reason <text> [--replaced-by <code>] [--run <id>] [--force]` | `code`, `prevState`, `state: "retired"`, `replacedBy`, `unboundClaims[]` | Pinned symbol is deleted (`gone`) or superseded |
| `facts bind <page>` | Writer | `(--line <n> \| --claim <id>) (--codes <c1,c2> \| --prose <ref>) [--run <id>]` | `claimId`, `page`, `line`, `state`, `pendingRunId`, `codes[]` | New or rewritten docs sentences need backing |
| `facts export` | Writer | `--run <id> --out <path>` | `runId`, `out`, `proposed[]`, `updating[]`, `retired[]`, `bindings[]` | End of writer sandbox run to emit `.git/facts-change.json` artifact |
| `facts settle <run-id>` | Server | `--pr <number> (--merged \| --closed) --staged <path>` | `runId`, `pr`, `outcome`, `facts[{code,from,to}]`, `claims[{claimId,from,to}]`, `codeReferencedHash` | Docs PR merges or closes unmerged |

## Batch stdin payloads

Pass `--stdin` when a write spans multiple pins or claims.

| Command | JSON payload on `stdin` |
|---|---|
| `facts propose --run <id> --stdin` | `{ "facts": [{ "surface", "summary", "flag"?, "pins": [{ "repo", "path", "symbol", "quote" }] }] }` |
| `facts edit --run <id> --stdin` | `{ "edits": [{ "code", "summary"?, "pins"?: [{ "repo", "path", "symbol", "quote" }] }] }` |
| `facts bind <page> [--run <id>] --stdin` | `{ "bindings": [{ "line" \| "claimId", "codes"?: string[], "prose"?: string }] }` |
| `facts groom --stdin` | `{ "verdicts": [{ "claimId", "verdict": "clear" \| "contradicted", "reason" }] }` |

## Validation and lifecycle rules

Write commands reject invalid transitions before mutating state and return exit code `1`.

| Rule | Enforced behavior |
|---|---|
| Run ID to PR binding | `propose`, `edit`, and `bind` take `--run <id>` (also `FACTS_RUN_ID`), because Knowledge Writer opens the GitHub PR only after the sandbox exits. `PublishWorkflow` stores `run_id -> pr` at publish and passes both to `facts settle <run-id> --pr <number>`. |
| Staged artifact handoff | The sandbox never pushes to GitHub. `facts export --run <id> --out .git/facts-change.json` packages all staged mutations into one artifact that the Temporal server validates and applies on `settle`. |
| `retire` symbol check and permanence | `retire <code>` verifies the pinned symbol is absent at `HEAD` and exits `1` if it still exists unless `--force` or `--replaced-by` is passed. Because the code is already deleted on `master`, a `gone` retirement stays `retired` even if a docs PR closes (any `--replaced-by` pointing to a burned `proposed` code on that run is cleared on `--closed`). |
| `recheck` promotion on `judge --clear` | When `facts judge --clear` clears the last `stale` claim on a `recheck` fact (verbatim quote still matches at `HEAD`), the fact's pin MD5 and commit hash bump to `HEAD` and the fact returns to `fresh` with no summary edit and no docs PR. `stale` facts (quote missing) never auto-refresh. |
| Monotonic codes and verbatim quotes | Every `--quote` on `propose` and `edit` must appear verbatim inside `--pin` at `HEAD`. `propose` mints strictly above all live and retired codes. On `settle --merged`, `codeReferencedHash` bumps last. On `settle --closed`, `proposed` codes burn to `retired` and `updating` facts revert to `stale`. |

## Fact lifecycle

A fact's meaning changes only when its supporting docs PR merges, and retired codes are never reused.

![Fact lifecycle labeled with CLI commands](images/d7a-fact-lifecycle-cli.png)

Each transition fires from one CLI command.

| From | To | Trigger | Command |
|---|---|---|---|
| (none) | `proposed` | Net-new code needs docs | `facts propose --run <id>` |
| `proposed` | `fresh` | Supporting docs PR merges | `facts settle <run-id> --pr <n> --merged --staged <file>` |
| `proposed` | `retired` | Supporting docs PR closes, code burned | `facts settle <run-id> --pr <n> --closed --staged <file>` |
| `fresh` | `fresh` | Commit moved, pin and MD5 still match | `facts check` |
| `fresh` | `recheck` | Function MD5 changed, quote still present | `facts check` |
| `recheck` | `fresh` | Judge clears last `stale` claim on that fact, pin MD5 bumped | `facts judge <claim-id> --clear` |
| `fresh` | `stale` | Code changed, quote missing | `facts check` |
| `fresh` | `gone` | Pinned symbol or file deleted | `facts check` |
| `gone` | `fresh` | Moved symbol relocated in code | `facts check` |
| `recheck`, `stale` | `updating` | Knowledge Writer stages fact edit for run | `facts edit <code> --run <id>` |
| `updating` | `fresh` | Docs PR merges, referenced hash bumped last | `facts settle <run-id> --pr <n> --merged --staged <file>` |
| `updating` | `stale` | Docs PR closes unmerged, retry next run | `facts settle <run-id> --pr <n> --closed --staged <file>` |
| `gone` (or any state with `--force`) | `retired` | Code deleted or superseded | `facts retire <code> [--replaced-by <code>]` |

## Claim lifecycle

A claim is a checkable sentence on a docs page, while `structural` framing and `unverified` media stay outside the loop.

![Claim lifecycle labeled with CLI commands](images/d7b-claim-lifecycle-cli.png)

`stale` and `contradicted` are the two states Knowledge Writer targets for doc edits.

| From | To | Trigger | Command |
|---|---|---|---|
| `unbound` | `prose-backed` | Bound to spec text instead of code | `facts bind <page> --prose <ref>` |
| `unbound` | `fresh` | Bound to an existing or newly merged fact | `facts bind <page> --codes <c> --run <id>`, then `facts settle --merged` |
| `prose-backed` | `fresh` | Matching code fact found | `facts bind <page> --codes <c>` |
| `fresh` | `stale` | Backing fact moves to `recheck` or `stale` | `facts check` |
| `stale` | `fresh` | Judge clears it, or docs PR merges with fact edit | `facts judge <claim-id> --clear` or `facts settle --merged` |
| `stale` (or bound) | `contradicted` | Docs sentence contradicts current code | `facts judge <claim-id> --contradicted` |
| `stale` | `unbound` | Backing fact retires | `facts retire <code>` |
| `fresh` | `unverified_human` | Human edits the docs page | `facts check` |
| `unverified_human` | `fresh` | Edited sentence matches pinned facts | `facts groom <claim-id> --clear` |
| `unverified_human` | `contradicted` | Edited sentence contradicts pinned facts | `facts groom <claim-id> --contradicted` |
| `contradicted` | `fresh` | Knowledge Writer docs PR merges | `facts settle <run-id> --pr <n> --merged --staged <file>` |

## Examples

**1. Internal refactor (Judge clears it, no writer sandbox or docs PR).** `check` flags `recheck` + one `stale` claim, and `judge --clear` clears the last claim and bumps `AIO-API-F-0018` back to `fresh`.

```bash
# Judge (MergeCheckWorkflow):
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
  "refreshedFacts": ["AIO-API-F-0018"],
  "reason": "Helper extraction only, accepted event properties did not change."
}
```

**2. Breaking limit change plus net-new behavior (Judge flags, Writer stages by run ID, Server settles on merge).** The judge marks `CLM-ai-obs-003` `contradicted` and launches run `run-9f41a`. The writer stages edits into `.git/facts-change.json`, and the server opens PR `#23110` and applies the staged bundle on merge.

```bash
# Judge (MergeCheckWorkflow):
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
{ "claimId": "CLM-ai-obs-003", "page": "contents/docs/ai-engineering/observability.mdx", "prevState": "stale", "state": "contradicted", "refreshedFacts": [], "reason": "Default AI payload limit increased from 5 MB to 12 MB." }

# Writer (ProcessTaskWorkflow sandbox, run_id=run-9f41a, read-only GitHub token):
$ facts --product ai-observability --json edit AIO-API-F-0042 \
    --run run-9f41a \
    --summary "Caps default AI capture payload size at 12 MB." \
    --pin "posthog:rust/capture/src/ai_limits.rs#AI_MAX_BYTES" \
    --quote "pub const AI_MAX_BYTES: usize = 12_000_000;"
{ "code": "AIO-API-F-0042", "prevState": "stale", "state": "updating", "runId": "run-9f41a", "affectedClaims": ["CLM-ai-obs-003"] }

$ facts --product ai-observability --json propose \
    --run run-9f41a \
    --surface api \
    --summary "Links an AI trace step span ID to its OpenTelemetry trace view." \
    --pin "posthog:products/ai_observability/backend/traces/otel_link.py#resolve_otel_link" \
    --quote "def resolve_otel_link(span_id: str) -> str | None:"
{ "code": "AIO-API-F-0109", "state": "proposed", "runId": "run-9f41a", "pins": [{ "repo": "posthog", "path": "products/ai_observability/backend/traces/otel_link.py", "symbol": "resolve_otel_link", "commit": "332cb4ac", "md5": "8f12e9c1", "quote": "def resolve_otel_link(span_id: str) -> str | None:" }] }

$ facts --product ai-observability --json bind contents/docs/ai-engineering/observability.mdx \
    --line 91 \
    --codes AIO-API-F-0109 \
    --run run-9f41a
{ "claimId": "CLM-ai-obs-049", "page": "contents/docs/ai-engineering/observability.mdx", "line": 91, "state": "unbound", "pendingRunId": "run-9f41a", "codes": ["AIO-API-F-0109"] }

$ facts --product ai-observability --json export --run run-9f41a --out .git/facts-change.json
{ "runId": "run-9f41a", "out": ".git/facts-change.json", "proposed": ["AIO-API-F-0109"], "updating": ["AIO-API-F-0042"], "retired": [], "bindings": ["CLM-ai-obs-049"] }

# Server (WriterPullRequestWorkflow when docs PR #23110 merges):
$ facts --product ai-observability --json settle run-9f41a --pr 23110 --merged --staged facts-change.json
{
  "runId": "run-9f41a",
  "pr": 23110,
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

**3. Deleted code and a closed docs PR.** `retire` checks that the symbol is gone from code, unbinds its `stale` claims, and stays `retired` even if PR `#23110` closes unmerged (while `settle --closed` burns `proposed` codes and reverts `updating` facts to `stale`).

```bash
# Writer (sandbox):
$ facts --product ai-observability --json retire AIO-PY-F-0009 \
    --replaced-by AIO-API-F-0109 \
    --run run-9f41a \
    --reason "Legacy tagger endpoint removed in favor of OTel link resolver."
{
  "code": "AIO-PY-F-0009",
  "prevState": "gone",
  "state": "retired",
  "replacedBy": "AIO-API-F-0109",
  "unboundClaims": ["CLM-ai-obs-022"]
}

# Server (WriterPullRequestWorkflow if docs PR #23110 closes without merging):
$ facts --product ai-observability --json settle run-9f41a --pr 23110 --closed --staged facts-change.json
{
  "runId": "run-9f41a",
  "pr": 23110,
  "outcome": "closed",
  "facts": [
    { "code": "AIO-API-F-0042", "from": "updating", "to": "stale" },
    { "code": "AIO-API-F-0109", "from": "proposed", "to": "retired" },
    { "code": "AIO-PY-F-0009", "from": "gone", "to": "retired" }
  ],
  "claims": [
    { "claimId": "CLM-ai-obs-003", "from": "contradicted", "to": "stale" }
  ],
  "codeReferencedHash": null
}
```

**4. Human edits a docs page directly.** The judge runs `check` to flag edited claims as `unverified_human`, then runs `groom` to clear them or mark them `contradicted` for Knowledge Writer.

```bash
# Judge (on posthog.com merge):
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
