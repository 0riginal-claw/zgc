# Security Policy

## Reporting a Vulnerability

**Do not open a public issue for security bugs.**

Email `security@zgc.run` (placeholder — replace with monitored inbox) or use [GitHub Security Advisories](https://github.com/0riginal-claw/zgc/security/advisories/new).

Please include:
- Affected version / commit
- Reproduction steps
- Expected impact (e.g., key compromise, double-spend, DoS)
- Your suggested fix, if any

## Response timeline

| Step | Target |
|---|---|
| Acknowledgement | 48 hours |
| Initial assessment | 7 days |
| Fix or mitigation | 30 days for high, 90 days for medium |
| Public disclosure | Coordinated with reporter, default 90 days after fix |

## Scope

In scope:
- `scripts/zg_chain_node.py` consensus / signature / state-transition bugs
- Pre-mine or issuance arithmetic flaws
- Peer-gossip / DoS / amplification vectors
- Validator key management (HMAC, future Ed25519)

Out of scope:
- DoS against `zgc.run` infrastructure (operational, not protocol)
- Issues requiring physical access to a validator's machine
- Social engineering of validators
