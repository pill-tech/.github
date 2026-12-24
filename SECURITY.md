# Security Policy

This is the default security policy for repositories in the `pill-tech` organization. It applies
to any repository that does not have a `SECURITY.md` of its own, such as `homebrew-tap` and new
repositories.

## Reporting a vulnerability

Email **security@pill.dev**. Please do not open a public GitHub issue, pull request, or discussion
for a security vulnerability.

Include:

- the repository, and the version or commit hash;
- the affected component;
- steps to reproduce, or a proof of concept;
- the impact you observed or expect;
- how you would like to be credited, if at all.

## Response and coordinated disclosure

We acknowledge reports within three business days. We keep you updated while we investigate and
fix the issue, and we coordinate disclosure with you once a fix ships.

## Repository-specific policies

These repositories keep their own policies, with the threat model and invariants of each component:

- [`pill-tech/home-sandbox`](https://github.com/pill-tech/home-sandbox/blob/main/SECURITY.md)
- [`pill-tech/pill-link`](https://github.com/pill-tech/pill-link/blob/main/SECURITY.md)
- [`pill-tech/pill-router`](https://github.com/pill-tech/pill-router/blob/main/SECURITY.md)
- [`pill-tech/pill-site`](https://github.com/pill-tech/pill-site/blob/main/SECURITY.md)

## Supported versions

Unless a repository's own policy says otherwise, security fixes ship on `main` and in the latest
release (and in the `:latest` container image where one is published).

## Invariants across the organization

- No telemetry in the software we ship: no analytics, crash reports, or usage data from apps,
  hubs, relays, routers, or CLIs. No third-party tracking anywhere; the `pill.dev` website counts
  visits with first-party, cookieless aggregates only.
- Local-first, self-hosted defaults, with encrypted credential storage wherever secrets are managed.
- Verifiable release artifacts: `SHA256SUMS.txt` and GitHub build provenance where published.

Reports showing that released software sends undisclosed telemetry, breaks credential encryption,
or fails release artifact verification are in scope.

## Out of scope

- Automated scanner output without a demonstrated impact.
- Issues that require an already-compromised device or account.
- Third-party services and code outside `pill-tech` repositories.
