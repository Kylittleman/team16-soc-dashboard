# Team 16 server health and network dashboard

The shared dashboard was verified on **November 27, 2026** against live data collected by the shared Prometheus on Ky's PC. It has 14 panels: Koki's original 12 panels plus James's two network panels, reviewed and integrated by Koki. PR #1 containing the original dashboard artifacts was merged before this update.

[Open both VMs in Grafana](http://100.81.209.47:3000/d/team16-server-overview/team-16-7c-server-health?from=now-1h&to=now&var-job=vm-servers&var-instance=%24__all&refresh=15s). Tailscale and your existing Grafana account are required.

## Files

- `dashboards/team16-server-health.json`: final export read back from the shared Grafana.
- `docs/screenshots/shared-vm-overview.jpg`: both VMs, server health and inventory.
- `docs/screenshots/shared-network-overview.jpg`: both VMs, incoming and outgoing traffic.
- `docs/screenshots/shared-soc-cloud-1.jpg` and `shared-soc-cloud-2.jpg`: each VM's health view.
- `docs/screenshots/shared-network-soc-cloud-1.jpg` and `shared-network-soc-cloud-2.jpg`: each VM's network view.
- `docs/evidence/shared-dashboard-validation-2026-11-27.json`: current target health and query validation. The November 23 evidence is retained as history.
- [Network panel review](network-panel-review.md): specific fixes and contribution credit.
- [Demo walkthrough](demo-runbook.md): presentation steps, short spoken script, and fallback.

All six screenshots were refreshed on November 27 from the shared instance. They are snapshots of real metrics; current readings will differ.

## Display and validation

The 14 panels cover an introduction, exporter status, CPU utilization, memory utilization, highest disk utilization, CPU and memory history, disk usage and available space by mount, uptime, logical CPU count, total memory, network input, and network output. The default time range is one hour with a 15-second refresh.

Choose `vm-servers` in **Exporter job**, then **All** in **Host** for both Oracle VMs or select one address:

| Server | Instance |
| --- | --- |
| soc-cloud-1 | 100.68.194.35:9100 |
| soc-cloud-2 | 100.74.194.45:9100 |

Validation at 10:46 Mountain time on November 27 confirmed:

- All four shared Prometheus targets were UP with no scrape error: Prometheus, core-host, and both VM exporters.
- Eleven distinct instant queries returned finite values under four selections: both VMs, all node exporters, and each VM separately. Network results followed the selected host/job.
- CPU, memory, network-input, and network-output history contained finite samples over a one-hour range. Each VM exposed its real root filesystem.
- Network rates were nonnegative and excluded loopback, Docker, veth, and bridge interfaces.
- The existing 12 panels retained their definitions. Grafana normalized optional empty `targets`/`overrides` fields during save; no original query, layout, or presentation option changed.

The validation script itself made no changes, so its `updated_panel_ids` is empty. The network integration was saved immediately beforehand in panels 13 and 14. Shared Grafana was running version 13.3.1.

## Reading the metrics

CPU utilization divides non-idle CPU time by total accounted CPU time over the same interval, excluding guest modes from the total. Memory utilization uses `1 - MemAvailable / MemTotal`. Disk usage uses `1 - available / size`, including filesystem-reserved space. The highest-disk card shows the busiest exported mount; in this validation `/boot` was about 27.8%, while `/` was about 7.8%. Mount values are not summed.

Network counters are converted to bytes per second with `rate()` and Grafana's adaptive `$__rate_interval`. `B/s` and `kB/s` are rates, not cumulative bytes or bits per second. The VM primary interface (`enp0s6`) and Tailscale overlay (`tailscale0`) are separate series; summing them would double count some traffic. Traffic spikes provide investigation context but do not establish an attack by themselves.

Missing data remains missing. UP means Prometheus successfully scraped an exporter, not that the host is secure. The 80%/90% resource colors are visual thresholds, not Grafana alert rules. This update does not configure or verify alert rules; that remains the alert contributors' work.

## Import and maintenance

The export uses UID `team16-server-overview` in folder **Team 16 - CYBER 344** and the existing Prometheus datasource UID `PBFA97CFB590B2093`. In another instance, choose its Prometheus datasource. Use a different dashboard UID for an independent copy.

Before restoring this export, read the current shared dashboard and merge teammates' newer changes. Do not blindly overwrite it. The November 27 live update used a fresh resourceVersion to protect against concurrent edits. No Docker, Prometheus, firewall, VM, account, or alert configuration was changed.

The export and evidence contain no passwords or API tokens. Technical references: [Grafana Prometheus variables](https://grafana.com/docs/grafana/latest/datasources/prometheus/template-variables/) and [Prometheus rate()](https://prometheus.io/docs/prometheus/latest/querying/functions/#rate).
