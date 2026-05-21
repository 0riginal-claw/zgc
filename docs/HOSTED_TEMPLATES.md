# Hosted templates — run a ZGC validator with zero install

Three free hosted platforms; pick whichever has the fastest onboarding for you.

## GitHub Codespaces (recommended)

60 free core-hours / month per personal account. Most reliable, best terminal.

```
1. Open https://github.com/0riginal-claw/zgc
2. Click <> Code -> Codespaces -> Create codespace on main
3. Wait ~60s for the container to build
4. In the terminal, the postCreateCommand prints the serve command — copy + run it
```

The `.devcontainer/devcontainer.json` in this repo forwards port 9933 and pre-installs Python 3.11.

## Replit (one-click)

Free hobbyist tier; container hibernates after inactivity but reboots on traffic.

```
1. Open https://replit.com/github/0riginal-claw/zgc
2. Replit auto-detects .replit and replit.nix and runs `python3 scripts/zg_chain_node.py serve ...`
3. Click Run; node binds to port 8080 and joins the network
```

## Glitch (zero-install)

Free, no signup-to-fork friction; auto-restarts on every commit.

```
1. Open https://glitch.com/edit/#!/import/github/0riginal-claw/zgc
2. Glitch reads glitch.json and starts the node on port 3000
3. Your project URL becomes a publicly-reachable validator endpoint
```

## Notes

- **Replit / Glitch HTTP only**: both platforms expose your project at a `*.replit.dev` or `*.glitch.me` URL; share that URL as a peer.
- **State persistence**: Codespaces volume-mounts `/workspaces`, so your `state/zgc/keys/*.key` survives container rebuilds within the same Codespace. Replit + Glitch persist between hibernates.
- **Don't share your `.key` files**: they're the HMAC secret for your validator address; losing them = losing the address.
