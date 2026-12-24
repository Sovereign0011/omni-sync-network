# Omni Sync Network — specification (v0.1-draft)

Public launch December 24, 2026. This spec describes what exists and
what is designed, and says which is which. Nothing here deploys to a
blockchain; the mainnet anchor batch is prepared and held.

## Principles

1. **Identity before authority.** A node is named before it is
   trusted with anything. Authority is granted after identity, is
   scoped, and only ever narrows.
2. **Connection without erasing independence.** Peers reconnect as
   themselves. Sync reconciles state; it does not merge identities.
3. **No rebuild, no resetting.** Joining preserves existing nodes,
   identities, and state.
4. **Verification over claims.** Exists / tested / verified / unknown
   are separate states, in the roster and everywhere else.

## Node identity

- Each node and agent carries a DID. The current identity set is 193
  DIDs, listed in `did-registry.json` (names only — no keys, no
  addresses, no credentials).
- Methods in use: `did:soveryn:`, `did:sovereign:`, and related
  private methods (`did:mai:`, `did:sap:`, `did:grace:`, `did:sov:`,
  `did:web:` entries). **These are private methods.** They are not
  registered with a public DID resolver and are not publicly
  resolvable yet; they are identifiers inside this system.
- Duplicate registration is refused (enforced at the authority layer,
  [API 2](https://github.com/Sovereign0011/api2)).
- A future on-chain anchor of the DID set is prepared and held;
  it is not part of this launch and requires the operator's own
  signature when and if it happens.

## Roster format (`roster.json`)

Top level: `protocol` (`omni-sync/0.1`), `version`, `purpose`,
`topic` (`sovereign-sync`), `rules`, `status_values`,
`two_node_proof`, and the `peers` array.

Each peer entry:

| Field | Meaning | Rule |
|---|---|---|
| `peer_id` | Short local label | A label only — never a libp2p peer ID |
| `name` | Display name | As named in the system |
| `did` | The peer's DID, when one exists | `null` until registered |
| `role` | What the peer does | `null` until stated by the operator |
| `endpoint` | libp2p multiaddr to dial | `null` until a real address is known |
| `public_key` | The peer's public key | `null` until the peer supplies it; never a private key |
| `status` | `unknown` / `reachable` / `verified` / `unreachable` / `blocked` | Starts `unknown`; only a real check may change it |
| `last_seen` / `last_check` | Last answer / last attempt | ISO time, or `null` |

Rules that never bend:

- `status: unknown` + `endpoint: null` = roster name only. Never
  dial it, never count it.
- A peer is dialable only when status is `reachable` or `verified`
  **and** endpoint is a real multiaddr **and** `public_key` is set.
- Never invent an endpoint, a public key, or a DID.
- Status changes only from real checks: `unknown` → `reachable`
  after a successful dial and health answer; `reachable` →
  `verified` after a real exchange reconciles (MATCH /
  CONTENT_MATCH); a failed dial moves it to `unreachable`.

Current roster: 10 named peers, all `unknown`, all endpoints and
keys `null`. Two names are personas, not dialable nodes, and one is
a chain in the design, not a running peer; the roster keeps them as
names only rather than pretending otherwise.

## Sync envelope

- Transport design: libp2p gossipsub on topic `sovereign-sync`.
- Message types: `node_announce` (carries `did` + `nodeHash`,
  reconciled against the receiver's own hash: MATCH / MISMATCH /
  NO_HASH_IN_PAYLOAD / NO_LOCAL_LEDGER) and `directive_broadcast`
  (carries `directive` + `hash`, reconciled by re-hashing:
  CONTENT_MATCH / CONTENT_MISMATCH).
- Correlation is by **message ID + epoch + SHA-256**, not by peer
  ID. Peer IDs are temporary until persistent identity keys are
  demonstrated; that stage is open and needs the operator's go,
  because it is key material in the operator's hands only.
- Every sync event carries `testOnly: true` and `signature: null`
  until signed by the operator's own hand.
- Local proof (November 11, 2026): all 5 checks passed — sync
  matched, tampered state rejected, sandbox state not synced, pulse
  advanced, fresh epoch envelope.
- **Open:** the two-node proof. One genuinely independent second
  peer on its own hardware. Until then: locally reproduced, not
  externally synchronized.

## Authority gate

Sync moves state; it does not grant authority. Acting on the network
goes through the authority layer,
[API 2](https://github.com/Sovereign0011/api2): scoped grants that
only narrow, agents propose and cannot self-approve, a deterministic
gate decides, Ed25519-signed receipts and a hash-chained audit prove
what happened. Payments ride
[Governed x402](https://github.com/Sovereign0011/governed-x402);
the controls reference design is the
[Agent Controls Kit](https://github.com/Sovereign0011/agent-controls-kit).

## What this launch is not

- Not a blockchain deployment. Nothing was deployed or signed for
  this launch; the mainnet anchor stays held.
- Not a public DID method registration. The methods remain private
  and not publicly resolvable.
- Not a claim of live peers. The roster's blanks are honest blanks.
