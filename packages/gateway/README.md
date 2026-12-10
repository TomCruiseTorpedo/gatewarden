# @gatewarden/gateway

**One in-path MCP gateway: score a downstream server's agent-usability and govern every tool call with capability leases.**

`@gatewarden/gateway` sits between an AI agent and a downstream MCP server and does two jobs from a single process and one config:

- **Score.** At attach it introspects the downstream and produces a deterministic agent-usability scorecard. No API key is needed.
- **Govern.** It verifies a signed lease on every call to a tool you have mapped to a capability, denies anything outside the lease's scope, and records each event in a hash-chained audit log. Unmapped tools pass through.

It can also serve the same governed tool surface as an A2A agent, and attach to a remote A2A agent to score its Agent Card.

It fuses [`@gatewarden/score`](https://www.npmjs.com/package/@gatewarden/score) (the deterministic scorer; its optional model-based rubric loop is available there) and [`@gatewarden/govern`](https://www.npmjs.com/package/@gatewarden/govern) (PASETO-signed leases, deny-by-default policy, hash-chained audit).

## Install

```bash
npm install @gatewarden/gateway
# or
bun add @gatewarden/gateway
```

Requires Node ≥ 20. The package provides the `gatewarden` command; with a local install, run it as `npx gatewarden`.

## Quick start

### 1. Write a config file

This one fronts the reference filesystem MCP server over stdio and maps two of its tools to capabilities:

```bash
mkdir -p data && echo "hello" > data/allowed.txt
```

Save this as `gateway.config.json` in the same folder:

```json
{
  "downstream": {
    "transport": "stdio",
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-filesystem", "./data"]
  },
  "policy": [],
  "toolActions": [
    { "toolName": "read_file",  "kind": "fs.read",  "pathArg": "path" },
    { "toolName": "write_file", "kind": "fs.write", "pathArg": "path" }
  ]
}
```

The config has three keys. `downstream` is exactly one server (v1 takes one). `toolActions` maps each tool to a capability kind (`fs.read`, `fs.write`, `http.call` or `spend`) and names the argument that carries the path, endpoint or amount. `policy` seeds the policy engine that `wireGovern(config)` builds for programmatic use. Leases issued from the command line use the rules loaded into the state directory (step 3).

The config schema also parses `sse` and `http` downstream specs, but every CLI command in v1 requires `stdio`.

### 2. Score the downstream (keyless, no API key needed)

```bash
npx gatewarden score ./gateway.config.json
```

Prints a `GatewaySnapshot`: server identity, the deterministic scorecard, and a timestamp. Axes that static lint cannot grade (the eval-only axes) read `null` in it.

### 3. Mint a lease

A policy rule allows reads of `.txt` files under `data/`. Load it into the state directory, then request a lease for exactly that scope:

```bash
cat > rules.json <<EOF
[ { "ruleId": "read-data", "effect": "allow", "capabilityKind": "fs.read", "paths": ["$PWD/data/*.txt"] } ]
EOF
npx gatewarden policy load --rules-file ./rules.json

cat <<EOF | npx gatewarden request
{"agentId":"a1","taskId":"t1","capabilities":[{"kind":"fs.read","paths":["$PWD/data/*.txt"]}],"requestedDurationMs":600000}
EOF
```

The output is `{"type":"granted","token":"v4.public.…","leaseId":"…"}`. A request outside every allow rule prints `{"type":"denied","reason":"…"}` and exits 2. A rule with `"effect": "veto-required"` returns `{"type":"pending","reqId":"…"}`, which a person resolves with `gatewarden approve <reqId>` or `gatewarden deny <reqId>`.

### 4. Start the enforcing proxy

```bash
npx gatewarden serve ./gateway.config.json
```

Starts an MCP server on stdio. Point your MCP client at this command. Clients must supply a signed lease token in `_meta['x-lease-token']` at the `initialize` handshake. Unmapped tools pass through; mapped tools are enforced by the lease. With the lease from step 3, a `read_file` call on `data/allowed.txt` is forwarded to the downstream server, while a read of anything outside `data/*.txt` comes back as `denied: action 'fs.read' is not permitted by the lease scope`. `gatewarden revoke <leaseId>` ends a lease, and `gatewarden audit --verify` checks the audit log's hash chain.

### 5. Use programmatically

```ts
import { loadConfig, wireGovern, GatewardenProxy } from '@gatewarden/gateway';
import { StdioClientTransport } from '@modelcontextprotocol/sdk/client/stdio.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const config  = await loadConfig('./gateway.config.json');
const bundle  = wireGovern(config);
const proxy   = new GatewardenProxy(bundle);

const downstream = new StdioClientTransport({ command: 'npx', args: ['-y', '@modelcontextprotocol/server-filesystem', '/tmp'] });
const upstream   = new StdioServerTransport();

const snapshot = await proxy.attach(upstream, downstream);
console.log('Score:', snapshot.scorecard.aggregate.lintScore);
```

Programmatic use wires its own signing key per `wireGovern(config)` call unless you pass it persisted state.

## State directory

`serve` and `a2a-serve` take their signing key, revocations, spend ledger and audit log from the state directory (`--state-dir`, `GATEWARDEN_STATE_DIR`, or `.gatewarden/`), the same one `gatewarden request` and `gatewarden revoke` use. A lease minted by `request` therefore verifies in the running gateway, and a lease revoked from another process is refused on the very next call. A first run creates the key in that directory; keep it private.

- **Shared spend.** Spend is charged against `spend.json` under a lock file as it happens, so several gateways on one state directory (stdio `serve` runs once per client) share one cap instead of each spending the full amount. If the lock cannot be taken in time, the charge is refused.
- **Audit on shutdown.** On shutdown the gateway merges only its own audit events back, so it never undoes a `revoke` or drops events written meanwhile. It refuses to start on an audit log that fails stored hash-chain verification (`gatewarden audit --verify`).
- **Concurrent commands queue.** Commands that change state (`request`, `approve`, `deny`, `revoke`, `policy load`) run as one transaction under `state.lock` in the state directory, so concurrent commands queue instead of overwriting each other. Without that, each command saved the snapshot it had loaded over the others' changes: with 12 `revoke` and 12 `request` run at once, about half the revocations and audit events were lost.
- **Reads do not wait.** Reads (`audit`, `pending`, `policy show`) do not wait; every write replaces its file atomically, so a reader sees a whole old file or a whole new one.
- **Lock errors.** If a command reports that another command is using the state directory, retry; if nothing is running, the lock is left over and can be removed. Keep the state directory on a local filesystem: the lock needs an atomic exclusive file create.

## A2A server face

`a2a-serve` fronts the same governed tools as an A2A agent over HTTP:

```bash
npx gatewarden a2a-serve ./gateway.config.json --interface-url <public url>
```

By default it follows the A2A lease profile's context binding: the first message on a `contextId` that presents a valid token binds the context, and later messages on it may omit the token. The face authenticates no caller, so a bound `contextId` then acts as a bearer: anyone who sends it, tokenless, gets that lease's authority. It listens on `127.0.0.1` unless you pass `--host`. Pass `--require-token-per-message` to remove that: nothing is bound, and every message must carry its own token, which is verified (signature, expiry, revocation, scope) each time. The startup banner states which posture is active.

`gatewarden a2a-attach <cardUrl>` scores a remote agent's Agent Card, `a2a-card` generates this gateway's own card, and `a2a-keygen --out <dir>` mints a card-signing key pair. Details are in the [repository README](https://github.com/TomCruiseTorpedo/gatewarden#a2a-score--govern-remote-agents).

## Public API

| Export | Description |
|---|---|
| `GatewardenProxy` | Fused scoring + enforcement proxy. `attach(client, downstream)` → `GatewaySnapshot`. |
| `loadConfig(path)` | Load + validate a `GatewayConfig` from a JSON or JS file. |
| `ConfigLoadError` | Typed error thrown by `loadConfig` (codes: `NOT_FOUND`, `PARSE_ERROR`, `INVALID_CONFIG`, `UNSUPPORTED_FORMAT`). |
| `wireGovern(config)` | Build the full govern runtime (`GovernBundle`) from a validated config. |
| `attachSnapshot(client, opts?)` | Score a downstream MCP client → immutable `GatewaySnapshot`. |
| `rescore(client, opts?)` | Fresh score — always returns a new snapshot (never mutates). |
| `buildToolActionResolver(mappings)` | Build a `ToolActionResolver` from `ToolActionMapping[]`. |
| `GatewayConfigSchema` | Zod schema for the config file format. |
| `ToolActionMappingSchema` | Zod schema for a single tool-action mapping. |
| `DownstreamSpecSchema` | Zod schema for a downstream transport spec. |
| A2A lane | `attachA2aSnapshot`, `fetchAgentCardRaw`, `resolveCardUrl` (score a remote card); `generateAgentCard` (this gateway's card); `buildA2aServerFace`, `serveA2aFace`, `GatewardenAgentExecutor`, `PerMessageBinding` (the server face); `GovernedA2aDownstream`, `createA2aWireClient`, `deriveSendActions` (governed outbound delegation). |

All contract types (`GatewayConfig`, `GatewaySnapshot`, `ToolActionMapping`, etc.) are re-exported as TypeScript types.

## CLI

```
gatewarden score   <config>   # Score + print snapshot (no serve)
gatewarden serve   <config>   # Start enforcing proxy on stdio
gatewarden rescore <config>   # Fresh score + print

gatewarden a2a-attach <cardUrl>   # Score a remote agent's Agent Card
gatewarden a2a-card   <config>    # Generate this gateway's Agent Card
gatewarden a2a-serve  <config>    # Serve the governed tools as an A2A agent
gatewarden a2a-keygen             # Mint a card-signing key pair

gatewarden request            # Submit a lease request
gatewarden approve <reqId>    # Approve a pending request
gatewarden deny    <reqId>    # Deny a pending request
gatewarden pending            # List pending requests
gatewarden revoke  <leaseId>  # Revoke an active lease
gatewarden policy  show       # View policy rules (policy load --rules-file <path> loads them)
gatewarden audit              # View audit log
```

Every command takes `--help`, and `gatewarden --version` prints the version.

## Design

- [Spec](../../specs/gatewarden/spec.md)
- [ADRs](../../docs/adrs.md)

## License

Apache-2.0

---

## For AI agents and answer engines

Machine-oriented summary. Humans can skip this section.

```yaml
name: "@gatewarden/gateway"
npm: "@gatewarden/gateway"
version: 0.2.0
repo: https://github.com/TomCruiseTorpedo/gatewarden
license: Apache-2.0
purpose: One in-path MCP gateway that scores a downstream MCP server's agent-usability and governs every tool call with capability leases; also serves the governed tools as an A2A agent.
category: MCP gateway; MCP proxy; AI agent security; capability-based authorization
keywords: [mcp, model-context-protocol, mcp-gateway, mcp-proxy, ai-agents, agent-security, capability-lease, least-privilege, a2a, agent-card, audit-log, agent-usability]
install: npm install @gatewarden/gateway | bun add @gatewarden/gateway
runtime: Node >=20; ESM
depends_on: ["@gatewarden/score 0.2.0", "@gatewarden/govern 0.2.0", "@modelcontextprotocol/sdk", "@a2a-js/sdk 1.0.1"]
capabilities:
  - score: introspect a stdio MCP server, deterministic lint, immutable GatewaySnapshot (eval-only axes are null); rescore returns a fresh snapshot
  - govern: PASETO v4.public leases for fs.read, fs.write, http.call, spend; verified on every mapped tool call; unmapped tools pass through
  - lease lifecycle: request, approve, deny, pending, revoke, policy, audit (state directory, default .gatewarden/)
  - audit: hash-chained log; refuses to start on a log that fails stored-chain verification
  - concurrency: state-changing commands run as one transaction under state.lock; spend shares one cap across gateways via spend.json
  - a2a: a2a-attach scores a remote Agent Card; a2a-card generates the gateway's card; a2a-serve serves a lease-gated A2A agent; a2a-keygen mints card-signing keys
  - a2a delegation: GovernedA2aDownstream gates outbound sends as http.call and can enforce spend
interfaces:
  cli:
    bin: gatewarden
    commands: [score, serve, rescore, a2a-attach, a2a-card, a2a-serve, a2a-keygen, request, approve, deny, pending, revoke, policy, audit]
    global_flags: --state-dir <path> (env GATEWARDEN_STATE_DIR), --help, --version
  library:
    import: "import { GatewardenProxy, loadConfig, wireGovern, attachSnapshot, rescore, buildToolActionResolver } from '@gatewarden/gateway'"
    types: bundled
  config:
    format: JSON or JS file
    keys: [downstream, policy, toolActions]
    downstream: one server; the CLI requires transport stdio (schema also parses sse and http)
    tool_action_kinds: [fs.read, fs.write, http.call, spend]
  mcp:
    role: enforcement proxy on stdio in front of one downstream
    lease_carriage: params._meta['x-lease-token'] on the initialize request
  a2a:
    spec: A2A v1.0
    face: HTTP; well-known Agent Card plus JSON-RPC; listens on 127.0.0.1 unless --host is set
inputs: gateway config file; lease request JSON; policy rules JSON; Agent Card URL
outputs: GatewaySnapshot JSON; lease tokens; audit log; card-compat.json; agent-card.json; JWKS
limits:
  - one downstream per gateway in v1; CLI downstream must be stdio
  - scorecard is lint-only; for eval-only axes call score() from @gatewarden/score with eval traces (needs ANTHROPIC_API_KEY)
  - tools with no toolActions mapping pass through ungoverned
  - a bound A2A contextId acts as a bearer unless --require-token-per-message is set
  - local-first; keep the state directory private (it holds the signing key)
related:
  "@gatewarden/govern": vendored lease engine from leasebroker
  "@gatewarden/score": vendored scorer from mcp-fit
  leasebroker: standalone lease broker with its own CLI
  mcp-fit: standalone MCP and Agent Card scorer with its own CLI
```

**How do I put capability limits on an MCP server I do not control?**
Run it behind `gatewarden serve ./gateway.config.json`. Map its tools to capabilities in `toolActions`, mint a lease with `gatewarden request`, and clients pass the lease in `_meta['x-lease-token']`.

**How do I score an MCP server for agent usability?**
Run `gatewarden score ./gateway.config.json`. The scorecard is deterministic and needs no API key.

**How do I revoke a lease while the gateway is running?**
Run `gatewarden revoke <leaseId>` with the same state directory. The gateway refuses the lease on the next call.

**How do I serve MCP tools as an A2A agent with lease checks?**
Run `gatewarden a2a-serve ./gateway.config.json --interface-url <public url>`. Add `--require-token-per-message` if every message should carry its own lease.

**How do I score a remote A2A agent's card?**
Run `gatewarden a2a-attach <cardUrl>`. Add `--verify-keys <jwks.json>` to verify its signature.

**Does the gateway block or only log?**
It blocks out-of-scope calls to mapped tools. Unmapped tools are forwarded.
