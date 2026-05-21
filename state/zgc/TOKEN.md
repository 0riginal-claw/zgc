# ZGC — ZG Chain Coin

Native token of the ZG Merkle chain (`state/universal_resume/chain.jsonl`).

## Properties

- Symbol: **ZGC**
- Decimals: **0** (integer-only — simplifies the state machine)
- Pre-mine: **10,000,000 ZGC** to founder `zg1founder0000000000000000000000000000` at genesis
- Issuance: **+1 ZGC per accepted block** to the proposing validator (PoS validate-to-earn)
- Consensus: **friendly-PoS** — any address registered via `register_validator` can propose blocks; signature checks via HMAC-SHA256 keyed by per-address secret (`state/zgc/keys/<addr>.key`, mode 0600)

## Files

- `balances.json` — cached `{addr: integer}` balances. Rebuilt from chain by `zg_chain_node.py` on startup.
- `validators.json` — cached `{addr: stake}` validator registry.
- `tx_log.jsonl` — append-only audit log of transfers (one JSON per line).
- `keys/<addr>.key` — per-address HMAC secret (0600). Loss = unrecoverable address.

## Operations

```bash
# Show your balance
python3 scripts/zg_chain_node.py balance --addr zg1youraddr...

# Register yourself as a validator (earns 1 ZGC per accepted block)
python3 scripts/zg_chain_node.py register_validator --addr zg1youraddr... --stake 1.0

# Transfer
python3 scripts/zg_chain_node.py transfer --from zg1from... --to zg1to... --amount 100

# Run a node + sync with peers
python3 scripts/zg_chain_node.py serve \
  --port 9933 \
  --node-id my-mac \
  --peers http://peer1:9933,http://peer2:9933
```

## Security note

HMAC signatures are a deliberate trade-off: zero non-stdlib deps + friendly-network assumption. For an adversarial / public chain, swap the `_sign` / `_verify_sig` functions in `zg_chain_node.py` for Ed25519 (PyNaCl). The block format and state machine do not change.
