# Homelab monitoring dashboard

**Try the tool:** https://valentin-auger-laboratoire.github.io/portfolio/outils/homelab/

## What the tool does
Monitoring page for a home network, in plain HTML / CSS / JavaScript (SVG charts, no library).

- **Status of each service**: up, degraded, down, with icon and label (not colour alone).
- **Latency chart** of the last 60 probes, dashed alert threshold, failures marked, value on hover.
- Per-service and overall **availability**, average latency, number of active alerts.
- **Resources** (demo): NAS disk and temperature, home automation server CPU and memory, with "watch" and "critical" thresholds.
- **Incident log**: every status change, with its time.

**Status rules** (in `homelab.js`, `nextStatus` function):
| Status | Condition |
|---|---|
| Up | reachable, latency below threshold |
| Degraded | latency above threshold, or a single failure |
| Down | 3 consecutive failures |

## Two modes
**Demo**: a **fictional, simulated** homelab (router, switch, NAS, home automation server, local DNS, 3D printer, Internet access). It is not a real network. You can trigger an outage, a slowdown or a filling disk to watch the alerts fire.

**Live mode**: paste a JSON configuration and the page probes those services from the browser.
```json
{
  "interval": 15,
  "services": [
    { "name": "NAS", "url": "http://192.168.1.10:5000", "kind": "Stockage" },
    { "name": "Home Assistant", "url": "http://192.168.1.20:8123", "warnMs": 200 }
  ]
}
```
 Each probe is a `no-cors` HTTP request: any response counts as "reachable", and its response time is used as latency. The configuration is kept in the browser (`localStorage`); nothing is sent anywhere else.

## Limitations
- From the online page (HTTPS), the browser **blocks local `http://` addresses** (mixed content). To monitor your own network, open `index.html` locally (file or `python -m http.server`), or use HTTPS services.
- The probe checks that a web service answers, not that it works correctly; no ICMP ping (impossible from a browser).
- Resources (disk, CPU…) are only available in the demo: live mode would need an agent on each machine.

## Files
| File | Purpose |
|---|---|
| `homelab.js` | Engine: probes (simulated and HTTP), status rules, log, configuration parsing |
| `index.html` | User interface, French / English |
| `tests/test.js` | Engine tests |

```bash
node tests/test.js
```
