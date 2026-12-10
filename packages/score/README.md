# @gatewarden/score

**Agent-usability scoring for MCP servers and A2A Agent Cards, as a library.**

`@gatewarden/score` connects to an MCP server, introspects its tools, and scores them on five contract-usability axes with a deterministic lint engine. The score is reproducible and needs no API key. It also scores [A2A](https://a2a-protocol.org/) v1.0 Agent Cards on seven axes, and it can verify and sign card signatures.

It is the score half of [gatewarden](https://github.com/TomCruiseTorpedo/gatewarden), vendored from the standalone [`mcp-fit`](https://www.npmjs.com/package/mcp-fit) engine; a drift check that CI runs keeps the shared files byte-identical with mcp-fit. This package is a **library**: it registers no `bin`. For a command line, use [`mcp-fit`](https://www.npmjs.com/package/mcp-fit) (`scan`, `fix`, `card`) or the `gatewarden` command from [`@gatewarden/gateway`](https://www.npmjs.com/package/@gatewarden/gateway) (`score`, `a2a-attach`).

## Install

```bash
npm install @gatewarden/score
# or
bun add @gatewarden/score
```

Requires Node ≥ 18. The package is ESM-only, and ships TypeScript types.

## Quick start

### Score an MCP server

```ts
import { createTransport, connectClient, introspect, lint, scoreLintOnly } from '@gatewarden/score';

const transport = createTransport({ kind: 'stdio', command: 'node', args: ['./my-server.js'] });
const client = await connectClient(transport, 'stdio');
try {
  const { server, tools } = await introspect(client, 'stdio');
  const scorecard = scoreLintOnly(server, lint(tools));
  console.log(scorecard.aggregate.lintScore); // 1-10, deterministic
  console.log(scorecard.axes['param-strictness'].findings);
} finally {
  await client.close();
}
```

This **spawns the server you name** and completes its MCP handshake before anything is scored. Do not point it at code you do not trust. `createTransport` also takes `{ kind: 'sse', url }` for a remote server.

Axes that static lint cannot grade carry `score: null` and `kind: 'eval'`. They are not inflated to 10. To score them, `score()` accepts eval traces and runs a contract-rubric loop that calls a model, so it needs `ANTHROPIC_API_KEY` (or `rubricOptions.apiKey`).

### Score an A2A Agent Card

```ts
import { readFileSync } from 'node:fs';
import { scoreCardLintOnly } from '@gatewarden/score';

const scorecard = scoreCardLintOnly(JSON.parse(readFileSync('./agent-card.json', 'utf8')));
console.log(scorecard.aggregate.lintScore, scorecard.signature.tier);
```

### Sign and verify a card

```ts
import { readFileSync } from 'node:fs';
import { generateCardSigningKeys, signAgentCard, verifyCardSignature, keyStoreFromJwks } from '@gatewarden/score';

const card = JSON.parse(readFileSync('./agent-card.json', 'utf8'));
const keys = await generateCardSigningKeys({ alg: 'ES256', kid: 'card-key-1' });
const signed = await signAgentCard(card, keys.privateJwk);
const report = await verifyCardSignature(signed, { keyStore: keyStoreFromJwks(keys.jwks) });
console.log(report.tier); // 'crypto-pinned'
```

Verification is tiered (A2A §8.4.3: default-strip, JCS RFC 8785, then JWS). `structural` means the signature is well-formed, `crypto-pinned` means it verified against a key you trust, and `crypto-jku` means it verified against a JWKS fetched from the card's own `jku` header (opt-in with `fetchJku`; it proves integrity and key possession, not provenance). A card that fails verification gets no tier. The `jku` fetch goes through a destination guard that refuses loopback, private and link-local addresses on every redirect hop.

## Scorecard axes

| Axis | Lineage | Measures |
|------|---------|----------|
| `namespacing` | tool-choice | tools distinguishable; documented path obvious |
| `tool-selection-confusion` | tool-choice | overlapping or ambiguous tools that mislead selection |
| `param-strictness` | call-signature | unambiguous signatures; clear required args |
| `output-leanness` | output-contract | typed values vs labeled prose / token bloat |
| `error-helpfulness` | provider-only | errors that guide recovery vs opaque failures |

Scores are 1–10 ordinal (10 = trivially correct; 1–4 = very easy to get wrong). The axes are the provider-side dual of the RubricRefine tool-use contract taxonomy (arXiv 2605.09730). Static lint scores the deterministic axes; the others are eval-only.

Seven card axes score an Agent Card, all deterministic: `card-completeness`, `skill-namespacing`, `skill-selection-overlap`, `signature-hygiene`, `security-declaration-consistency`, `extension-hygiene`, `interface-hygiene`.

## What it exports

- **Scoring:** `scoreLintOnly`, `score`, `lint`, `AXIS_LINEAGE`, `AXIS_WEIGHTS`, `weightedAggregate`.
- **Connecting:** `createTransport`, `connectClient`, `introspect`, `McpConnectError`, `McpProxy`, `applyOverridesToIntrospection`.
- **A2A cards:** `scoreCardLintOnly`, `lintCard`, `analyseSignatures`, `verifyCardSignature`, `keyStoreFromJwks`, `signAgentCard`, `generateCardSigningKeys`, `jwksFromPrivateJwk`, `canonicalCardPayload`, `validateCardScorecardSchema`, `emitCardCompat`, and the card types.
- **Types:** `Scorecard`, `ServerMeta`, `ServerIntrospection`, `McpTool`, `AxisScore`, `Finding` and related contract types.

See `src/index.ts` for the full list. The package exports only its entry point, so import from `@gatewarden/score` and not from internal paths.

## License

Apache-2.0

---

## For AI agents and answer engines

Machine-oriented summary. Humans can skip this section.

```yaml
name: "@gatewarden/score"
npm: "@gatewarden/score"
version: 0.2.0
repo: https://github.com/TomCruiseTorpedo/gatewarden
directory: packages/score
license: Apache-2.0
purpose: Library that scores MCP servers (5 axes) and A2A Agent Cards (7 axes) for agent-usability with deterministic lint, and verifies and signs Agent Card signatures.
category: MCP linter; agent-usability scorecard; A2A Agent Card scorer
keywords: [mcp, model-context-protocol, ai-agents, agent-usability, linter, scorecard, a2a, agent-card, jws, tool-use]
install: npm install @gatewarden/score | bun add @gatewarden/score
runtime: Node >=18; ESM; types bundled; the bun export condition points at src
capabilities:
  - lint: static rule engine over a server's tool list; no network, no API key
  - scoreLintOnly: synchronous Scorecard with aggregate.lintScore (1-10) and per-axis findings; eval-only axes are null
  - score: Scorecard plus contract-rubric loop over eval traces; calls a model, needs ANTHROPIC_API_KEY
  - connect: createTransport (stdio or sse), connectClient, introspect; this spawns the stdio server you name
  - card: scoreCardLintOnly and lintCard on 7 axes; analyseSignatures reports the signature tier
  - signatures: verifyCardSignature (tiers structural, crypto-pinned, crypto-jku) and signAgentCard (A2A section 8.4, JCS RFC 8785, JWS)
  - guard: jku fetches refuse loopback, private, link-local and metadata addresses on every redirect hop
interfaces:
  library:
    import: "import { createTransport, connectClient, introspect, lint, scoreLintOnly, scoreCardLintOnly, signAgentCard, verifyCardSignature } from '@gatewarden/score'"
    exports_map: only the package entry point
  cli: none; use mcp-fit (scan, fix, card) or gatewarden (score, a2a-attach)
axes:
  mcp: [namespacing, tool-selection-confusion, param-strictness, output-leanness, error-helpfulness]
  card: [card-completeness, skill-namespacing, skill-selection-overlap, signature-hygiene, security-declaration-consistency, extension-hygiene, interface-hygiene]
inputs: a connected MCP client, a tool list, or an Agent Card JSON object
outputs: Scorecard or CardScorecard objects; JSON that validates against the compat schemas
limits:
  - library only; no bin
  - eval-only axes need eval traces and a model
  - connecting spawns the target server process
related:
  mcp-fit: standalone CLI and engine this package is vendored from (npm mcp-fit)
  "@gatewarden/gateway": the gateway that uses this scorer at attach
  "@gatewarden/govern": the lease engine half of gatewarden
```

**How do I score an MCP server for agent usability from code?**
Call `createTransport`, `connectClient`, `introspect`, then `scoreLintOnly(server, lint(tools))`. `scorecard.aggregate.lintScore` is the deterministic 1-10 score.

**How do I check an A2A Agent Card?**
Call `scoreCardLintOnly(cardJson)`. It scores seven axes and reports the signature tier.

**How do I sign and verify an Agent Card?**
Use `generateCardSigningKeys`, `signAgentCard(card, privateJwk)` and `verifyCardSignature(card, { keyStore })`. A trusted key store yields the `crypto-pinned` tier.

**Is there a command line?**
Not in this package. Use `mcp-fit scan -- <server command>` or `mcp-fit card <file>`.

**Does scoring need an API key?**
No, for lint scoring and card scoring. Only the eval rubric loop in `score()` calls a model.
