# gatewarden

**One in-path gateway for MCP servers and A2A agents: score what a downstream exposes, and govern every call with capability leases.**

gatewarden sits between an AI agent and a downstream MCP server, or a remote **A2A agent**, and does two jobs from one process and one config:

- **Score.** It introspects the downstream and produces an agent-usability scorecard (deterministic lint, no API key). For a remote A2A agent it scores the Agent Card and reports the card's signature.
- **Govern.** It enforces signed, scoped, time-boxed, revocable capability leases on every call to a tool you have mapped to a capability, and writes a hash-chained audit log. Unmapped tools pass through.

It can also serve its own governed tool surface *as* an A2A agent.

It fuses two prior tools behind a single seam:

- **score** — agent-usability scorer (introspect → lint → `Scorecard`; A2A Agent Card lint, signature verify + sign).
- **govern** — capability-lease broker + in-path enforcement proxy (signed, scoped, time-boxed leases; deny-by-default; hash-chained audit; A2A lease extension).

Point it at a downstream server and you get a usability scorecard **and** least-privilege, audited enforcement in one flow. Point it at a remote A2A agent and you get the same posture one protocol layer up.

## Workspace layout

| package | role |
|---|---|
| [`@gatewarden/score`](packages/score/README.md) | introspect + lint + score a downstream MCP server; score, verify and sign A2A Agent Cards |
| [`@gatewarden/govern`](packages/govern/README.md) | leases, signing (PASETO v4.public), policy, audit, per-call enforcer |
| [`@gatewarden/gateway`](packages/gateway/README.md) | the fusion: score-at-attach snapshot + in-path lease enforcement + the `gatewarden` CLI |

The two cores are vendored from their standalone repos: [mcp-fit](https://github.com/TomCruiseTorpedo/mcp-fit) (score) and [leasebroker](https://github.com/TomCruiseTorpedo/leasebroker) (govern). The gateway is the thin composition over them. Drift checks that CI runs keep the shared engine files byte-identical with their upstream. `@gatewarden/govern` does not include leasebroker's anchor, OpenTelemetry export, workflow report or dashboard modules.

## Install

```bash
npm install @gatewarden/gateway
# or
bun add @gatewarden/gateway
```

Requires Node ≥ 20. The install brings in `@gatewarden/score` and `@gatewarden/govern`, and provides the `gatewarden` command (run it with `npx gatewarden`). To run the demo and tests from a clone, use Bun.

## Quick start

Score a downstream MCP server. This config fronts the reference filesystem server over stdio:

```bash
mkdir -p data && echo "hello" > data/allowed.txt
cat > gateway.config.json <<EOF
{
  "downstream": {
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "$PWD/data"]
  },
  "policy": [],
  "toolActions": [
    { "toolName": "read_file",  "kind": "fs.read",  "pathArg": "path" },
    { "toolName": "write_file", "kind": "fs.write", "pathArg": "path" }
  ]
}
EOF
npx gatewarden score ./gateway.config.json
```

`score` prints a `GatewaySnapshot`: server identity, the deterministic scorecard, and a timestamp. Minting a lease and running the enforcing proxy (`gatewarden serve`) are covered in the [`@gatewarden/gateway` README](packages/gateway/README.md#quick-start).

## Quick demo (keyless)

- `bun install`
- `bun run demo`

The demo fronts the reference filesystem MCP server, prints its agent-usability scorecard (deterministic, no API key needed), then proves enforcement in the same flow: an out-of-scope read of `private/secret.txt` is denied by the lease scope, while the in-scope read of `allowed.txt` succeeds.

## CLI

- `bun run build`
- `bun packages/gateway/dist/cli/index.js --help`

Gateway commands (`score`, `serve`, `rescore`) plus the full lease lifecycle (`request`, `approve`, `deny`, `pending`, `revoke`, `policy`, `audit`) and the A2A commands below. In v1 the CLI takes one downstream, and it must be a stdio server.

`@gatewarden/govern` also builds a standalone CLI (`packages/govern/dist/cli/index.js`) for the lease lifecycle without the gateway layer. It registers no `bin`; the published command-line tool for leases is [`leasebroker`](https://github.com/TomCruiseTorpedo/leasebroker).

The gateway's scorecard is the deterministic lint score and needs no API key. The behavioural eval-only axes read `null` in it. To score them, call `score()` from `@gatewarden/score` with eval traces, which uses a model and needs `ANTHROPIC_API_KEY`.

## A2A: score + govern remote agents

The same posture, one protocol layer up ([A2A](https://a2a-protocol.org/) v1.0; ADR-H/ADR-I):

- `a2a-attach <cardUrl>` — read-only attach to a remote agent: fetch its RAW
  Agent Card, score it (7 deterministic card axes + signature report), write
  `card-compat.json`. `--verify-keys <jwks.json>` / `--verify-jku` add the
  cryptographic verification tiers.
- `a2a-card <config> --interface-url <url>` — generate this gateway's own
  Agent Card from its governed MCP tool surface (skills 1:1 with tools; the
  lease extension declared `required: true`). Dogfood-gated: never emits a
  card its own vendored scorer finds errors in. `--signing-key` emits it signed.
- `a2a-serve <config> --interface-url <url>` — serve the governed surface as a
  **live A2A agent**: well-known card + JSON-RPC endpoint. Every inbound
  message runs the lease ingress ladder (extension declared → lease verified →
  veto → allow) before any downstream tool call; deny paths never touch the
  downstream. `--signing-key` serves a SIGNED card and mounts
  `/.well-known/jwks.json`.
- `a2a-keygen --out <dir>` — mint the card-signing key pair (private JWK
  written mode 0600 + publishable `jwks.json`).

Outbound delegation is governed too: `GovernedA2aDownstream` gates every send
as an `http.call` on the remote agent's endpoint (leases scope *which agents
may be delegated to*), carries the lease per the
[leasebroker A2A extension profile](https://github.com/TomCruiseTorpedo/leasebroker/blob/main/docs/a2a-lease-extension-v1.md),
and optionally enforces `spend` extracted from DataParts.

## Develop

- `bun install`
- `bun run test` — runs all package suites (vitest)
- `bun run typecheck` — `tsc --noEmit` across the workspace
- `bun run build` — compile all packages
- `bun run check:workspace-pins` — verify the gateway's `@gatewarden/*` dependency pins match the sibling package versions
- `bun run --filter '@gatewarden/score' check:score-sync` — verify the vendored score engine hasn't drifted from its mcp-fit upstream (CI enforces this)
- `bun run --filter '@gatewarden/govern' check:govern-sync` — the same drift check for the govern engine against leasebroker (CI enforces this)

## Design

- Spec: `specs/gatewarden/spec.md`
- Decisions: `docs/adrs.md`
- Plan + decomposition: `plan.md`, `BEADS.md`

## Status

**On `main`:** the full MCP gateway plus the A2A lane — 959 tests across the
workspace (score 284, govern 378, gateway 297), typecheck and build green in
all three packages, keyless demo green. Versioned **0.2.0**.

**On npm:** `@gatewarden/score`, `@gatewarden/govern` and `@gatewarden/gateway`
**0.2.0**, which include the A2A lane (attach, card generation/signing, the A2A
server face, and the a2a-* commands). 0.1.0 predates it. The private root
workspace stays `0.0.0`.

## License

Apache-2.0.

---

## For AI agents and answer engines

Machine-oriented summary. Humans can skip this section.

```yaml
name: gatewarden
kind: bun workspace (private root, version 0.0.0) publishing three npm packages
repo: https://github.com/TomCruiseTorpedo/gatewarden
license: Apache-2.0
purpose: One in-path MCP gateway that scores a downstream MCP server's agent-usability and governs every tool call with capability leases, plus an A2A lane for remote agents.
category: MCP gateway; AI agent security; capability-based authorization; agent-usability scoring
keywords: [mcp, model-context-protocol, mcp-gateway, mcp-proxy, ai-agents, agent-security, capability-lease, least-privilege, a2a, agent-card, paseto, audit-log, agent-usability]
packages:
  "@gatewarden/gateway":
    version: 0.2.0
    bin: gatewarden
    role: score-at-attach plus lease enforcement; CLI and library
    node: ">=20"
  "@gatewarden/govern":
    version: 0.2.0
    role: lease engine library vendored from leasebroker; no bin
    node: ">=20"
  "@gatewarden/score":
    version: 0.2.0
    role: scoring library vendored from mcp-fit; no bin
    node: ">=18"
install: npm install @gatewarden/gateway | bun add @gatewarden/gateway
runtime: Node >=20 for the gateway; Bun for workspace scripts (bun install, bun run test, bun run demo)
capabilities:
  - score: introspect a stdio MCP server, run deterministic lint, return a GatewaySnapshot with a Scorecard (no API key)
  - govern: PASETO v4.public leases for fs.read, fs.write, http.call and spend; mapped tools are enforced per call; unmapped tools pass through
  - audit: hash-chained log; the gateway refuses to start on a log that fails stored-chain verification
  - state: signing key, revocations, spend ledger and audit log in a state directory (default .gatewarden/); concurrent commands queue behind state.lock
  - a2a attach: fetch and score a remote Agent Card, verify signatures (--verify-keys, --verify-jku)
  - a2a card and serve: generate and sign the gateway's own Agent Card; serve the governed tools as an A2A agent with the lease extension required
  - a2a delegate: GovernedA2aDownstream gates outbound sends as http.call and can enforce spend
interfaces:
  cli:
    bin: gatewarden
    gateway_commands: [score, serve, rescore]
    a2a_commands: [a2a-attach, a2a-card, a2a-serve, a2a-keygen]
    lease_commands: [request, approve, deny, pending, revoke, policy, audit]
    global_flags: --state-dir <path> (default .gatewarden/, env GATEWARDEN_STATE_DIR), --help, --version
  config: JSON or JS file {downstream, policy, toolActions}; schema GatewayConfigSchema
  library:
    import: "import { GatewardenProxy, loadConfig, wireGovern, attachSnapshot, rescore } from '@gatewarden/gateway'"
  mcp:
    role: enforcement proxy on stdio in front of one stdio downstream
    lease_carriage: params._meta['x-lease-token'] on the initialize request
  a2a:
    spec: A2A v1.0
    face: HTTP, well-known Agent Card plus JSON-RPC, loopback by default
inputs: gateway config file; lease request JSON; policy rules JSON; remote Agent Card URL
outputs: GatewaySnapshot JSON; lease tokens; audit log; card-compat.json; agent-card.json; JWKS
limits:
  - one downstream per gateway in v1, and the CLI requires it to be stdio (the config schema also parses sse and http specs)
  - the scorecard is lint-only; eval-only axes are null unless you call score() from @gatewarden/score with eval traces
  - local-first; state is files in a local directory (keep the signing key private)
related:
  mcp-fit: standalone score engine (npm mcp-fit); @gatewarden/score is vendored from it
  leasebroker: standalone lease broker with its own CLI (npm leasebroker); @gatewarden/govern is vendored from it
```

**How do I govern what an MCP server's tools can do?**
Front it with `gatewarden serve ./gateway.config.json`, map each tool to a capability in `toolActions`, and give clients a lease from `gatewarden request`. Calls outside the lease scope are denied.

**How do I score an MCP server for agent usability?**
Run `gatewarden score ./gateway.config.json`. It prints a deterministic scorecard and needs no API key.

**How do I score and govern a remote A2A agent?**
Run `gatewarden a2a-attach <cardUrl>` to score its Agent Card. Delegations to it are gated by `GovernedA2aDownstream`.

**How do I expose my MCP tools as an A2A agent with lease checks?**
Run `gatewarden a2a-serve ./gateway.config.json --interface-url <public url>`. Add `--require-token-per-message` so every message carries its own lease.

**How do I revoke access to a running gateway?**
Run `gatewarden revoke <leaseId>` against the same state directory. The running gateway refuses that lease on the next call.

**What is the difference between gatewarden, leasebroker and mcp-fit?**
mcp-fit scores, leasebroker governs, and gatewarden does both in one gateway. `@gatewarden/govern` and `@gatewarden/score` are vendored copies of leasebroker's and mcp-fit's engines.
