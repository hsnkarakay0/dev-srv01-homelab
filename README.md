# DEV-SRV01 | Self-hosted DevOps Homelab

A personal development platform running Ubuntu Server 22.04 LTS on VMware ESXi and a Dell PowerEdge R210 II. Designed for remote development without inbound router port forwarding or a static public IP.

## Architecture

```mermaid
flowchart TD
  Client[VS Code / Codex] -->|Tailscale SSH| Dev[Ubuntu development VM]
  Dev -->|Git push| GitHub[Private GitHub repository]
  GitHub --> CI[GitHub Actions CI]
  Dev -->|Poll CI status| GitHub
  CI -->|Successful commit verified by deployment script| Prod[Nginx production]
  Dev --> DB[PostgreSQL and Redis]
  Dev --> Monitor[Portainer / Netdata / Uptime Kuma]
  Dev --> Backup[Scheduled local backups]
```

## Stack

- VMware ESXi, Ubuntu Server, Netplan static LAN IPv4
- Docker Compose; separate frontend, backend and internal database networks
- PostgreSQL 17, Redis 7, Nginx
- Tailscale, SSH, UFW, Fail2Ban
- VS Code Remote SSH, Node.js, TypeScript, GitHub CLI, Codex CLI
- Portainer, Netdata, Uptime Kuma
- GitHub-hosted CI and pull-based systemd deployment every two minutes

## Verified milestones (2026-11-30)

- HTML and HTTP smoke tests passed in GitHub Actions.
- A new commit was automatically deployed and its HTML content verified over HTTP.
- The deployment service completed in three seconds in the observed run (excluding CI and polling latency).
- Static LAN IPv4 was applied without changing the address; containers remained running and HTTP returned 200.
- Remote SSH and VS Code access were verified after restarting the client MacBook.
- Initial local backup checksums passed; nightly timer enabled.

## Security and limitations

Management services bind to the private overlay network; the sample website binds to loopback. Database ports are not published. A repository-scoped read-only deploy key is used for unattended fetches. No credentials, private keys or actual network addresses are included here. Docker firewall behavior requires separate validation. SSH password hardening, offsite backups, restore testing, staging and automated rollback remain planned. This is a personal lab, not a production security certification.

## Documentation

See `docs/` for implementation notes. Examples are reconstructed from the observed setup, not exported live server configuration.
