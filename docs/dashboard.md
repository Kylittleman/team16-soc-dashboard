# Server health dashboard — Koki Ikeda

The shared Grafana dashboard was verified on November 23, 2026 with live data from both Oracle VMs collected by the shared Prometheus instance on Ky's PC.

[Open the shared dashboard](http://100.81.209.47:3000/d/team16-server-overview/team-16-7c-server-health?var-job=vm-servers&var-instance=%24__all). Tailscale and your existing Grafana account are required.

## Files

- `dashboards/team16-server-health.json`: export read back from the shared Grafana after verification.
- `docs/screenshots/shared-vm-overview.jpg`: both VMs in the shared dashboard.
- `docs/screenshots/shared-soc-cloud-1.jpg` and `shared-soc-cloud-2.jpg`: each VM selected independently.
- `docs/evidence/shared-dashboard-validation-2026-11-23.json`: query results and scrape-health evidence from the shared Grafana's Prometheus proxy.

## Display and validation

The 12 panels include an introduction, exporter status, CPU utilization, memory utilization, highest disk utilization, CPU and memory history, disk usage and available space by mount, uptime, logical CPU count, and total memory. The default time range is one hour, with automatic refresh every 15 seconds.

Choose `vm-servers` in **Exporter job** to display the two Oracle VMs. Choose **All** in **Host** for both, or select an individual address:

| Server | Instance |
| --- | --- |
| soc-cloud-1 | 100.68.194.35:9100 |
| soc-cloud-2 | 100.74.194.45:9100 |

All four shared Prometheus targets were UP: Prometheus itself, the core-host exporter, and both VM exporters. All nine distinct dashboard queries returned finite data for both VMs, all exporters, and each VM individually. CPU and memory histories were checked over one hour, and both VMs exported their real root filesystems.

CPU utilization divides non-idle CPU time by total accounted CPU time over the same interval. Guest modes are excluded from the total to prevent double counting. Memory utilization is `1 - MemAvailable / MemTotal`. Disk usage is `1 - available / size`, including filesystem-reserved space. The highest-disk card shows the busiest exported mount, which was `/boot` at about 27.8%; root usage was about 7.5%. Missing data remains missing. Exporter status indicates scrape success, and the 80%/90% color thresholds are visual indicators, not alert rules.

The shared dashboard already existed. Only the CPU expressions in panels 3 and 6 and panel 3's explanatory text were updated on November 23. Other panels and dashboard settings were preserved. Network-traffic panels and alert-rule work belong to the other assigned contributors and are not part of these 12 panels.

## Import and maintenance

Use Grafana's dashboard import screen to import `dashboards/team16-server-health.json` if restoring the dashboard. It uses UID `team16-server-overview`; do not blindly overwrite a newer dashboard with the same UID after teammates add panels. Review and merge changes first. The current instance uses the existing Prometheus data source UID `PBFA97CFB590B2093` in folder **Team 16 - CYBER 344**. Select the appropriate Prometheus source when importing elsewhere.

The screenshots show the shared environment, not the temporary local Grafana/Prometheus stack used during the earlier outage. No passwords or API tokens are included.

## Writeup paragraph

I developed the Grafana server-health dashboard for our SOC project using metrics collected by Prometheus from node_exporter. The dashboard displays exporter availability, CPU and memory utilization, filesystem usage and available space, uptime, and host capacity, with filters for the exporter job and individual server and a 15-second refresh interval. While the shared Grafana instance was unavailable, I validated the dashboard in a separate local Grafana/Prometheus environment using real data from both Oracle VMs. After shared access was restored, I updated the CPU calculation and verified the dashboard against the shared Prometheus instance on November 23. I checked nine distinct queries across both-VM, all-exporter, and individual-VM selections, confirmed both VM exporters were UP, and verified CPU/memory history and root-filesystem data. I prepared the shared-instance dashboard JSON, screenshots, and validation evidence so the configuration can be reviewed and reproduced.
