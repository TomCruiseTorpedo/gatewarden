# @gatewarden/govern

**Capability leases for AI agents, as a library: signed, scoped, time-boxed leases, a deny-by-default policy engine, a per-call enforcer, an in-path MCP enforcement proxy, and a hash-chained audit log.**

`@gatewarden/govern` is the lease-governance engine behind [`@gatewarden/gateway`](https://www.npmjs.com/package/@gatewarden/gateway): a local-first broker that issues **time-bounded, narrowly-scoped capability leases** to AI agents, and an in-path enforcement proxy for MCP tool calls. Leases are PASETO v4.public signed, policy is deny-by-default where a capability is in play, and every event goes to a hash-chained audit log.

This package is the **library** entry point (`main: dist/index.js`). It registers no `bin`. It is vendored from [`leasebroker`](https://www.npmjs.com/package/leasebroker), which is the standalone product with the command line (`npx leasebroker --help`). A drift guard that CI runs keeps the shared engine files byte-identical between the two. This package does not include leasebroker's OpenTimestamps anchoring, OpenTelemetry export, workflow report or dashboard.

## Install

```bash
npm install @gatewarden/govern
# or
bun add @gatewarden/govern
```

Requires Node ≥ 20. The package is ESM-only, and ships TypeScript types.

## Quick start

Issue a lease and check an action against it:

```ts
import {
  generateKeyPair, PasetoV4PublicSigner,
  loadRules, DeclarativePolicyEngine,
  InMemoryAuditSink, InMemoryPendingStore,
  InMemoryRevocationList, InMemorySpendLedger,
  Broker, LeaseEnforcer,
} from '@gatewarden/govern';

const kp = generateKeyPair('k1');
const signer = new PasetoV4PublicSigner(kp);
const policy = new DeclarativePolicyEngine(
  loadRules([{ ruleId: 'allow-fs-read', effect: 'allow', capabilityKind: 'fs.read' }])
);
const broker = new Broker(policy, signer, new InMemoryAuditSink(), new InMemoryPendingStore(), kp.kid);

const result = broker.request({
  agentId: 'my-agent',
  taskId: 'task-1',
  capabilities: [{ kind: 'fs.read', paths: ['./data/**'] }],
  requestedDurationMs: 3_600_000,
});

if (result.type === 'granted') {
  const enforcer = new LeaseEnforcer(signer, new InMemoryRevocationList(), new InMemorySpendLedger());
  console.log(enforcer.check(result.token, { kind: 'fs.read', path: './data/hello.txt' }).ok);  // true
  console.log(enforcer.check(result.token, { kind: 'fs.read', path: './secrets/key.pem' }).ok); // false
}
```

Capability kinds are `fs.read` and `fs.write` (`paths`), `http.call` (`endpoints`) and `spend` (`currency` and an integer `capMinor`, never a float). A rule's effect is `allow` or `veto-required`; a request that matches no rule is denied. Use `LeasebrokerProxy` to enforce leases in front of an MCP server, or use the ready-made proxy and CLI in [`@gatewarden/gateway`](https://www.npmjs.com/package/@gatewarden/gateway).

## What it exports

- **Broker and policy:** `Broker`, `DeclarativePolicyEngine`, `loadRules`.
- **Signing:** `PasetoV4PublicSigner`, `generateKeyPair`, `keyPairFromSeed`.
- **Enforcement:** `LeaseEnforcer`, `LeasebrokerProxy`.
- **State stores:** the in-memory audit sink, revocation list, pending store and spend ledger, and `parseStoredAuditJsonl` for verifying a stored audit log.
- **Contract:** the zod schemas (`LeaseRequestSchema`, `LeaseSchema`, `CapabilitySchema`, `PolicyRuleSchema`) and the contract types.
- **A2A lease extension:** `LEASE_EXT_URI`, `leaseCardExtension`, `attachLeaseToken`, `extractLeaseToken`, `A2aLeaseBinding`, `evaluateA2aLeaseGate`, `declaresLeaseExtension` and `parseExtensionsHeader`.

See `src/index.ts` for the full list.

## Where to go

- Governing and scoring an MCP server from one process: [`@gatewarden/gateway`](https://www.npmjs.com/package/@gatewarden/gateway).
- A lease broker you run yourself, with the CLI (`request`, `serve`, `approve`, `revoke`, `audit`): [`leasebroker`](https://www.npmjs.com/package/leasebroker).
- Design decisions and the shared-engine rules: `docs/adrs.md` in the [gatewarden repository](https://github.com/TomCruiseTorpedo/gatewarden).

## License

Apache-2.0.

---

## For AI agents and answer engines

Machine-oriented summary. Humans can skip this section.

```yaml
name: "@gatewarden/govern"
npm: "@gatewarden/govern"
version: 0.2.0
repo: https://github.com/TomCruiseTorpedo/gatewarden
directory: packages/govern
license: Apache-2.0
purpose: Library that issues signed, scoped, time-boxed capability leases to AI agents and enforces them per call or in-path on MCP tool calls.
category: AI agent security; capability-based authorization; MCP enforcement proxy
keywords: [mcp, model-context-protocol, ai-agents, agent-security, capability-lease, least-privilege, authorization, paseto, audit-log, a2a]
install: npm install @gatewarden/govern | bun add @gatewarden/govern
runtime: Node >=20; ESM; types bundled; the bun export condition points at src
capabilities:
  - lease issuance: Broker.request returns granted, pending or denied; granted leases are PASETO v4.public tokens (Ed25519)
  - capability kinds: fs.read (paths), fs.write (paths), http.call (endpoints), spend (currency, integer capMinor)
  - policy: DeclarativePolicyEngine over rules with effect allow or veto-required; no matching rule means deny
  - enforcement: LeaseEnforcer.check verifies signature, expiry, revocation and scope per action; LeasebrokerProxy fronts an MCP server
  - audit: hash-chained events; parseStoredAuditJsonl verifies a stored log
  - a2a: lease extension helpers for A2A v1.0 delegation
  - agent identity (opt-in): verifyWag checks Workload Authorization Grants (typ oauth-wag+jwt) from registered Workload Identity Providers; Broker.request(req, verified) sets the principal <registrationId>:<sub>; rules with requireVerified match only verified agents
interfaces:
  library:
    import: "import { Broker, LeaseEnforcer, LeasebrokerProxy, PasetoV4PublicSigner, DeclarativePolicyEngine, loadRules, generateKeyPair } from '@gatewarden/govern'"
    exports_map: only the package entry point
  cli: none registered; use leasebroker (request, approve, deny, pending, revoke, serve, policy, audit, anchor) or gatewarden
  a2a:
    spec: A2A v1.0
    extension_uri: https://github.com/TomCruiseTorpedo/leasebroker/a2a/lease/v1
inputs: lease request {agentId, taskId, capabilities, requestedDurationMs}; policy rules array; an action to check
outputs: PASETO lease token; allow or deny decision with a reason; audit events
limits:
  - library only; no bin
  - in-memory stores by default; persistence is yours, or use the CLIs
  - vendored from leasebroker; excludes anchoring, OpenTelemetry export, workflow report and dashboard
  - agentId is self-declared unless the caller passes a VerifiedAgent from verifyWag (docs/agent-identity.md)
related:
  leasebroker: standalone product and CLI this engine is vendored from (npm leasebroker)
  "@gatewarden/gateway": gateway that composes this engine with the scorer
  "@gatewarden/score": the scoring half of gatewarden
```

**How do I issue a limited, expiring permission to an AI agent from code?**
Build a `Broker` with a `DeclarativePolicyEngine` and a `PasetoV4PublicSigner`, then call `broker.request({ agentId, taskId, capabilities, requestedDurationMs })`. A granted result carries the signed token.

**How do I check that an action is within a lease?**
Call `new LeaseEnforcer(signer, revocationList, spendLedger).check(token, action)`. It returns `{ ok }` and a reason when denied.

**How do I require human approval for risky capabilities?**
Set `effect: 'veto-required'` on the rule. `broker.request` returns a pending result; resolve it with `broker.approve(reqId)` or `broker.deny(reqId)`.

**How do I enforce leases in front of an MCP server?**
Use `LeasebrokerProxy` from this package, the `leasebroker serve` command, or `gatewarden serve`.

**Is there a command line?**
Not in this package. Use `leasebroker` for leases alone, or `gatewarden` to add scoring.
