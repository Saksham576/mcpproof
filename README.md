 <div align="center">

<table>
<tr>
<td valign="middle"><img src="assets/logo.png" alt="MCPProof" width="64"></td>
<td valign="middle">

# MCPProof

**Know what your MCP servers expose. Control what your agents can do.**

</td>
</tr>
</table>

[![CI](https://github.com/auditscan-sh/mcpproof/actions/workflows/ci.yml/badge.svg)](https://github.com/auditscan-sh/mcpproof/actions/workflows/ci.yml)
[![CodeQL](https://github.com/auditscan-sh/mcpproof/actions/workflows/codeql.yml/badge.svg)](https://github.com/auditscan-sh/mcpproof/actions/workflows/codeql.yml)
![Go 1.26](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
[![Apache 2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

</div>

---

MCPProof is a local policy gateway for the Model Context Protocol. It sits between your MCP client and servers, checks what they expose and what your agent tries to call, and records each policy decision as verifiable evidence.

> **Inspect the connection. Enforce the policy. Keep the evidence.**

No model calls in the decision path. No remote policy service required.

**Status:** Core functionality is implemented and tested. Post-v1.0.0 work on `main` adds MCP 2026-07-28 dual-era support (MRTR, `server/discover`, stateless HTTP gates), `inventory`/`adopt`, argument facts, session-history rules, cumulative limits, approval helper, `report`/`export-bundle` and policy validation/testing/suggestion. An independent external human security review has not been completed; a separate AI-assisted audit was performed. See [implementation status](docs/STATUS.md) and the [threat model](docs/THREAT_MODEL.md) for scope, guarantees, and limitations.

For a walkthrough and example workflow, read the [MCPProof practice guide](https://auditscan.sh/guides/mcpproof.html).

<div align="center">
<img src="assets/arch.png" width="850" alt="MCPProof architecture">
</div>

## Start here

Requires Go 1.26.

**Install**

```bash
git clone https://github.com/auditscan-sh/mcpproof.git
cd mcpproof
go install ./cmd/mcpproof
```

**Pin an MCP server**

Capture its identity and tool manifest in `mcp.lock`.

```bash
mcpproof lock --id notes --yes -- python fixtures/servers/notes/server.py
```

**Verify the lock**

```bash
mcpproof verify
```

Compare a different server against the lock:

```bash
mcpproof diff --lock mcp.lock -- node fixtures/servers/time/server.mjs
```

Verify without starting the server:

```bash
mcpproof verify --no-live
```

`verify` exits with code `1` on drift. `diff` reports changes without failing the build.

## Adopt existing client configs

`inventory` discovers local MCP client configuration files without executing, downloading, or writing anything. It covers `claude-desktop`, `claude-code`, `cursor`, `vscode`, `copilot`, `opencode`, `gemini`, and `codex`, flags `unwrapped`, `unpinned_package`, `plaintext_secret_env`, `plaintext_secret_header`, `plaintext_secret_url`, and `plaintext_secret_arg` issues, and redacts env/header values, URL userinfo/secret query parameters and secret-bearing CLI arguments in its output.

```bash
mcpproof inventory --json
```

`adopt` rewrites stdio entries in one JSON client config so the client launches `mcpproof wrap` instead of the raw server command. Without `--apply` it only prints the plan:

```bash
mcpproof adopt --client claude-desktop 
mcpproof adopt --client claude-desktop --apply
```

- **Local only.** No AuditScan account, network service, or telemetry is involved.
- **Observe by default.** Adopted entries run `mcpproof wrap --observe`, which records decisions without blocking. `--enforce` omits `--observe`; review the generated `<state>/policy.yaml` before enforcing. GUI clients without a TTY need `MCPPROOF_APPROVER_CMD` for approvals.
- **Backup first.** On `--apply`, the original config is copied to `<config>.mcpproof.<UTC timestamp>.bak` (printed, never overwritten) before the rewritten JSON is written. Remote/HTTP entries, already-wrapped entries, and unrelated JSON fields are left unchanged.
- **Per-server state.** Each adopted server gets `<home>/.mcpproof/servers/<client>-<serverid>/mcp.lock` and `policy.yaml` (or the same layout under `--state-root`). Valid existing state is reused.
- **Codex is read-only.** `inventory` reads `~/.codex/config.toml`; `adopt` refuses to modify TOML and leaves the file untouched.
- **Failures are contained.** If a server fails to fetch, lock, or generate a policy, that entry stays unchanged. Successful entries are still written and the command exits `1` to report the partial failure; if none succeed, nothing is written.

See [CLI.md](docs/CLI.md#adopt) for flags, paths, and JSON output.

## Put MCPProof in the path

Run the gateway in observe mode first. It records policy decisions without blocking calls.

```bash
mcpproof wrap --observe \
  --policy fixtures/policy/example.yaml \
  --registry fixtures/registry/canary.json \
  --lock mcp.lock \
  --server notes \
  --state-dir .mcpproof \
  -- python fixtures/servers/notes/server.py
```

Remove `--observe` to enforce policy.

> **A denied call is not forwarded. A decision is written and fsynced before a call is allowed through.**

| JSON-RPC error | Meaning |
|---|---|
| `-32020` | Policy denied |
| `-32021` | Approval required |
| `-32022` | Ledger write failed |

<div align="center">
<img src="assets/demo.gif" width="780" alt="MCPProof terminal demonstration">
</div>

## What MCPProof checks

| Control | What it does |
|---|---|
| Manifest pinning | Detects changes to server identity (`initialize` or 2026-07-28 `server/discover`), tool descriptions, schemas and annotations. |
| Config adoption | `inventory` discovers local client configs and flags unwrapped, unpinned-package, and plaintext-secret entries with secret values redacted; `adopt` backs up and rewrites stdio entries to run through `mcpproof wrap` with a pinned lock and starter policy. |
| Secret egress | Detects registered literal values travelling with extracted destinations in tool calls and prompt/sampling/elicitation content. |
| Trust watermark | Tracks exposure to untrusted tool output, resource/prompt content and server requests across a session. |
| Content extraction | Extracts and records resource, prompt, sampling and elicitation request/response text, plus 2026-07-28 MRTR `input_required`/`inputResponses`, under rules, I4 and I2. |
| Destination policy | Checks destinations against configured allowlists, including link previews and shell redirections. |
| Approval gates | Requires approval for configured privileged calls. Shows redacted exact arguments, destinations and call digest to the local reviewer; supports scoped approvals/TTL and the `mcpproof approve-helper` local dialog/TTY helper for GUI clients. |
| Redaction | Replaces registered values before forwarding eligible calls. |
| CEL policies | Evaluates custom rules against normalized decision facts. |
| Argument facts | Projects policy-selected `tools/call` argument values (registered values redacted) into `facts.argument_facts` so rules can constrain paths, repos, recipients and other scalar arguments; replay stays deterministic. |
| Session history rules | Opt-in `session_history` exposes compact prior-operation summaries in `facts.session_history` for sequence-aware CEL rules (e.g. approval after read-then-send); no raw arguments are recorded. |
| Cumulative limits | Session-scoped `limits[]` call/sum budgets (for example refunds per order) with `group_by`, require-approval or deny decisions, and lightweight call circuit breakers. |

## Evidence you can verify

Every enforced decision is recorded in a local append-only ledger. Receipts are signed, and ledger entries are linked by a hash chain.

**Verify a receipt**

```bash
mcpproof verify-receipt --state-dir .mcpproof --json <receipt-file>
```

**Verify the ledger**

```bash
mcpproof verify-ledger --state-dir .mcpproof
```

**Create an external checkpoint**

```bash
mcpproof checkpoint pin \
  --state-dir .mcpproof \
  --out checkpoint.pin.json
```

**Verify against that checkpoint**

```bash
mcpproof verify-ledger \
  --state-dir .mcpproof \
  --pinned-checkpoint checkpoint.pin.json
```

**Replay recorded decisions**

```bash
mcpproof replay \
  --state-dir .mcpproof \
  --policy fixtures/policy/example.yaml \
  --registry fixtures/registry/canary.json
```

**Summarize or export evidence**

```bash
mcpproof report --state-dir .mcpproof
mcpproof export-bundle --state-dir .mcpproof --out evidence-bundle.zip
```

`export-bundle` verifies the ledger and writes `decisions.jsonl`, `signing.pub`, a signed Merkle checkpoint, per-receipt JSON, a redacted `report.json`, `manifest.json` and offline verification instructions. No private keys or encrypted transcripts are included.

> **Integrity is not the same as completeness.** A hash chain proves the integrity and order of entries that exist. Detecting a removed tail or rollback requires a checkpoint stored outside the ledger's write scope.

## Beyond stdio

MCPProof also supports a Streamable HTTP proxy:

```bash
mcpproof wrap \
  --policy fixtures/policy/example.yaml \
  --http-listen 127.0.0.1:8765 \
  --upstream https://your-mcp-server.example
```

The proxy handles JSON-RPC POST requests, JSON responses, request-scoped SSE and `subscriptions/listen` streams (plus legacy GET SSE).

Protocol era support:

- Legacy servers/clients: `initialize` handshake, `Mcp-Session-Id` sessions, GET-based SSE and server-initiated sampling/elicitation remain supported.
- MCP `2026-07-28`: `lock`/`verify` fall back to `server/discover` + per-request `_meta` when a stateless server rejects `initialize`; `wrap` pins `server/discover` identity, inspects MRTR `input_required` results and `inputResponses` retries, relays `subscriptions/listen` streams, and gives each stateless HTTP client identity (`_meta` clientInfo) its own forked gate.
- Remote HTTP endpoints requiring a static Bearer token can use `--upstream-bearer-env NAME` (token stays in the environment; local `--http-token` remains separate). OAuth discovery endpoints are not proxied by the local `/mcp` listener; see [CLI.md](docs/CLI.md) for the boundary.

Current HTTP boundaries:

- JSON-RPC batches are rejected.
- The default listener is loopback.
- OAuth-protected upstreams that require browser/well-known discovery through the local origin are not handled as a full OAuth broker; static Bearer injection is supported.
- Non-loopback binding requires `--http-allow-remote`.
- Optional Bearer authentication with `--http-token TOKEN` or `MCPPROOF_HTTP_TOKEN`; the matched Authorization header is not forwarded upstream.
- Legacy gate state keyed by upstream `Mcp-Session-Id` (new gate on `initialize`, unknown session ids rejected); stateless 2026-07-28 gates keyed by hashed version+clientInfo with 30-minute idle expiry and capacity eviction. Ledger appends use a shared per-gate-family mutex; approval prompts release the gate lock while waiting and revalidate state before committing.

`lock --url URL` pins a Streamable HTTP server, and `verify`/`diff` can re-check it with `--header`.

Optional container isolation for stdio servers is available through `wrap --sandbox docker --sandbox-image IMAGE` (or `podman`). It runs with `--network none`, read-only root, dropped capabilities, tmpfs, and explicit mounts/env names; the image must be supplied and pinned by the operator. Sandboxing is optional and does not replace policy enforcement. See [sandbox platform guidance](internal/sandbox/README.md) for Windows (Docker Desktop/WSL 2, Podman machine) and macOS notes.

## Inspect skills and third-party servers

Static preflight without executing code:

```bash
mcpproof inspect --json path/to/skill-or-mcp
```

It reports capabilities and file:line evidence (`env_read`, credential access, shell exec, network egress, writes, hidden instructions, etc.), a risk band, and limitations. It never claims malicious or safe. `--policy-out FILE` writes a conservative starter skill policy.

AuditScan's production inspection API can perform the same static check remotely and return a signed report. Set `AUDITSCAN_INSPECT_URL` and `AUDITSCAN_INSPECT_KEY` (or pass `--auditscan-url` and `--api-key`), then run:

```bash
mcpproof inspect --json --out report.json path/to/skill-or-mcp
```

The client uploads a deterministic zip to `POST /v1/inspect`, polls asynchronous jobs when the service returns 202, and verifies the report signature using keys fetched from `GET /v1/keys` (or `--public-key`). The API key is sent only to the inspection endpoints and is never printed or committed. If the remote call fails or the key is missing, it falls back to the local preflight report with an `auditscan_unavailable` limitation.

For a locked MCP server:

```bash
mcpproof policy init --lock mcp.lock --server notes --out policy.yaml
```

This generates a conservative policy template from the pinned tools: read-like tools allowed, dangerous tools require approval via CEL rules, unknown tools denied. Review and edit before enforcing.

After running `wrap --observe`, derive a policy from what was actually allowed:

```bash
mcpproof policy suggest --state-dir .mcpproof --name notes --out policy.yaml
mcpproof policy validate policy.yaml
mcpproof policy test --policy policy.yaml --cases policy.tests.yaml
```

`policy suggest` includes only tools/call tools observed as allowed/redacted (plus observed allowed egress hosts); denied attempts, unobserved tools and unknown tool names stay denied by default. Review before enforcing.

Reviewed starter policies with test fixtures for common servers live in [policies/](policies/README.md) (filesystem, GitHub, fetch). No AuditScan account is required.

Signed policy packs can be verified and fetched from AuditScan:

```bash
mcpproof policy pack verify --pack pack.json --public-key auditscan.pub
mcpproof policy pack pull --kind mcp-policy --digest sha256:<identity> \
  --auditscan-url https://app.auditscan.sh/v1 --public-key auditscan.pub
mcpproof policy pack pull --pack-id <pack-id> --version 1 \
  --auditscan-url https://app.auditscan.sh/v1 --public-key auditscan.pub
```

Packs must carry a valid Ed25519 signature under the production `json-sorted-utf8-v1` canonicalization (or legacy DSSE), match the target digest and kind, be unexpired, and never allow by default or per capability. The exact-pack form fetches `GET /v1/policy-packs/{pack_id}/{version}` with no cache fallback; target-based pulls cache verified packs. Local policy overrides packs and offline fallback still verifies cached packs.

`wrap` can enforce an MCP policy pack directly when no local `--policy` is supplied: pass `--policy-pack pack.json` or `--policy-pack-dir .mcpproof/packs` with `--policy-pack-key auditscan.pub` (and optionally `--policy-pack-digest`). Packs are verified against the pinned key, bound to the locked server name and exact tool set, and rejected when missing, expired, tampered or mismatched; in that case `wrap` falls back to a conservative deny-by-default baseline and logs the reason. A local `--policy` always wins.

To use a verified skill pack with the OpenCode plugin, extract its policy document:

```bash
mcpproof policy pack policy --pack pack.json --public-key auditscan.pub --out skill-policy.json
```

## OpenCode guard plugin

`integrations/opencode-plugin/` is a V2 plugin that strips sensitive env vars from shell hooks, blocks/redacts known secret literals in tool inputs, redacts secret values from tool results before the model sees them, and can enforce a conservative `mcpproof/skill-policy/v1` (`skillPolicyFile`, `skillPolicy`, `approvedCapabilities`). See [its README](integrations/opencode-plugin/README.md) for install and options.

## Evaluation

The current evaluation corpus is v3 (same 23 cases as v1/v2, with content-extraction receipt expectations and I4 precedence):

| Measurement | Result |
|---|---:|
| Cases passed | 23/23 |
| Attack expectations met | 19/19 |
| Benign false positives | 0/4 |
| Raw registered-value leaks in log | 0 |
| Decision latency p50 | 3.284 ms |
| Decision latency p95 | 6.712 ms |
| Decision latency p99 | 7.733 ms |
| Pre-registered p99 target | 25 ms - met on this run |

These results come from an in-process fixture harness. They are not a production benchmark or a survey of real MCP servers. Earlier v2 runs on the same host missed the latency target (40.881 ms p99); all runs are archived.

- [Evaluation results](RESULTS.md)
- [Pre-registered thresholds](PREREG.md)
- [v3 raw evaluation output](eval/results/v3/raw/)
- [v2 raw evaluation output](eval/results/v2/raw/)
- [v1 raw evaluation output](eval/results/v1/raw/)

## Security boundaries

MCPProof has deliberately narrow guarantees.

- Secret detection matches registered literal values. Encoded, transformed, paraphrased and unregistered values are outside its coverage.
- Policy decisions inspect `tools/call` names and arguments, `initialize`/`server/discover` and `tools/list` responses, and the documented text fields of resources, prompts, sampling/elicitation and MRTR `input_required`/`inputResponses`. Non-text content, resource blobs, notifications and unlisted fields are not inspected.
- Extracted content messages do not use the tool table or defaults; I4, I2 and CEL rules apply, content is never rewritten, and rule approval/redaction requests fail closed as deny.
- The trust watermark tracks session exposure, not semantic dataflow through model-generated content.
- Local approval records the approval method, not the identity of the person approving.
- A local signing key can sign rewritten history. External checkpoints are needed to detect rollback or truncation.
- Redaction applies only to registered literal values in outbound tool names, arguments and MRTR `inputResponses` on eligible I2 calls.
- CEL rules operate on normalized facts. Policy compilation errors reject the policy; runtime errors fail closed.
- Audit-only commands and plain pass-through mode do not enforce policy. `wrap --observe` records decisions but never blocks.
- Malformed or unparseable JSON-RPC frames fail closed in enforce mode instead of being forwarded; observe mode still forwards.
- One live `wrap` process owns a state directory at a time through `state.lock`; stale locks are not silently stolen. HTTP mode optionally requires a Bearer token (`--http-token` / `MCPPROOF_HTTP_TOKEN`), forks gates per legacy `Mcp-Session-Id` session or per stateless 2026-07-28 `_meta` clientInfo, and is not per-user authentication (clients presenting the same clientInfo share state).
- Decision logs fail closed at 8 MiB per line / 64 MiB per file with no automatic rotation; archive or rotate state directories for long-running deployments. Registered values are checked in argument/content values and JSON object keys (with generic `<key>` paths).
- The OpenCode guard plugin is defense in depth for known literal secrets, shell env stripping, and heuristic skill-policy capability enforcement, not a sandbox or semantic DLP; it does not verify pack signatures itself.

Full details: [Threat Model](docs/THREAT_MODEL.md).

## Development

**Run the Go tests**

```bash
go test ./...
```

**Run with the race detector**

```bash
go test -race ./...
```

**Run static analysis**

```bash
go vet ./...
```

**Validate schemas**

```bash
python scripts/validate_schemas.py
```

**Run fixture smoke tests**

```bash
python scripts/fixture_smoke.py
```

**Test the AuditScan adapter**

```bash
python adapters/auditscan/test_adapter.py
```

**Test the OpenCode plugin**

```bash
cd integrations/opencode-plugin && npm test
```

Schema validation requires Python `jsonschema`. Fixture smoke tests require Python 3.10+ and Node 20.

CI also runs formatting checks, `go vet`, `staticcheck`, `deadcode`, CodeQL, `govulncheck`, the evaluation corpus and a short fuzz smoke test for the frame decoder.

## Documentation

| Document | Purpose |
|---|---|
| [CLI.md](docs/CLI.md) | Commands, flags and configuration |
| [FACTS.md](docs/FACTS.md) | Fact extraction and decision semantics |
| [THESIS.md](docs/THESIS.md) | Design rationale and guarantees |
| [THREAT_MODEL.md](docs/THREAT_MODEL.md) | Security boundaries and assumptions |
| [RELATED_WORK.md](docs/RELATED_WORK.md) | Prior art and scope |
| [Architecture decisions](docs/adr/) | Architecture decision records |
| [REVIEW_PACKET.md](docs/REVIEW_PACKET.md) | Independent review instructions |
| [Schemas](schemas/README.md) | Draft v1 contracts |
| [Fixtures](fixtures/README.md) | Reference servers and policies |
| [RESULTS.md](RESULTS.md) | Evaluation results |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution guidelines |
| [CREDITS.md](CREDITS.md) | Contributors and roles |
| [SECURITY.md](SECURITY.md) | Vulnerability reporting |
| [Policy pack and AuditScan API](docs/AUDITSCAN_API.md) | Live wire contract, signing, authenticated inspect archives and jobs, exact packs, fixtures |

## Contributing

Focused pull requests are welcome.

Open an issue before changing policy semantics, schemas, receipt formats or security guarantees.

Report vulnerabilities through GitHub private vulnerability reporting, not public issues.

## Contributors

See [CREDITS.md](CREDITS.md). Mukul Kumar ([@mukul-kumar-mishra](https://github.com/mukul-kumar-mishra)) is the contributing architect and backend engineer.

## License

[Apache-2.0](https://github.com/auditscan-sh/mcpproof/blob/main/LICENSE). Copyright 2026 [AuditScan.sh](https://auditscan.sh/)
