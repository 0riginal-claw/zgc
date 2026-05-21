# Contributing to ZGC

Welcome! ZGC is a 180-LOC proof-of-stake chain for AI agent state. We're scaling to 100+ contributors and your help is invited.

## 5-Minute Quickstart

```bash
# 1. Clone
git clone https://github.com/0riginal-claw/zgc && cd zgc

# 2. Install deps
pip install -r requirements.txt  # if present; core has stdlib-only

# 3. Run a local node
python3 scripts/zg_chain_node.py register_validator --stake 1.0
python3 scripts/zg_chain_node.py serve --port 9933 --node-id $(hostname)

# 4. Sanity-check
curl http://localhost:9933/chain | head
```

Or join the live network in one command:

```bash
curl -sL https://zgc.run | bash
```

## How to Contribute

1. **Find an issue.** Browse [`good first issue`](https://github.com/0riginal-claw/zgc/labels/good%20first%20issue) and [`help wanted`](https://github.com/0riginal-claw/zgc/labels/help%20wanted) labels.
2. **Comment to claim it.** Avoids duplicate work. A maintainer will assign you within 24 hours.
3. **Fork + branch.** Use a descriptive branch name: `fix/mempool-race`, `feat/ed25519-keys`, `docs/quickstart-windows`.
4. **Open a PR.** Use the PR template. Reference the issue number (`Fixes #123`).
5. **CI must pass.** Lint (ruff, black) and type-check (mypy) gates run automatically.
6. **DCO sign-off.** Every commit must be signed: `git commit -s -m "your message"`. This adds a `Signed-off-by: Your Name <email>` trailer attesting to the [Developer Certificate of Origin](https://developercertificate.org/).

## Issue Triage Flow

| Label | Meaning | SLA |
|---|---|---|
| `bug` | Confirmed defect | Triaged in 48h |
| `feature` | New capability proposal | Triaged in 1 week |
| `good first issue` | Beginner-friendly | Always open for claim |
| `help wanted` | Maintainers welcome external help | Always open |
| `needs-info` | Awaiting reporter response | Closed if no response in 14d |
| `wontfix` | Out of scope | Closed with reason |
| `duplicate` | Linked to canonical issue | Auto-closed |
| `compute-provider` | Validator/operator topic | Routed to compute team |
| `strategy` | Backtest / strategy topic | Routed to strategy team |
| `infra` | CI / workflows / packaging | Routed to infra team |
| `data` | Schema / pipelines | Routed to data team |

## Good First Issues

Look for the `good first issue` label. Typical starter tasks:

- Add a unit test for an existing function
- Improve a docstring or README section
- Add a CLI flag with sensible default
- Port an example to another language
- Add a new metric to the dashboard

## Pull Request Checklist

- [ ] Branch named descriptively
- [ ] `git commit -s` (DCO sign-off) on every commit
- [ ] Tests added for new behavior
- [ ] `ruff check .` passes
- [ ] `black --check .` passes
- [ ] `mypy scripts/` passes
- [ ] README / docs updated if user-facing change
- [ ] Linked to issue (`Fixes #N`, `Closes #N`, or `Relates to #N`)

## Code of Conduct

This project follows the [Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Be kind, be patient, assume good intent. Report unacceptable behavior to the maintainer email in `.github/SECURITY.md`.

## DCO (Developer Certificate of Origin)

By signing off your commits (`git commit -s`), you attest that:

> The contribution was created in whole or in part by you, you have the right to submit it under the open-source license indicated in the file, and you accept that contributions are public and may be redistributed.

Full DCO text: <https://developercertificate.org/>.

## Recognition

All contributors are added to the [All Contributors](https://allcontributors.org) list via the bot. Comment `@all-contributors please add @USERNAME for code, docs, design` on any PR.

## Questions?

- Open a [Discussion](https://github.com/0riginal-claw/zgc/discussions).
- Join Discord: <https://discord.gg/zgc>.
- Telegram: <https://t.me/ZGC_Chain>.

Thanks for showing up.
