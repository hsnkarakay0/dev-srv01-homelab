# Installation guide

This is a reconstruction, not a one-click provisioning script. Use supported releases for new installations.

1. Provision an Ubuntu VM and validate console access, DNS and time synchronization.
2. Install Docker Engine and Compose from the official Docker repository; install Tailscale and join your own tailnet.
3. Configure Netplan using your actual interface, address and gateway; reserve the address on the router. Use netplan try from a console before accepting.
4. Create the directory structure and Docker networks. Use `docker network create --internal dev_database` for DB isolation; create frontend and backend networks normally.
5. Configure PostgreSQL, Redis and monitoring with unique secrets. Bind management interfaces to the overlay address only.
6. Install Node.js, Git, GitHub CLI and Codex CLI using their official installation guidance.
7. Create a private application repo and configure CI smoke tests. Publish only reviewed static files to a separate production directory.
8. Configure a repository-scoped read-only SSH deploy key and authenticate GitHub CLI under the deployment service account. Validate unattended access before enabling systemd.
9. Configure restricted local backups, verify checksums and perform a restore drill to an isolated environment.
