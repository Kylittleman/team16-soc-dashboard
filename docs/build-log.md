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

## 2026-11-20: Grafana outage after reboot
- Problem: teammates reported http://100.81.209.47:3000 timing out. The PC had rebooted (2026-11-19 15:34) and Docker Desktop did not auto-start, so all three containers were down. Tailscale (a Windows service) was up.
- Fix: started Docker Desktop manually; `restart: unless-stopped` brought prometheus, grafana, node_exporter back. Grafana bound to 127.0.0.1 and 100.81.209.47 again (Tailscale started first, so the bind worked). `/api/health` on the Tailscale IP returned 200.
- Follow-up fix: enabled Docker Desktop "Start when you sign in" (`AutoStart: true` in `%APPDATA%/Docker/settings-store.json`, set while Docker was stopped so it would not be overwritten) and re-enabled its Windows startup entry. Restarted Docker Desktop: setting persisted, all 3 containers Up, Grafana health 200. Caveat: Docker still only starts after a Windows sign-in.

## 2026-11-20: Bryce's replacement VMs (soc-cloud-1/2)
- Bryce rebuilt the VMs as two Ubuntu servers on Oracle Cloud (always on, so no dependency on his laptop or kyspc): soc-cloud-1 `100.68.194.35`, soc-cloud-2 `100.74.194.45`, node_exporter on :9100, shared to the team over Tailscale. This likely replaces the plan to host VMs on kyspc in VirtualBox.
- `tailscale ping` from kyspc works for both (via DERP relay), but TCP 9100 and 22 time out from both the Windows host and the Prometheus container.
- Since the host itself is blocked (not just Docker), the block is on Bryce's side: his tailnet ACL for shared users or a VM firewall (ufw). Koki can reach the exporters, so it's specific to kyspc's node. Retested later the same day: still timing out. Even SSH (22) times out, and Tailscale drops ACL-denied packets silently, so a Tailscale ACL in Bryce's tailnet is the most likely cause (Oracle's default iptables would still allow 22).
- Decision: use Bryce's Oracle Cloud servers as the monitored hosts; dropped the plan to build VirtualBox VMs on kyspc.
- Enabled the `vm-servers` job in `prometheus/prometheus.yml` with both targets (labels `group: monitored-servers`, `host: soc-cloud-1/2`). Validated with `promtool check config`, then `docker compose restart prometheus`.
- Result: `prometheus` and `core-host` UP; both `vm-servers` targets DOWN ("context deadline exceeded") until kyspc is allowed through on 9100. Prometheus will mark them UP automatically once access is fixed; no further config change needed.

## 2026-11-20: Access for James
- Kyler shared kyspc with James over Tailscale (share only, not added to the tailnet; same as the other teammates).
- Created Grafana user `james` (Main Org. **Editor**, not Grafana Admin), matching the other teammate accounts. Temporary password set by Kyler; James is to change it on first sign-in at /profile/password.

## 2026-11-23: Second Grafana outage
- Problem: Koki reported Grafana timing out again (Nov 20, 7:32 PM). Docker Desktop logs showed its backend exited cleanly on 2026-11-20 at 18:45, about two hours after it had been started from an automated command session, with no reboot. Most likely cause: Docker Desktop had been launched as a child of that session and was closed along with it.
- Fix: relaunched Docker Desktop through `explorer.exe` so it runs independently of any terminal (same as opening it from the Start menu). All 3 containers Up, Grafana health 200 on the Tailscale IP.
- Lesson: always start Docker Desktop from the Start menu/tray or via Explorer, never as a child process of a script or terminal session that may close.
- Prometheus `vm-servers` targets (soc-cloud-1/2) still DOWN (timeout) as of 2026-11-23; Bryce's Tailscale access for kyspc not fixed yet.
- Invited Koki (`IkedaKoki0122`) and Bryce (`bryjohn01`) to the private GitHub repo with write access (pending until they accept).

## 2026-11-23: Oracle VMs connected
- Root cause of the vm-servers timeouts: Kyler had never accepted Bryce's Tailscale device-share invites for soc-cloud-1/2. `tailscale ping` still answered (misleading), but TCP traffic (9100, 22) was dropped until the shares were accepted. Bryce's ACLs were fine.
- Fix: Kyler accepted both share emails. The VMs now appear in `tailscale status` with direct connections.
- Result: all 4 Prometheus targets UP (prometheus, core-host, soc-cloud-1, soc-cloud-2). No Docker/WSL2 routing fix was needed: the Prometheus container reaches 100.x addresses through the host's Tailscale.
- Lesson: a reply to `tailscale ping` does not prove a shared device is usable; check that it is listed in `tailscale status` (share accepted).
