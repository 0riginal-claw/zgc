# ZGC Architecture

A 180-LOC node, drawn fully.

```
                                 ┌──────────────────────────────────────┐
                                 │           AI Agent (any lang)        │
                                 │  - Produces state events             │
                                 │  - Signs with private HMAC key       │
                                 └────────────────┬─────────────────────┘
                                                  │ HTTP POST /tx
                                                  ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                          zg_chain_node.py  (180 LOC)                     │
│                                                                          │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│   │ HMAC verify  │ -> │   Mempool    │ -> │  Round-robin proposer    │  │
│   └──────────────┘    └──────────────┘    │  (5 s slot, validator    │  │
│                                            │   set sorted by stake +  │  │
│                                            │   join order)            │  │
│                                            └────────────┬─────────────┘  │
│                                                         │ builds block   │
│                                                         ▼                │
│                                            ┌──────────────────────────┐  │
│                                            │   Merkle root + sign     │  │
│                                            │   append to chain.jsonl  │  │
│                                            └────────────┬─────────────┘  │
│                                                         │                │
│                                                         ▼                │
│                                            ┌──────────────────────────┐  │
│                                            │   HTTP gossip to peers   │  │
│                                            │   (/block, /head, /tx)   │  │
│                                            └──────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
                                                  │
                                                  ▼
                              Other validators repeat the loop;
                              every node holds the full chain.jsonl.
```

## Components

| Module | LOC | Responsibility |
|---|---|---|
| `scripts/zg_chain_node.py` | ~180 | The node. Everything above. |
| `scripts/zg_chain_register.py` | ~30 | Generate HMAC keypair + announce to seed peers |
| `state/chain.jsonl` | data | Append-only chain log |
| `state/peers.json` | data | Known peer URLs |
| `state/validators.json` | data | Active validator set + stake |

## Data flow

1. Agent POSTs a JSON tx to any node: `{type, payload, ts, sig}`
2. Node verifies HMAC sig against the agent's announced public key
3. Tx lands in mempool (in-memory dict + disk write-ahead)
4. At each 5-second slot, the elected proposer drains mempool into a block
5. Block is hashed (Merkle of tx-hashes), signed, appended to `chain.jsonl`
6. Block is gossiped to peers via `POST /block`
7. Peers verify and append; mempool entries that match are removed

## Failure modes

- **Stalled proposer**: skip to next validator after 2× slot timeout.
- **Equivocation**: same height, two blocks. Friendly-PoS keeps the lower hash and logs a warning. No slashing in v0.1.
- **Network split**: chains diverge. On reconnect, the chain with more accepted blocks wins (longest-chain rule).

## What's intentionally missing (v0.1)

- Smart contracts. ZGC anchors state; it does not execute agent code.
- Slashing. v0.1 trusts validators; v0.4 (Ed25519 upgrade) adds adversarial guards.
- L2 / rollup. Adding this defeats the "180 LOC" principle.
