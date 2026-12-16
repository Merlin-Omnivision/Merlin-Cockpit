<p align="center">
  <img src="docs/assets/merlin-eye-96.png" width="72" height="72" alt="Merlin Omnivision logo">
</p>

<h1 align="center">Merlin Cockpit</h1>

<p align="center">
  Real-time monitoring cockpit for XCP-ng infrastructures managed by Xen Orchestra.<br>
  <b>English</b> · <a href="README.fr.md">Français</a>
</p>

![Merlin Cockpit overview: the orb in the center, key figures on the left, live activity on the right (demo with fictitious data)](docs/assets/cockpit-overview-en.jpg)

Merlin Cockpit shows the state of a Xen Orchestra instance on a single screen: pools, hosts, virtual machines, storage, network, backups, alerts, updates and the audit log, updated in real time. It adds **Merlin Advice**, an advisory engine that scores the infrastructure, runs capacity calculations and lists prioritized recommendations.

- **Read-only.** The cockpit never changes anything in Xen Orchestra or in your XCP-ng pools.
- **Runs on your network.** A small Node.js service, the collector, reads Xen Orchestra, keeps the history in a local SQLite file and serves the cockpit. There is nothing to install with npm.
- **Docker or Node.js, HTTPS included.** Run the collector with Docker Compose or directly with Node.js 22. It serves the cockpit to the workstations on your network, over HTTPS with your organization's certificate, behind a user name and password.
- **One page, two languages.** French and US English, switched in place; dark and light themes; full screen and automatic tab rotation for wall displays.
- **Demo included.** Open `index.html` on its own to explore the cockpit with fictitious data.
- **Anonymize button.** For a demo or a screenshot sent to support, names (pools, hosts, VMs, SRs, networks, jobs, users), IP and MAC addresses and the XO address are replaced with consistent pseudonyms such as `vm-001` or `192.0.2.1`, free text included. An *anonymized* badge shows it. Only the display changes: the collector and its API keep the real data.

## Contents

- [Views](#views)
- [Merlin Advice](#merlin-advice)
- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [HTTP API](#http-api)
- [Security and privacy](#security-and-privacy)
- [Limitations](#limitations)
- [Project layout and development](#project-layout-and-development)
- [Website](#website)
- [License](#license)

## Views

Every view follows the same layout: metric cards on the left, the main view in the center, a list or the details of the selected item on the right.

| View | What it shows |
| --- | --- |
| Overview | Key figures, the orb that stands for Xen Orchestra surrounded by the monitored components, capacity per pool and the live activity feed. Each event sends a beam from the orb to the component concerned and to its tab. |
| Pools & hosts | Hosts by pool with CPU and memory load, version, master, HA and pending reboots; 24-hour CPU and memory trend per host. |
| Virtual machines | Searchable table with IP address and network; details with configuration, network interfaces (network, VLAN, IP and MAC addresses), backup, snapshots, and **Activity** charts for CPU, memory, network and disk over 6 hours, 24 hours or 7 days. |
| Storage | Storage repositories (SR) as usage bars with the alert threshold, summary by type, 30-day usage and largest disks per SR. |
| Network | Inbound and outbound host traffic over 24 hours, networks with VLAN, MTU and connected VMs, physical interfaces and bonds. |
| Backups | Timeline of the last 24 hours and the next 2, jobs, runs, errors, VM coverage and RPO, backup repositories. |
| Alerts | 13 Merlin rules, XCP-ng alarms and messages included, by severity, with the recommended action, the timeline and acknowledgment. |
| Updates | Missing XCP-ng patches per pool and host, pending reboots, rolling update plan checked against nightly backups. |
| Audit log | 30 days of actions from the Xen Orchestra audit plugin, or from the XO task log when the plugin has no records; sensitive actions and failures; passwords and tokens masked. |
| Merlin Advice | Health score, priority calculations, recommendations and the indicator catalog. |
| Documentation | Built-in user guide, in both languages. |

When an event concerns a tab, a beam with a trail of stars travels from the orb to that tab; on other views the tab lights up, and a dot in the color of the most severe change stays on it until it is opened. Colors: blue for routine operations, orange for warnings, red for critical incidents, green for resolutions.

| Merlin Advice | Network | Alerts |
| --- | --- | --- |
| ![Merlin Advice: health score, N−1 calculation and recommendations](docs/assets/cockpit-merlin-advice-en.jpg) | ![Network: traffic by network over 24 hours and physical interfaces](docs/assets/cockpit-network-en.jpg) | ![Alerts: active alerts, details and history](docs/assets/cockpit-alerts-en.jpg) |

*Screenshots from the demo, with fictitious data.*

## Merlin Advice

- **Health score.** 25 weighted checks in eight domains: availability, backup, storage, security, performance, network, VMs and optimization. A check weighs 10 (critical), 5 (major) or 2 (minor); each domain has its own weight in the overall score (availability and backup 20 %, storage and security 15 %, performance and network 10 %, VMs and optimization 5 %). Critical issues are named on the score card whatever the score.
- **Score history.** The collector recalculates the score at each measurement and stores it; the score card shows its 30-day curve.
- **Priority calculations.** N−1 capacity per pool, CPU consolidation, rightsizing from the measured CPU, SR saturation forecasts, backup coverage, snapshot aging, and capacity projection at 3, 6, 12 and 24 months.
- **Recommendations.** Each failed check that calls for action becomes a recommendation with the finding, the detailed calculation, the recommended action and a link to the tab concerned.
- **Catalog.** 271 indicators with their formula, type and value. A value is either calculated, marked *insufficient history* (it fills in over time), or marked *unavailable* when the Xen Orchestra API does not provide the data or the indicator is a threshold or a rule.

## How it works

```mermaid
flowchart LR
  XO["Xen Orchestra<br/>REST API /rest/v0"] -- "inventory, events,<br/>statistics, backups, audit" --> C["Collector<br/>Node.js"]
  C <--> DB[("SQLite<br/>history")]
  C -- "page and live updates" --> B["Browser<br/>Merlin Cockpit"]
```

The collector authenticates with the token of a read-only Xen Orchestra account. Apart from subscribing to the XO event stream, it only sends read requests.

| Data | Source in Xen Orchestra | Refresh |
| --- | --- | --- |
| Inventory: pools, hosts, VMs, SRs, VDIs, networks, network interfaces | REST API `/rest/v0` | full read every 15 min, kept current by events |
| Events (topology, activity) | REST API event stream `/rest/v0/events` | real time |
| CPU, memory, network, disks | Host and VM statistics | every 5 min (5-minute averages for VMs) |
| Backups | Jobs, run logs, restores, backup repositories | every minute |
| Alerts | XCP-ng alarms and messages, Merlin rules | every minute |
| Audit log | Audit plugin, otherwise the task log | every minute |
| Updates | Missing XCP-ng patches per host | every 30 min |

Measurements are stored in SQLite: 35 days of detailed measurements (7 days for per-VM details), with daily averages kept beyond that. The collector serves the cockpit page with the current state already inside, then pushes changes to the browser with Server-Sent Events.

## Requirements

- **Node.js 22.13 or later**, or **Docker**. The collector uses the built-in `node:sqlite` module and has no npm dependencies; the Docker image includes Node.js.
- **Xen Orchestra with its REST API** (`/rest/v0`) and the token of a read-only account. `npm run check` tells you what your instance exposes.
- **A recent web browser.**
- **Python 3**, only to rebuild the page after editing its sources.

## Getting started

### Try it without Xen Orchestra

Open `index.html` in a browser: the cockpit runs with fictitious data.

Or run the collector against a simulated Xen Orchestra, where VMs start and migrate, snapshots are taken, SRs fill up and network links drop:

```bash
cd collector && npm run demo
```

The demo cockpit is served at http://127.0.0.1:8780/.

### Connect to your Xen Orchestra

1. In Xen Orchestra, create a read-only account and a token for it:

   ```bash
   xo-cli create-token <xo-address> <account>
   ```

2. Copy `collector/.env.example` to `collector/.env`, then set `XO_URL` and `XO_TOKEN`. This file contains the token: never share it or commit it (it is listed in `collector/.gitignore`).
3. If Xen Orchestra uses a self-signed certificate or an internal certificate authority, set `XO_CA_FILE` to its PEM file. `XO_TLS_INSECURE=1` disables certificate checks; keep it for test instances.
4. Check the connection. This verifies the token, the collections, the statistics and the event stream, and never prints the token:

   ```bash
   cd collector && npm run check
   ```

5. Start the collector, then open http://127.0.0.1:8780/ on the server, or http://&lt;server-address&gt;:8780/ from another workstation:

   ```bash
   cd collector && npm start
   ```

Charts fill in as measurements accumulate: the first points after two measurements, the 6-hour VM activity view after 6 hours, trends and percentiles after 3 to 30 days.

### Run with Docker

The image holds the collector and the cockpit page. Settings come from `collector/.env`, which never goes into the image.

1. Prepare `collector/.env` as in steps 1 to 3 above.
2. Build the image, check the connection, then start the cockpit:

   ```bash
   docker compose build
   ```

   ```bash
   docker compose run --rm merlin-cockpit node src/check.js
   ```

   ```bash
   docker compose up -d
   ```

3. Open http://&lt;server-address&gt;:8780/ from a workstation, or http://127.0.0.1:8780/ on the server itself.

- `compose.yaml` sets `HOST`, `PORT`, `DB_FILE` and `PAGE_FILE` inside the container. The cockpit is published on port 8780 of every interface of the server, so that workstations on the network can reach it: protect access with `UI_USER` and `UI_PASSWORD` in `collector/.env`, and serve it over HTTPS (see below). To restrict it to the server itself, change the `ports` line to `127.0.0.1:8780:8780`.
- The history is kept in the `merlin-data` volume.
- For the internal certificate authority of Xen Orchestra, put its PEM file in `collector/certs/`, uncomment the `certs` volume in `compose.yaml`, and set `XO_CA_FILE=certs/<file>.pem` in `collector/.env`.
- Docker reports the container as healthy when the collector is ready and connected to Xen Orchestra.
- Demo without Xen Orchestra: `docker compose --profile demo up merlin-demo`.
- On macOS, when the repository sits on an external drive formatted exFAT or FAT, `docker compose build` fails on the `._*` files macOS creates there. Build the image with `sh scripts/docker-build.sh` instead, then run `docker compose up -d`.

### Serve the cockpit over HTTPS

Set the certificate and private key of the cockpit (PEM files, paths relative to `collector/`) in `collector/.env`:

```
UI_TLS_CERT=certs/cockpit.crt
UI_TLS_KEY=certs/cockpit.key
```

- Use a certificate from the organization's certificate authority, covering the name or address that workstations type to reach the cockpit; browsers then trust it without a warning.
- When the files change (renewal), the collector reloads them within a minute, without restarting. If the new files are invalid, it keeps serving the current certificate and logs a warning.
- TLS 1.3 is required by default. `UI_TLS_MIN_VERSION=1.2` accepts TLS 1.2 for an older browser or wall display that does not support 1.3.
- With Docker, put both files in `collector/certs/` and uncomment the `certs` volume in `compose.yaml`; the key must be readable by the container user (uid 1000).
- For a test, a self-signed certificate (browsers will show a warning):

  ```bash
  openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 365 -subj "/CN=cockpit.example.lan" -addext "subjectAltName=DNS:cockpit.example.lan,IP:192.0.2.10" -keyout collector/certs/cockpit.key -out collector/certs/cockpit.crt
  ```

## Configuration

Settings are read from `collector/.env`; environment variables override the file, and `MC_ENV_FILE` points to another file. `collector/.env.example` documents every setting.

| Setting | Default | Purpose |
| --- | --- | --- |
| `XO_URL` | | Xen Orchestra address, for example `https://xo.example.lan` |
| `XO_TOKEN` | | Token of a read-only account |
| `XO_USER`, `XO_PASSWORD` | | Instead of a token |
| `XO_LABEL` | XO address | Name shown in the cockpit header and under the orb |
| `XO_CA_FILE` | | PEM certificate to trust for Xen Orchestra |
| `XO_TLS_INSECURE` | off | Disables certificate checks (test instances only) |
| `HOST` | `0.0.0.0` | Listening address: all interfaces, so that workstations on the network can reach the cockpit; `127.0.0.1` restricts it to the local machine |
| `PORT` | `8780` | Listening port |
| `UI_USER`, `UI_PASSWORD` | | Protects the cockpit with a user name and password |
| `UI_TLS_CERT`, `UI_TLS_KEY` | | Certificate and private key (PEM) to serve the cockpit over HTTPS |
| `UI_TLS_MIN_VERSION` | `1.3` | Minimum TLS version; `1.2` for older browsers or wall displays |
| `SAMPLE_SECONDS` | `300` | Measurement interval |
| `REFRESH_SECONDS` | `900` | Full inventory reload |
| `BACKUP_SECONDS` | `60` | Backups, alerts and audit log |
| `UPDATES_SECONDS` | `1800` | Missing patches |
| `BACKUP_RPO_HOURS` | `26` | A VM is out of RPO after this long without a successful backup |
| `HISTORY_DAYS` | `35` | Detailed measurements kept |
| `VM_HISTORY_DAYS` | `7` | Per-VM detailed measurements kept |
| `ACTIVITY_DAYS` | `90` | Activity feed and resolved alerts kept |
| `SR_WARN_PCT`, `SR_CRIT_PCT` | `80`, `90` | SR usage thresholds |
| `SNAPSHOT_OLD_DAYS` | `30` | Age of an old snapshot |
| `VM_STATS` | `1` | Per-VM statistics; `0` turns off VM activity charts and rightsizing |
| `DB_FILE` | `data/merlin.db` | History database, relative to `collector/` |
| `PAGE_FILE` | `../index.html` | Page served by the collector |

## HTTP API

| Request | Response |
| --- | --- |
| `GET /` | The cockpit page with the current state |
| `GET /api/state` | Full state, as JSON |
| `GET /api/stream` | Server-Sent Events: activity, measurements, connection status |
| `GET /api/health` | `200` when the collector is ready and connected to XO, `503` otherwise |
| `GET /api/vms/{id}/series?h=6` | Activity charts of a VM over 6, 24 or 168 hours |
| `POST /api/alerts/ack` | Acknowledges an alert in the collector (requires the `x-merlin` header) |

## Security and privacy

- **Read-only.** Nothing is changed in Xen Orchestra or in the pools. Acknowledging an alert or choosing the start time of the update plan stays inside the cockpit.
- **The token stays on the server.** It lives in `collector/.env`, is never sent to the browser and never written to the logs.
- **Secrets are masked.** Passwords and tokens found in the audit and task logs are masked before they reach the page. Backup repository addresses, which can contain credentials, are never read.
- **Open to your network: protect it.** The cockpit listens on all interfaces, port 8780, so that your team's workstations can reach it. Set `UI_USER` and `UI_PASSWORD`, and serve the cockpit over HTTPS, either directly with `UI_TLS_CERT` and `UI_TLS_KEY` or behind an HTTPS reverse proxy: over plain HTTP, the password and the data would cross the network unencrypted. The collector logs a warning at startup when the cockpit is open to the network without a password or without HTTPS. `HOST=127.0.0.1` restricts the cockpit to the local machine.
- **Anonymized display.** The *Anonymize* button hides names, addresses and users on screen for demos and support screenshots. It only changes the display: the page source and the collector API still hold the real data, so share screenshots, not the page.
- **Your data stays with you.** The history is a SQLite file in `collector/data/`. The collector only talks to your Xen Orchestra. The page loads the Inter and JetBrains Mono fonts from Google Fonts; without Internet access it falls back to system fonts.

## Limitations

- History-based indicators need time: 3 days for trends, 7 days for percentiles, 30 days for long-stopped VMs.
- Some catalog indicators stay unavailable because the Xen Orchestra API does not provide the data (snapshot size, compression, network errors, encryption…).
- Memory used inside a VM is only measured when its guest tools are installed.
- The audit log integrity chain requires the Xen Orchestra audit plugin with recording enabled.
- Theme, language and rotation settings are remembered per browser, not per account.

## Project layout and development

This section is for maintainers: modifying the software requires Selceon's written consent (see [License](#license)).

| Path | Role |
| --- | --- |
| `index.html` | Generated bilingual page: the one you open, publish and serve. Do not edit it by hand. |
| `src/cockpit-fr.html` | Page source (French). |
| `src/doc-en.html` | Documentation tab in English. |
| `scripts/i18n_en.py` | English translations of the interface. |
| `scripts/build_bundle.py` | Rebuilds `index.html` from `src/`. |
| `collector/` | The collector: Xen Orchestra client, history, calculations, web server. |
| `collector/test/` | Unit and integration tests, with a simulated Xen Orchestra. |
| `Dockerfile`, `compose.yaml` | Docker image and Compose services (cockpit and demo). |
| `scripts/docker-build.sh` | Builds the Docker image without the macOS `._*` files. |
| `docs/` | Presentation website. |

After editing `src/` or `scripts/i18n_en.py`, rebuild the page. The script lists any text still in French in the English version:

```bash
python3 scripts/build_bundle.py
```

Run the tests (the HTTPS tests create temporary certificates with `openssl`):

```bash
cd collector && npm test
```

## Website

`docs/` holds a static presentation website in French (`docs/index.html`) and English (`docs/en/index.html`). To publish it with GitHub Pages: *Settings → Pages → Deploy from a branch*, branch `main`, folder `/docs`.

## License

Merlin Cockpit is distributed under the [Merlin Cockpit License](LICENSE). It is free to install and use, for personal or professional purposes, including within a company, to monitor the infrastructures you operate yourself.

Selceon's written consent is required to modify or redistribute the software, to offer it as a hosted service, or to use it on behalf of third parties, for example as a managed service provider for your customers.

## Trademarks

Merlin Cockpit is a Selceon product. XCP-ng, Xen Orchestra and Vates are trademarks of Vates. Selceon is not affiliated with Vates.
