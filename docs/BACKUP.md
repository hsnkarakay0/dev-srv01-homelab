# Backup and recovery

Observed nightly systemd schedule: 03:00 local time, approximately two weeks of retention. Initial backup completed with seven verified checksums.

Backup scope: PostgreSQL logical dump, Redis RDB, development directories, selected system configuration and monitoring volumes. Portainer and Uptime Kuma are briefly stopped for consistent volume copies in the observed implementation.

Validate SHA-256 manifests before restoring. Restore databases and monitoring volumes into an isolated test environment before touching live services. The current backups are on the same server; they do not protect against host or disk loss. Offsite encryption and restore verification are pending.
