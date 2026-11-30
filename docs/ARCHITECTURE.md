# Architecture

Physical host: Dell PowerEdge R210 II; VMware ESXi 6.7; Ubuntu 22.04 development VM with approximately 8 GiB RAM. The hypervisor is legacy and must not be exposed publicly.

## Networks

- Tailscale: remote administration and management UI access.
- LAN: static IPv4 via Netplan, gateway and DNS configured.
- Docker: dev_frontend, dev_backend, dev_database (internal).
- Nginx: loopback port 8081; access through SSH forwarding.
- Management ports: Portainer 9443, Kuma 3001, Netdata 19999, bound to overlay address.
- PostgreSQL and Redis: no host port publishing.

## Directory layout

`/opt/development/` contains projects, production, staging, stacks, databases, backups, monitoring, proxy, logs and scripts. Source repositories must not be mounted as web roots.

## Deployment flow

Git push triggers GitHub-hosted CI. A systemd timer fetches main using a read-only deploy key, checks the exact commit's successful push workflow, exports index.html into the production directory and performs HTTP verification.
