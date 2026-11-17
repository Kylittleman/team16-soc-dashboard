# Team 16 SOC Dashboard: Core Stack

Prometheus + Grafana + node_exporter, run with Docker Compose.

## Start it

1. Install Docker Desktop (Windows/Mac) or Docker Engine + compose plugin (Linux).
2. (Optional) create a `.env` file next to docker-compose.yml:
   `GRAFANA_ADMIN_PASSWORD=pick-something-better-than-changeme`
3. Run: `docker compose up -d`
4. Open:
   - Grafana: http://localhost:3000 (user `admin`)
   - Prometheus: http://localhost:9090 (Status > Targets should show UP)

Grafana already has Prometheus wired up as its data source.

## Share it with the team (Tailscale)

Only Grafana (port 3000) is reachable from other machines. Prometheus (9090) and
node_exporter (9100) are bound to localhost in docker-compose.yml.

1. Install Tailscale on the host PC.
2. Share the PC with each teammate instead of adding them to your tailnet:
   Tailscale admin console > Machines > your PC > Share. Send each person the link.
   They use their own Tailscale account and only see this one device.
3. Limit inbound access to port 3000 only. In an elevated PowerShell on the host:

   ```powershell
   New-NetFirewallRule -DisplayName "SOC Grafana (Tailscale only)" `
     -Direction Inbound -Protocol TCP -LocalPort 3000 `
     -RemoteAddress 100.64.0.0/10 -Action Allow
   ```

   Make sure Remote Desktop and file sharing are off. They shouldn't be reachable
   from shared users, but turning them off removes the question.
4. Teammates open `http://<host-tailscale-ip>:3000` (find the IP in the Tailscale app).
5. Create a Grafana user for each teammate (Administration > Users) with the **Editor**
   role. Keep Admin for yourself, and change the default admin password first.

## Add Bryce's VMs

1. Edit `prometheus/prometheus.yml`, uncomment the `vm-servers` job, and fill in the VMs' Tailscale IPs.
2. `docker compose restart prometheus`
3. Check Status > Targets. Both VMs should be UP (screenshot this for the writeup).

## Notes

- Do not forward ports 3000/9090/9100 on your router. Use Tailscale only.
- On Docker Desktop (Windows), the local node_exporter reports the Docker Linux VM, not
  Windows itself. That is fine as a demo target. The real data comes from Bryce's VMs.
- Prometheus reaches Bryce's VMs by their Tailscale IPs. The VMs must be on a tailnet your
  PC can reach, so have Bryce share them with you the same way (or join the same tailnet).
- Commit this whole folder to the team GitHub repo. Don't commit `.env`.
- Dashboard tip: in Grafana, import community dashboard ID 1860 ("Node Exporter Full") as a starting point.
