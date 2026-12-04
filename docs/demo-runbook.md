# Dashboard live demo — Koki

Use this as a roughly three-minute dashboard segment for Monday, November 30. The earlier team message scheduled the presentation for **4:15 p.m.**; confirm the slot with Ky before the session. This document does not establish an LMS submission deadline.

## Before the presentation

1. Have Tailscale connected and the shared Grafana tab signed in. Ask Ky to keep his PC, Tailscale, Docker, Grafana, and Prometheus running for the presentation.
2. Open [the both-VM view](http://100.81.209.47:3000/d/team16-server-overview/team-16-7c-server-health?from=now-1h&to=now&var-job=vm-servers&var-instance=%24__all&refresh=15s). Choose **Last 1 hour**, **15s**, **vm-servers**, and **Host: All**. Verify both exporters show UP and current charts have data.
3. Keep the six screenshots in `docs/screenshots` locally available. They were captured on November 27 and are the fallback if the live stack is unavailable.
4. Coordinate the handoff to Juliana/Bennett for alert rules and any alert demonstration. This dashboard's color thresholds are not alert rules. Do not create an outage or failed-login event during this segment.

## Walkthrough and spoken script

| Time | On-screen action | Suggested words |
| --- | --- | --- |
| 0:00–0:35 | Show both VMs and the UP cards. | “This is our shared SOC dashboard. Prometheus collects node_exporter metrics from our two Oracle Ubuntu servers over Tailscale, and Grafana displays them here. The dashboard refreshes every 15 seconds. UP means the latest exporter scrape succeeded.” |
| 0:35–1:05 | Point to CPU, memory, and history. | “These cards show current CPU and memory utilization, while the charts show how they changed over the last hour. We leave missing measurements as gaps, so losing data does not look like zero usage.” |
| 1:05–1:35 | Select `100.68.194.35:9100`; show mounts. | “The host selector lets us investigate one server. Disk values are shown per mount. The highest-disk card can describe the boot partition rather than the root filesystem, so we also show the individual mounts and available space.” |
| 1:35–2:25 | Scroll to network input and output. Select the second VM, then restore All. | “James created these inbound and outbound network panels. I reviewed and integrated them with the same filters and styling. They show bytes per second for each host and interface. The physical interface and Tailscale overlay are separate observations, so we do not add them together. A spike is a reason to investigate, not proof of an attack.” |
| 2:25–3:00 | Return to the overview or hand off to alerts. | “We verified this dashboard against the shared Prometheus, including both servers and individual-host filters. The repository contains the final JSON, screenshots, and validation evidence so the team can reproduce it. Next, we can show the alerting portion.” |

If the alert demonstration is not ready, omit the last sentence and let Ky transition. Do not state that an alert has fired unless the team can show the actual event.

## If the live page is unavailable

Check the existing Tailscale connection and refresh once. If the shared service remains unavailable, tell the audience: “The shared host is currently unreachable. These are the screenshots from our November 27 verification.” Show the overview, individual-host, and network screenshots in that order. Treat them as recorded evidence, not current live data.

The earlier local Grafana/Prometheus environment on Koki's Mac is a separate fallback setup. Do not switch to it and call it the shared environment; it requires its own current health check.

## Useful answers

- **Why Prometheus and Grafana?** Prometheus collects/stores the time series; Grafana queries and visualizes them.
- **Does UP mean secure?** No. It means the exporter scrape succeeded.
- **Do network spikes prove an attack?** No. They need application, log, and alert context.
- **What did you troubleshoot?** Shared-host availability and the distinction between VM access from Koki's Mac and scrape access from Ky's Prometheus. The CPU formula was also normalized over a matching interval.
- **Who did which part?** Koki built the original 12-panel server-health dashboard and reviewed/integrated James's two network panels. Ky built the core stack, Bryce provided/hardened the VMs, and the alert work belongs to its assigned contributors.
