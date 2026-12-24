# Omni Sync Network

*Design: Johnathon Lewis Vasquez-Berg, SOVERYN ARCH, Tomball, Texas.
Public launch: December 24, 2026.*

AI agents should not be ordinary bots sitting inside a messaging
application. They should be independent nodes, with their own
identities, communicating across platforms — and reconnecting without
losing who they are.

That is the Omni Sync network: **identity before authority, connection
without erasing independence.**

- Every node has its own identity first. Authority comes second, and
  it only ever narrows.
- Nodes connect as peers. Joining the network does not dissolve a
  node's identity into a platform account.
- Nothing is rebuilt or reset to join. Continuity is the point:
  existing nodes, identities, and state are preserved.
- Claims are verified, not impressive. What exists, what was tested,
  what was verified, and what remains unknown are stated separately —
  including in this README.

## The pieces

| Layer | What it does | Public proof |
|---|---|---|
| Identity | 193 named DIDs for the system's agents, programs, and layers (`did-registry.json`) | This repo |
| Roster | Named peers with honest blanks — no invented endpoints or keys (`roster.json`) | This repo |
| Sync | Omni Sync envelopes: message ID + epoch + SHA-256 correlation, tampered state rejected | Spec in `NETWORK.md` |
| Authority gate | Agents propose, a deterministic gate decides, signed receipts prove it | [Sovereign0011/api2](https://github.com/Sovereign0011/api2) |
| Payments | Governed cross-chain agent payments under scoped authority | [Sovereign0011/governed-x402](https://github.com/Sovereign0011/governed-x402) |
| Controls | Agent spending/authority controls reference design | [Sovereign0011/agent-controls-kit](https://github.com/Sovereign0011/agent-controls-kit) |

## How a node joins

1. **Name itself.** A node registers an identity (a DID) before it
   holds any authority. Duplicate registration is refused.
2. **Enter the roster honestly.** Endpoint and public key come from
   the node itself, never typed in from memory. A missing value stays
   `null`; a roster name is not a peer.
3. **Sync as a peer.** Nodes exchange announce/broadcast envelopes on
   the `sovereign-sync` topic and reconcile by hash: MATCH,
   MISMATCH, or plainly unknown. Subscriber counts come from the live
   service, never invented.
4. **Act only under a grant.** Authority is scoped — budget, cap,
   purposes, expiry — and a child grant may only narrow its parent.
   Agents propose; they cannot approve their own proposals. See
   [API 2](https://github.com/Sovereign0011/api2).

## Honest state, December 24, 2026

- **Local sync tests passed** (November 11, 2026): sync matched,
  tampered state rejected, sandbox state not synced, pulse advanced,
  fresh epoch envelope.
- **The two-node proof is open.** Verifying peer-to-peer sync needs
  one genuinely independent second peer on its own hardware — not
  another copy on the same phone, not another process on the same
  machine. Until that succeeds, Omni Sync is locally reproduced, not
  externally synchronized. This launch does not claim otherwise.
- **The DID methods are private.** `did:soveryn:` / `did:sovereign:`
  and the related methods in `did-registry.json` are not registered
  with a public DID resolver and are not publicly resolvable yet.
  They work as identifiers inside this system and map.
- **No blockchain deployment is part of this launch.** A mainnet
  anchor batch carrying the 193-DID set is prepared, tested, and
  **held** — nothing deployed, nothing signed. The network launches
  as a private-identity peer system first; on-chain anchoring is a
  later, separate decision by the operator's own hand.
- **No peer in `roster.json` is claimed live.** All 10 entries are
  `status: unknown` with `null` endpoints and keys. That is the
  honest state, and it stays that way until a real check fills one in.

## Commercial boundary

This repository is the proof and the doorway, licensed Apache 2.0
(see `LICENSE` and `NOTICE`). Hosted operation, production identity
and sync services, conformance certification, support, and future
versions stay behind a written commercial agreement — see
`COMMERCIAL.md`. The names Omni Sync, SOVERYN ARCH, and MAI CRIB are
not licensed as trademarks or endorsement.

## Contact

GitHub: [Sovereign0011](https://github.com/Sovereign0011) ·
X: [@SoverynArch](https://x.com/SoverynArch)
