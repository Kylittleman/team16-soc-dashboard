# Build Log: Team 16 SOC Dashboard

Running log of every step, why, and any problems/fixes. Feeds the writeup.

## 2026-11-15: Core stack (done earlier)
- Docker Compose stack on `kyspc`: Prometheus (127.0.0.1:9090), Grafana (127.0.0.1:3000 + Tailscale IP :3000), node_exporter (127.0.0.1:9100).
- Services bound to specific IPs (not 0.0.0.0) so nothing is exposed beyond localhost and the tailnet.
- Windows Firewall rule allows inbound TCP 3000 only from 100.64.0.0/10 (Tailscale CGNAT range).

## 2026-11-17: Pre-VM verification (read-only)
Why: confirm current state before adding monitored VMs.
- Host: Windows 11 **Home** (build 26300), Ryzen 5 2600 (6c/12t), 32 GB RAM, ~554 GB free on C:. Virtualization enabled in firmware; hypervisor present (WSL2).
- Hyper-V Manager is not available on Windows Home, so VMs will run in **VirtualBox** instead.
- `docker compose ps`: prometheus, grafana, node_exporter all Up (6 days).
- Tailscale IPv4 `100.81.209.47` confirmed.
- Port 3000 listens only on 127.0.0.1 and 100.81.209.47 (no 0.0.0.0).
- Git clean on `main`, in sync with origin (1 commit).
- `prometheus/prometheus.yml`: `vm-servers` job still commented out with placeholder IPs.
- Ubuntu Server ISOs found in Downloads (24.04.3 and 26.04.1).
