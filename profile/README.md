<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/pill-dev-lockup-on-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../assets/pill-dev-lockup-on-light.svg" />
    <img src="../assets/pill-dev-lockup-on-dark.svg" alt="pill.dev" width="300" />
  </picture>
</p>

<p align="center">
  <strong>Take the pill. Let go of control.</strong><br />
  An open-source, self-hosted AI workspace where every project is its own hive mind.<br />
  Talk to the same project mind across a hundred threads at once on macOS and Linux,<br />
  with companion apps for iPhone, iPad and Android.
</p>

<p align="center">
  <a href="https://pill.dev/github/org-readme"><strong>pill.dev</strong></a>
  &nbsp;|&nbsp;
  <a href="https://pill.dev/#download">Download</a>
  &nbsp;|&nbsp;
  <a href="https://pill.dev/dl/ios">App Store</a>
  &nbsp;|&nbsp;
  <a href="https://pill.dev/discord">Discord</a>
  &nbsp;|&nbsp;
  <a href="https://pill.dev/support/">Support</a>
  &nbsp;|&nbsp;
  <a href="https://x.com/pilldotdev">@pilldotdev</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/pill-tech/.github/blob/main/SECURITY.md">Security</a>
  &nbsp;|&nbsp;
  <a href="https://github.com/pill-tech/.github/blob/main/CODE_OF_CONDUCT.md">Code of Conduct</a>
</p>

## Open-source repositories

### Core infrastructure and tools

| Repository | What it does | Stack | License |
| --- | --- | --- | --- |
| [`pill`](https://github.com/pill-tech/pill) | Open-source, self-hosted AI workspace where every project is its own hive mind across parallel threads, shared memory, Wiki, Deliverables, and 230+ built-in integrations. | Rust / SolidJS | MIT |
| [`pill-router`](https://github.com/pill-tech/pill-router) | ACP-first AI subscription and API router with live all-model quota forecasting, banked-reset optimization, and a hosted MCP control plane in one binary. | Rust | MIT |
| [`pill-link`](https://github.com/pill-tech/pill-link) | Zero-knowledge, end-to-end encrypted relay (`X25519` + `ChaCha20-Poly1305`) for self-hosted Pill hubs — Rust binary, multi-arch container, and Cloudflare Workers + Durable Objects (`pill.link`). | Rust / TS | MIT |
| [`home-sandbox`](https://github.com/pill-tech/home-sandbox) | Self-hosted Firecracker microVM sandboxes on Linux with EROFS bases, ephemeral and persistent VMs, pluggable egress isolation, OpenAPI 3.1 daemon, and `hsbx` CLI. | Rust | Apache-2.0 / MIT |
| [`pill-dia-mcp`](https://github.com/pill-tech/pill-dia-mcp) | Stdio MCP server for Dia Browser on macOS: logged-in profiles, tabs, and background agent windows over loopback DevTools. | JavaScript | MIT |
| [`pill-site`](https://github.com/pill-tech/pill-site) | The `pill.dev` website, first-party cookieless analytics Workers, stateless OAuth broker, and self-hosted growth dashboard. | HTML / TS / Python | MIT |
| [`homebrew-tap`](https://github.com/pill-tech/homebrew-tap) | Official Homebrew tap for Pill tools (`pill-router`, `pill-link`). | Ruby | — |

### First-party integrations and vetted mirrors

| Repository | What it does | Stack | License |
| --- | --- | --- | --- |
| [`pill-legal-cli`](https://github.com/pill-tech/pill-legal-cli) | Zero-dependency, read-only CLI for worldwide non-US official legal open-data sources. | Go | MIT |
| [`pill-bigcapital`](https://github.com/pill-tech/pill-bigcapital) | Clean-room, zero-dependency CLI for Bigcapital self-hosted accounting. | Python | Apache-2.0 |
| [`pill-flighty-mcp`](https://github.com/pill-tech/pill-flighty-mcp) | Pill-vetted PyPI mirror of `swiftyspiffy/flighty-mcp` (unofficial Flighty MCP server). | Python | MIT |

## Quick install

**Homebrew (macOS and Linux):**

```sh
brew install pill-tech/tap/pill-router
brew install pill-tech/tap/pill-link
```

**Self-hosted Firecracker sandboxes (Ubuntu 24.04 / Debian 12–13 with `/dev/kvm`):**

```sh
curl -fsSL https://github.com/pill-tech/home-sandbox/releases/latest/download/install.sh | sudo sh
```

## Principles

- **Self-hosted and local-first.** Your hub, your machines, your data. Requests to AI providers go directly from your machine to the providers you choose.
- **Zero software telemetry.** No analytics, crash reports, or third-party tracking in anything we ship; `pill.dev` uses first-party, cookieless aggregate counts only.
- **Hostile-relay encryption.** Relays forward ciphertext they cannot read or forge.
- **Verifiable releases.** Signed checksums (`SHA256SUMS.txt` / cosign) and GitHub build provenance where published.

## Security and contact

Report security vulnerabilities privately to **security@pill.dev** (see [`SECURITY.md`](https://github.com/pill-tech/.github/blob/main/SECURITY.md)). Community standards are in [`CODE_OF_CONDUCT.md`](https://github.com/pill-tech/.github/blob/main/CODE_OF_CONDUCT.md). Join the community on [Discord](https://pill.dev/discord) or write to **support@pill.dev**.

Built by Pill Technologies OÜ, Tallinn, Estonia.
