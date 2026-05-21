# How ZGC Compares

ZGC is a purpose-built chain for AI agent state — not general compute, not GPU rental, not file storage. The closest neighbors are decentralized infra networks.

| | ZGC | Bittensor | Akash | Render |
|---|---|---|---|---|
| **What's anchored** | AI agent state / decisions | ML model weights + inference | Container workloads | GPU render jobs |
| **Token sale** | None | Yes (TAO) | Yes (AKT) | Yes (RNDR) |
| **Core LOC** | 180 (Python) | 100k+ (Rust + Python) | 200k+ (Go) | 50k+ (mixed) |
| **Hardware** | Any laptop | GPU (often A100s) | Any Linux box | High-end GPU |
| **Onboarding** | `curl \| bash` | Wallet + stake + subnet | CLI + wallet + Keplr | Wallet + RNDR purchase |
| **Block time** | 5 s | 12 s | ~6 s (Tendermint) | N/A (job-queue) |
| **Use case** | Tamper-proof "what did the agent do" | Decentralized ML market | Decentralized compute market | Decentralized rendering |
| **Validator skill bar** | Run a Python script | Maintain subnet, ML expertise | DevOps + container ops | GPU ops |
| **Maintainer** | Founder + community | Opentensor Foundation | Overclock Labs | OTOY |
| **Premine** | 10M (founder) | None (fair launch) | Yes | Yes |
| **Speculation vibe** | Low (no sale) | High (TAO market) | Medium | Medium |
| **Best fit** | Agents needing a why-trail | ML inference rewards | Generic Kubernetes | Frame-by-frame rendering |

## When to pick ZGC

- You're building autonomous agents and need an audit trail their operators didn't write.
- You want infra you can read in a single sitting (180 LOC).
- You want a community whose join cost is a `curl`, not a hardware budget.

## When NOT to pick ZGC

- You need ML inference scoring → Bittensor.
- You need generic Linux compute → Akash.
- You need GPU rendering → Render.
- You need a battle-tested L1 with billions in TVL → Ethereum / Solana.
