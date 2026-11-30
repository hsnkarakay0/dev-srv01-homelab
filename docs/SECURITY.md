# Security and operational checklist

- Never commit private keys, tokens, passwords, .env files, database dumps or live configuration exports.
- Keep the deployment key repository-scoped and read-only; protect its file permissions.
- GitHub CLI authentication for CI status queries is a separate credential; restrict and rotate it where possible.
- Confirm SSH key access from a second session before disabling passwords.
- Docker published ports may bypass UFW; audit actual reachable interfaces and forwarding rules.
- Review tailnet access controls. No public tunnel is configured in the observed lab.
- Keep the Git repository outside the Nginx document root.
- Backups contain sensitive data. Store with restrictive permissions and add encrypted offsite copies.
- Pending: automated rollback, staging, restore drill, SSH cleanup and firewall validation.
