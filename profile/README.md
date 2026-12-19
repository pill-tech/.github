<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/pill-dev-lockup-on-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/pill-dev-lockup-on-light.svg" />
    <img src="../assets/pill-dev-lockup-on-dark.svg" alt="pill.dev" width="320" />
  </picture>
</p>

<p align="center">
  <strong>Take the pill. Let go of control.</strong><br />
  An open-source hive mind for autonomous agent teams.
</p>

<p align="center">
  <a href="https://pill.dev/github/org-readme">pill.dev</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/pill-tech/.github/blob/main/SECURITY.md">Security</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/pill-tech/.github/blob/main/CODE_OF_CONDUCT.md">Code of Conduct</a>
</p>

## Public repositories

| Repository | What it is | License |
| --- | --- | --- |
| [`pill-link`](https://github.com/pill-tech/pill-link) | Zero-knowledge, end-to-end encrypted relay for self-hosted Pill hubs (X25519 + ChaCha20-Poly1305, Ed25519 origin-bound hub auth). A single Rust binary, a multi-arch container (`ghcr.io/pill-tech/pill-link`), and Cloudflare Workers + Durable Objects (`pill.link`). | MIT |
| [`pill-router`](https://github.com/pill-tech/pill-router) | ACP-first AI subscription and API router with live all-model quota forecasting, smart banked-reset optimization, and a hosted MCP control plane, in a single Rust binary. | MIT |
| [`pill-site`](https://github.com/pill-tech/pill-site) | The `pill.dev` website, first-party cookieless analytics Workers, and a self-hosted, zero-telemetry growth dashboard. | MIT |
| [`homebrew-tap`](https://github.com/pill-tech/homebrew-tap) | Official Homebrew formulae for Pill tools (`pill-router`, `pill-link`). | — |

## Quick install

```sh
brew install pill-tech/tap/pill-router
brew install pill-tech/tap/pill-link
```

## Principles

- **Self-hosted and local-first.** Your hub, your machines, your data.
- **No software telemetry.** Zero analytics, crash reports, or third-party tracking in anything we ship; the `pill.dev` website uses first-party, cookieless aggregate counts only.
- **Hostile-relay encryption.** Relays carry ciphertext they cannot read or forge.
- **Verifiable releases.** `SHA256SUMS.txt` and GitHub build provenance where published.

## Security and contact

Report security issues privately to **security@pill.dev** (see [`SECURITY.md`](https://github.com/pill-tech/.github/blob/main/SECURITY.md)). Community standards are in [`CODE_OF_CONDUCT.md`](https://github.com/pill-tech/.github/blob/main/CODE_OF_CONDUCT.md). For anything else, write to **support@pill.dev**.

Built by Pill Technologies OÜ.
