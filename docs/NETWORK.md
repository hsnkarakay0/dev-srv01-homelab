# Network inventory

The audited VM uses ens192 with static IPv4, default gateway and Google DNS. Actual addresses are omitted. Tailscale provides remote access. Docker bridge networks include dev_frontend, dev_backend and dev_database.

| Service | Binding | Port |
|---|---|---|
| SSH | LAN and overlay permitted by UFW | 22 |
| Portainer | Overlay | 9443 |
| Uptime Kuma | Overlay | 3001 |
| Netdata | Overlay | 19999 |
| Nginx | Loopback | 8081 |
| PostgreSQL | Unpublished | 5432 |
| Redis | Unpublished | 6379 |

UFW defaults: deny incoming, allow outgoing, deny routed. UDP 41641 is permitted. DOCKER-USER has no custom rules in the audit; actual reachability must be tested separately.
