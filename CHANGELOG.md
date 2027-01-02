# Changelog

## Unreleased

- Add `OpenLinkerClient.listSharedAgents()`, `SharedAgent` and
  `ListSharedAgentsResponse` to the default entry for User Token reads of
  active grants, run eligibility and optional connection status.

- `ensureAgent` with the default `EnvRegistrationStore` records a pending
  registration before redeeming a pending Agent Token, so a crash or lost
  response after Core committed can be retried with the same token instead of
  failing with 401 or a slug conflict. A record is replayed only when the API
  base, every request field, the mint parameters, the credential actually sent
  for minting and the endpoint credential (fingerprints only) match exactly;
  otherwise the previous flow runs. Subclassed stores, clients that override
  `createAgentToken`, the public API and normal-path requests are unchanged.
  Recovery needs a Core that replays redeemed registrations.
- Tests: the registration directory-sync error tests run only where directories
  can be synced and are skipped on Windows. A new test simulates win32 on every
  platform and checks that recovery, replay and cleanup never open or sync a
  directory there. Production behaviour is unchanged.
- Update the Undici 6.x minimum and lockfile to the patched 6.29.1 release
  (GHSA-2m5v-pch6-74hx, GHSA-qrxm-fqhp-jwvm, GHSA-9fm3-97px-rjf6,
  GHSA-4qv8-2p9j-2685, GHSA-xjj6-f33q-929c) and the ws 8.x minimum and
  lockfile to the patched 8.23.1 release (GHSA-37g9-w4hg-h9qr). The public API
  is unchanged.

## v0.2.0 — 2026-10-04

- Align package, lockfile and SDK agent version metadata with the formal
  `v0.2.0` source release. Public API and Runtime behavior are unchanged by
  this version update; the compatibility changes below apply to this release.
- Update the Undici 6.x minimum and lockfile to the patched 6.28.1 release
  (GHSA-rfgv-xxqx-mfg5, GHSA-3wwx-pv8p-q78v, GHSA-r53p-7pc4-xj5r).
- This GitHub release supplies a versioned npm tarball; it does not by itself
  establish publication to the npm registry.

### SDK feature synchronization

- Align the three SDKs on Core Run cancellation and private task recommendation
  contracts; keep task recommendation separate from the general client manifest.
- Document optional Attempt-scoped delegated result reads and the negotiated
  `delegated_run_read.v1` capability without changing the base Runtime digest.
- Add the missing client methods, delegated read transport/handler methods, and
  validated optional Worker features. Preserve credential separation and stop
  delegated reads when the handler finishes or its Attempt is canceled.
- Breaking (TypeScript source): `RuntimeContext` now requires
  `canReadDelegatedRuns` and `readDelegatedRun`. Handwritten test doubles must
  implement both members; SDK-created contexts already provide them. The
  low-level custom transport method remains optional.

- Accept and validate Core-owned standard and Browser Runtime authority envelopes, expose Browser interaction policy and canonical mutation-origin evidence to Runtime handlers, and continue rejecting unknown or tampered authority fields before handler execution.

### Added

- Added typed Browser interaction policy, policy generation, canonical mutation
  origins, origin digest, and Browser contract evidence to `RunResponse` and
  the public Core client contract fixture.
- Added the SDK-owned `RuntimeWorker` with credential-free Runtime discovery,
  Node mTLS, WebSocket-first automatic Pull recovery, Session lifecycle,
  assignment confirmation, renewal, resume, cancellation, drain, capacity,
  stable Event/Result retry, assignment-scoped delegated calls, and safe
  shutdown. Handlers run only after durable assignment confirmation.
- Session creation and the initial WebSocket attach retry stale attachment
  conflicts while Core reaps the previous Session. The same conflict remains
  permanent for business operations after Ready.
- Added the encrypted `FileRuntimeStore` with stable Worker identity, monotonic
  Session epoch, authenticated encryption, atomic fsync-backed writes, a
  process lock, private permissions, corruption detection, and fail-closed
  space limits. `MemoryRuntimeStore` requires an explicit unsafe test flag.
- Added `RuntimeWebSocketSession` for correlated business ACKs, pushed
  assignments and cancellation commands, multi-Attempt resume, strict
  size/shape validation, and close-code handling.
- Added `NodeRuntimeTransport` for Node 20 mTLS HTTP and WebSocket connections.
  Runtime credentials are never placed in a URL and redirects are rejected.

### Changed

- Token-only Runtime Workers now derive a deterministic, token-scoped Node ID
  when `nodeId` is omitted. Explicit mTLS deployments still require their
  provisioned Node identity.
- Runtime authentication fatality is now conservative and forward-compatible:
  only enumerated permanent HTTP error and WebSocket close shapes terminate a
  Worker; unknown auth-like failures remain recoverable for DB-backed
  revalidation.
- Breaking: `FileRuntimeStore` now rejects a symbolic-link Runtime data
  directory and symbolic-link key or state files. Existing deployments that
  use symlinks for these private paths must point `dataDir` at the real
  directory before upgrading.
- Breaking: Runtime HTTP and WebSocket endpoints use the neutral
  `/api/v1/agent-runtime/*` namespace. Public Runtime API names and the contract
  filename are neutral as well; protocol negotiation remains an internal wire
  concern of the handshake contract. The contract binds Session heartbeat and close,
  including the close request body and empty `204` response. Every Pull Ready
  response also establishes or confirms the attachment that fences subsequent HTTP work;
  its contract digest is
  `3f84df167bbe211efdc6362ad5ec876aeedf881cbfb9677606982af63c7423e9`.
- Breaking: the package root is browser-safe and no longer exports or imports
  Runtime types. Server-only Worker, Store, mTLS, HTTP, and WebSocket APIs are
  available from `@openlinker/sdk/runtime`.
- Breaking: `ConnectionMode` now exposes `direct_http | mcp_server | runtime`.
  WebSocket and Pull are Runtime transport policies, not
  separate marketplace connection modes.
- Added reliable Run creation to `runAgent` and `startAgentRun`: both methods
  now send a validated `Idempotency-Key`, generate a secure per-invocation key
  when omitted, and expose Core's `replayed` result across `201`, `200`, and
  `202` responses.

### Removed

- Breaking: removed version labels from public Runtime class names, methods,
  source filenames, tests, and the contract filename. No compatibility aliases
  are retained during the pre-1.0 cutover.
- Removed the Agent Node ownership assumption from the TypeScript SDK. Agent
  Node is now an optional adapter shell over the SDK Worker rather than a
  second Runtime state machine.

### Documentation

- Split Chinese documentation into dedicated `*.zh-CN.md` files and kept the
  default GitHub-facing documentation English-only.
- Strengthened the README and package metadata for TypeScript SDK, AI agent
  registry, agent marketplace, A2A/MCP runtime gateway, browser-friendly
  transports, and self-hosted Agent discoverability.
- Expanded the README into an English-first open-source entry point with a
  Chinese overview, install instructions, quick start, callback verification,
  A2A transport scope, Core surface, development, security, and contribution
  guidance.
- Expanded contributing, security, support, and release documents for public
  TypeScript SDK use.
- Documented that native gRPC, process-level adapters, and commercial Cloud APIs
  are outside this browser-first SDK's scope.

### Repository

- Added open-source governance files, issue templates, pull request template,
  and CI workflow.
- Added public package metadata for repository, issues, homepage, keywords,
  and Node.js engine.
- Added Apache-2.0 license, contributing guide, security policy, code of
  conduct, and support guidance.
